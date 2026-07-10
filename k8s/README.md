# Deploy em Kubernetes — FuelSplit / Carona Tracker

Migração dos 3 microsserviços (auth-service, user-group-service, trip-billing-service),
bancos Postgres, RabbitMQ e observabilidade (Prometheus + Grafana) do `docker-compose.yml`
para um cluster **Minikube**, com múltiplas réplicas, `ConfigMap`/`Secret` para
configuração e `Ingress` para expor as APIs.

## 1. Pré-requisitos

- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- Docker (para buildar as imagens)

## 2. Subir o cluster

```bash
minikube start --cpus=4 --memory=6144
minikube addons enable ingress
```

Aguarde o `ingress-nginx` ficar pronto:

```bash
kubectl get pods -n ingress-nginx --watch
```

## 3. Buildar as imagens dentro do Minikube

O Minikube tem seu próprio daemon Docker. Apontando o terminal para ele, as imagens
buildadas ficam disponíveis para o cluster sem precisar de um registry externo
(por isso os Deployments usam `imagePullPolicy: Never`).

```bash
eval $(minikube docker-env)

docker build -t auth-service:local ./auth-service
docker build -t user-group-service:local ./user-group-service
docker build -t trip-billing-service:local ./trip-billing-service
```

> Repita `eval $(minikube docker-env)` em todo terminal novo antes de re-buildar
> imagens. Para voltar a usar o Docker normal da sua máquina, rode `eval $(minikube docker-env -u)`.

## 4. Aplicar os manifests

A `namespace` precisa existir antes do resto (o restante dos recursos referencia
`namespace: fuelsplit`):

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -R -f k8s/
```

Acompanhe a subida dos pods:

```bash
kubectl get pods -n fuelsplit --watch
```

Todos os pods devem chegar em `Running`/`Ready`. Os bancos demoram alguns segundos
para passar no healthcheck (`pg_isready`); os microsserviços só ficam `Ready` depois
que o Postgres e o RabbitMQ correspondentes já estiverem de pé.

## 5. Evidência de múltiplas réplicas

Cada microsserviço (`auth-service`, `user-group-service`, `trip-billing-service`)
sobe com `replicas: 2`:

```bash
kubectl get deployments -n fuelsplit
kubectl get pods -n fuelsplit -o wide -l app=auth-service
kubectl get pods -n fuelsplit -o wide -l app=user-group-service
kubectl get pods -n fuelsplit -o wide -l app=trip-billing-service
```

Para forçar/testar escalabilidade manualmente:

```bash
kubectl scale deployment auth-service -n fuelsplit --replicas=3
kubectl get pods -n fuelsplit -l app=auth-service
```

## 6. Acessando a aplicação (Ingress)

Descubra o IP do Minikube e mapeie o host usado nos manifests (`fuelsplit.local`):

```bash
minikube ip
# adicione ao /etc/hosts:  <IP_DO_MINIKUBE>  fuelsplit.local
```

No macOS/Linux, se o driver do Minikube não expõe o IP diretamente na rede do host
(ex.: driver Docker), use `minikube tunnel` em outro terminal (mantenha rodando) e
acesse via `127.0.0.1`:

```bash
minikube tunnel
# em outro terminal:
curl http://fuelsplit.local/auth/...
```

Rotas expostas (mesmo mapeamento do `nginx.conf` do docker-compose):

| Rota      | Serviço              |
|-----------|-----------------------|
| `/auth`   | auth-service           |
| `/users`  | user-group-service     |
| `/groups` | user-group-service     |
| `/trips`  | trip-billing-service   |

## 7. Observabilidade (Prometheus + Grafana)

Prometheus roda com RBAC (`ServiceAccount` + `ClusterRole`) e descobre automaticamente
todos os pods dos microsserviços via `kubernetes_sd_configs`, usando as annotations
`prometheus.io/scrape`, `prometheus.io/path` e `prometheus.io/port` presentes nos
Deployments — ou seja, as duas réplicas de cada serviço são coletadas, sem precisar
declarar targets fixos.

Acessar os painéis via `port-forward`:

```bash
kubectl port-forward -n fuelsplit svc/prometheus 9090:9090
# http://localhost:9090  →  Status > Targets deve mostrar os pods "up"

kubectl port-forward -n fuelsplit svc/grafana 3000:3000
# http://localhost:3000  (login: admin / admin)
# o datasource "Prometheus" já vem provisionado automaticamente
```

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
    └── grafana/                   # ConfigMap (datasource), Secret (admin), Deployment, Service
```

## 10. Encerrando

```bash
kubectl delete -f k8s/namespace.yaml   # remove tudo dentro da namespace fuelsplit
minikube stop
```
