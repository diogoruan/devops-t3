# Deploy em Kubernetes — FuelSplit / Carona Tracker

Migração dos 3 microsserviços (auth-service, user-group-service, trip-billing-service),
bancos Postgres, RabbitMQ e observabilidade (Prometheus + Grafana) do `docker-compose.yml`
para um cluster **Minikube**, com múltiplas réplicas, `ConfigMap`/`Secret` para
configuração e `Ingress` para expor as APIs.

> Instruções abaixo validadas em **Windows + PowerShell** com Docker Desktop.
> Quem estiver em macOS/Linux pode usar os mesmos comandos trocando a sintaxe
> de shell (bash) — ela é indicada nos pontos em que muda.

## 1. Pré-requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) — precisa estar
  **rodando** antes do passo 2 (`docker version` deve mostrar Client e Server).
- [Minikube](https://minikube.sigs.k8s.io/docs/start/) — no Windows, `winget install
  Kubernetes.minikube` instala em segundos.
- `kubectl` — já vem junto com o Docker Desktop no Windows.

## 2. Subir o cluster

```powershell
minikube start --driver=docker --cpus=8 --memory=7000
minikube addons enable ingress
```

Notas sobre os valores:
- `--memory`: o Docker Desktop define um teto de memória para sua própria VM (em
  `Configurações > Resources`). Se o `minikube start` falhar reclamando de memória
  insuficiente, use um valor abaixo do teto informado no erro.
- `--cpus`: o cluster roda 12 pods (3 bancos Postgres, RabbitMQ, Prometheus, Grafana
  e 2 réplicas de cada um dos 3 microsserviços). Com poucas CPUs (ex.: o padrão de 2,
  ou mesmo 4) o cluster fica sob forte contenção e os pods entram em restart-loop
  porque os probes de liveness/readiness expiram antes dos processos Java/Erlang
  terminarem de inicializar sob disputa de CPU — **não é um bug dos manifests**, é
  falta de CPU disponível. Use o máximo de CPUs que sua máquina permitir com folga
  (referência: em uma máquina com 16 threads, `--cpus=8` deixou o cluster
  completamente estável, 0 restarts).

Aguarde o `ingress-nginx` ficar pronto:

```powershell
kubectl get pods -n ingress-nginx --watch
```

## 3. Buildar as imagens dentro do Minikube

O Minikube tem seu próprio daemon Docker. Apontando o terminal para ele, as imagens
buildadas ficam disponíveis para o cluster sem precisar de um registry externo
(por isso os Deployments usam `imagePullPolicy: Never`).

```powershell
minikube docker-env --shell powershell | Invoke-Expression

docker build -t auth-service:local ./auth-service
docker build -t user-group-service:local ./user-group-service
docker build -t trip-billing-service:local ./trip-billing-service
```

> Repita `minikube docker-env --shell powershell | Invoke-Expression` em todo
> terminal novo antes de re-buildar imagens (o PowerShell não herda variáveis de
> ambiente entre janelas/sessões). Para voltar a usar o Docker normal da sua
> máquina: `minikube docker-env --unset --shell powershell | Invoke-Expression`.
>
> Em bash/macOS/Linux o equivalente é `eval $(minikube docker-env)`.

## 4. Aplicar os manifests

A `namespace` precisa existir antes do resto (o restante dos recursos referencia
`namespace: fuelsplit`):

```powershell
kubectl apply -f k8s/namespace.yaml
kubectl apply -R -f k8s/
```

Acompanhe a subida dos pods:

```powershell
kubectl get pods -n fuelsplit --watch
```

Todos os pods devem chegar em `Running`/`Ready`. Os bancos demoram alguns segundos
para passar no healthcheck (`pg_isready`); os microsserviços só ficam `Ready` depois
que o Postgres e o RabbitMQ correspondentes já estiverem de pé — é normal ver 1-2
restarts nos primeiros ~1-2 minutos enquanto essas dependências sobem (não existe
init-container de espera, ao contrário do `depends_on: condition: service_healthy`
do docker-compose). Isso se autorresolve; só é motivo de investigação se um pod
continuar reiniciando muito depois disso.

Os `livenessProbe`/`readinessProbe` dos 3 microsserviços apontam para
`/actuator/health/liveness` e `/actuator/health/readiness` (grupos de health separados
do Spring Boot Actuator, `management.endpoint.health.probes.enabled: true`, já
configurado nos `application.yml`) — e não para o `/actuator/health` agregado. Isso é
proposital: o endpoint agregado inclui o healthcheck do RabbitMQ/Postgres, então um
soluço passageiro do RabbitMQ derrubaria o liveness probe e reiniciaria um processo
Java que na verdade estava saudável, causando um efeito cascata de restarts.

## 5. Evidência de múltiplas réplicas

Cada microsserviço (`auth-service`, `user-group-service`, `trip-billing-service`)
sobe com `replicas: 2`:

```powershell
kubectl get deployments -n fuelsplit
kubectl get pods -n fuelsplit -o wide -l app=auth-service
kubectl get pods -n fuelsplit -o wide -l app=user-group-service
kubectl get pods -n fuelsplit -o wide -l app=trip-billing-service
```

Para forçar/testar escalabilidade manualmente:

```powershell
kubectl scale deployment auth-service -n fuelsplit --replicas=3
kubectl get pods -n fuelsplit -l app=auth-service
```

## 6. Acessando a aplicação (Ingress)

**No Windows**, a forma mais simples de testar as rotas sem precisar de PowerShell
administrador (editar `hosts` exige elevação) é dar `port-forward` no controller do
Ingress e mandar o header `Host` manualmente:

```powershell
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

Em outro terminal, usando `Invoke-RestMethod` (evite `curl.exe` puro no PowerShell —
ele bagunça aspas de JSON; ou use `curl.exe` com um arquivo `-d @arquivo.json`):

```powershell
$body = @{ email = "teste@teste.com"; password = "senha123" } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8080/auth/register" -Method Post `
  -Headers @{ Host = "fuelsplit.local" } -ContentType "application/json" -Body $body
```

Se preferir acessar via navegador (demo mais visual), edite o `hosts` em um
PowerShell **administrador**:

```powershell
Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value "$(minikube ip) fuelsplit.local"
```

e acesse `http://fuelsplit.local/auth/...` diretamente. Se o IP do Minikube não for
alcançável a partir do Windows (comum com o driver `docker`), use `minikube tunnel`
em outro terminal administrador como alternativa.

**Em macOS/Linux**: editar `/etc/hosts` com `minikube ip` ou usar `minikube tunnel`
normalmente, como de costume.

Rotas expostas (mesmo mapeamento do `nginx.conf` do docker-compose):

| Rota      | Serviço              |
|-----------|-----------------------|
| `/auth`   | auth-service           |
| `/users`  | user-group-service     |
| `/groups` | user-group-service     |
| `/trips`  | trip-billing-service   |

> Nota de fluxo de negócio (não é particularidade do k8s): `auth-service` e
> `user-group-service` têm bancos separados. Depois de `POST /auth/register`, é
> preciso também criar o perfil em `POST /users` (com o `authUserId` retornado no
> registro) antes de `/groups` reconhecer o usuário — mesmo comportamento do
> docker-compose.

## 7. Observabilidade (Prometheus + Grafana)

Prometheus roda com RBAC (`ServiceAccount` + `ClusterRole`) e descobre automaticamente
todos os pods dos microsserviços via `kubernetes_sd_configs`, usando as annotations
`prometheus.io/scrape`, `prometheus.io/path` e `prometheus.io/port` presentes nos
Deployments — ou seja, as duas réplicas de cada serviço são coletadas, sem precisar
declarar targets fixos.

Acessar os painéis via `port-forward`. **Atenção**: se você também tiver a stack do
`docker-compose` deste projeto rodando ao mesmo tempo (`docker-compose up`), ela usa
exatamente as portas `9090` e `3000` no host — para não confundir os dois Prometheus/Grafana
(o do compose e o do k8s), use portas locais diferentes:

```powershell
kubectl port-forward -n fuelsplit svc/prometheus 19090:9090
# http://localhost:19090  →  Status > Targets deve mostrar as 6 réplicas "up"
# (2x auth-service, 2x user-group-service, 2x trip-billing-service)

kubectl port-forward -n fuelsplit svc/grafana 13000:3000
# http://localhost:13000  (login: admin / admin)
# o datasource "Prometheus" já vem provisionado automaticamente, e o dashboard
# "FuelSplit — Visão Geral" (Dashboards > FuelSplit — Visão Geral) já vem pronto,
# sem precisar criar painel nenhum na mão
```

(Se você tiver certeza de que não há nada mais usando 9090/3000 no host, pode usar
esses mesmos números normalmente.)

## 8. Configuração externa (ConfigMap/Secret)

Nenhuma credencial ou endereço fica hardcoded no código — tudo vem de variáveis de
ambiente injetadas via `envFrom`:

- **ConfigMap**: host/porta/nome do banco, host do RabbitMQ, perfil Spring ativo.
- **Secret**: senhas dos bancos, credenciais do RabbitMQ (`k8s/shared/rabbitmq-credentials-secret.yaml`)
  e o segredo do JWT (`k8s/shared/jwt-secret.yaml`) — compartilhado entre
  `auth-service` (assina o token) e `user-group-service` (valida o token), por isso
  vive em um Secret único referenciado pelos dois Deployments.

## 9. Estrutura do diretório

```
k8s/
├── namespace.yaml
├── shared/                        # Secrets usados por mais de um serviço
│   ├── jwt-secret.yaml
│   └── rabbitmq-credentials-secret.yaml
├── postgres-auth/                 # Banco do auth-service
├── postgres-groups/                # Banco do user-group-service
├── postgres-trips/                 # Banco do trip-billing-service
├── rabbitmq/
├── auth-service/                  # Deployment, Service, ConfigMap, Secret, Ingress
├── user-group-service/            # Deployment, Service, ConfigMap, Secret, Ingress
├── trip-billing-service/          # Deployment, Service, ConfigMap, Secret, Ingress
└── monitoring/
    ├── prometheus/                # RBAC, ConfigMap (scrape config), Deployment, Service
    └── grafana/                   # ConfigMap (datasource + dashboard provider + dashboard JSON), Secret (admin), Deployment, Service
```

## 10. Encerrando

```powershell
kubectl delete -f k8s/namespace.yaml   # remove tudo dentro da namespace fuelsplit
minikube stop
```
