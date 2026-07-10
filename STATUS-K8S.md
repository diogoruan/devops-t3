# Status — Trabalho Prático 3 (Kubernetes)

Este arquivo resume o que foi feito para a migração do projeto para Kubernetes.
Instruções de execução completas e detalhadas estão em [`k8s/README.md`](./k8s/README.md).

**Status: cluster validado de ponta a ponta no Minikube. Tudo funcional.**

## 1. O que foi feito

### 1.1 Ajustes no código das aplicações

- **`auth-service`** e **`trip-billing-service`**: adicionadas as dependências
  `spring-boot-starter-actuator` e `micrometer-registry-prometheus` (nos `pom.xml`),
  além do bloco `management:` nos `application.yml/yaml` expondo
  `/actuator/health` e `/actuator/prometheus`.
- **`auth-service`**: `jwt.secret` parametrizado para `${JWT_SECRET:...}`, igual já
  era feito no `user-group-service`.
- **`trip-billing-service`**: `RABBITMQ_USER`/`RABBITMQ_PASS` parametrizados via
  variável de ambiente (antes hardcoded `guest`/`guest`).
- **`auth-service`** e **`user-group-service`**: o Spring Security bloqueava
  `/actuator/**` (só liberava rotas específicas de auth/swagger, o resto exigia
  token) — isso travava os pods desses 2 serviços em `0/1 Ready` para sempre, porque
  os probes de liveness/readiness do k8s e o scrape do Prometheus batem justamente em
  `/actuator/health` e `/actuator/prometheus` sem token. Corrigido adicionando
  `/actuator/**` ao `permitAll()` em ambos os `SecurityConfig.java`.
- Validado: os serviços alterados compilam (`./mvnw compile`) e as imagens Docker
  foram buildadas com sucesso dentro do daemon Docker do Minikube.

### 1.2 Diretório `k8s/` (43 manifests)

Cobre os 3 microsserviços + toda a infraestrutura de apoio:

```
k8s/
├── namespace.yaml                 # namespace "fuelsplit"
├── shared/                        # Secrets usados por mais de um serviço
│   ├── jwt-secret.yaml            #   compartilhado entre auth-service e user-group-service
│   └── rabbitmq-credentials-secret.yaml
├── postgres-auth/ postgres-groups/ postgres-trips/
│                                   # ConfigMap + Secret + PVC + Deployment + Service de cada banco
├── rabbitmq/                      # Deployment + Service
├── auth-service/
├── user-group-service/
├── trip-billing-service/
│                                   # cada um com: Deployment (2 réplicas), Service, ConfigMap,
│                                   # Secret e Ingress próprios
└── monitoring/
    ├── prometheus/                # RBAC (ServiceAccount/ClusterRole) + ConfigMap + Deployment + Service
    └── grafana/                   # ConfigMap (datasource) + Secret (admin) + Deployment + Service
```

Pontos de destaque:

- **Réplicas**: os 3 microsserviços sobem com `replicas: 2` (mínimo exigido).
- **ConfigMap/Secret**: nenhuma credencial ou endereço fica fixo no código —
  tudo vem via `envFrom` (ConfigMap para dados não sensíveis, Secret para senhas
  e o JWT secret).
- **Ingress**: um `Ingress` por serviço, replicando exatamente as rotas que já
  existiam no `nginx.conf` do docker-compose (`/auth`, `/users`, `/groups`, `/trips`).
- **Observabilidade**: Prometheus configurado com `kubernetes_sd_configs` (RBAC
  próprio) para descobrir automaticamente todos os pods dos microsserviços via
  annotations `prometheus.io/scrape`, em vez de targets fixos. Grafana já vem com o
  datasource do Prometheus provisionado automaticamente.
- **Probes**: `livenessProbe`/`readinessProbe` dos 3 microsserviços apontam para
  `/actuator/health/liveness` e `/actuator/health/readiness` (grupos de health
  separados do Spring Boot Actuator) em vez do `/actuator/health` agregado — evita
  que um soluço passageiro do RabbitMQ/Postgres derrube o liveness probe e reinicie
  em cascata processos Java que estavam saudáveis. O probe do RabbitMQ usa
  `tcpSocket` na porta 5672 em vez de `exec rabbitmq-diagnostics` (mais leve, evita
  timeouts sob contenção de CPU).

### 1.3 Validação em cluster real (Minikube, Windows + Docker Desktop)

- `minikube start --driver=docker --cpus=8 --memory=7000` + `minikube addons enable
  ingress`.
- As 3 imagens (`auth-service:local`, `user-group-service:local`,
  `trip-billing-service:local`) buildadas dentro do daemon Docker do Minikube.
- `kubectl apply -f k8s/namespace.yaml` + `kubectl apply -R -f k8s/`.
- **Resultado**: 12/12 pods `Running`/`Ready` (`0` restarts após estabilização) —
  3 Postgres, RabbitMQ, Prometheus, Grafana, e 2 réplicas de cada um dos 3
  microsserviços (`kubectl get deployments -n fuelsplit` mostra `2/2` para os 3).
- **API via Ingress** (port-forward do `ingress-nginx-controller` + header `Host:
  fuelsplit.local`): `POST /auth/register`, `POST /auth/login`, `POST /users`,
  `GET /users/search`, `GET /groups`, `GET /trips` — todos responderam corretamente,
  incluindo validação do JWT emitido pelo `auth-service` e aceito pelo
  `user-group-service` (segredo compartilhado via `k8s/shared/jwt-secret.yaml`).
- **Prometheus** (`Status > Targets`): 6/6 targets `up` — 2 réplicas de cada um dos
  3 microsserviços, descobertas automaticamente via `kubernetes_sd_configs`.
- **Grafana**: datasource "Prometheus" provisionado automaticamente e com healthcheck
  `OK` (`Successfully queried the Prometheus API`). Dashboard "FuelSplit — Visão
  Geral" também provisionado como código (`k8s/monitoring/grafana/configmap-dashboards.yaml`),
  com 6 painéis (réplicas ativas por serviço, requisições/s, latência p99, memória
  JVM, erros 5xx, uptime) — carrega sozinho ao subir o Grafana, sem intervenção
  manual. Confirmado com dados reais: painel de réplicas retorna `2` para os 3
  microsserviços.
- **Fluxo de negócio completo testado via API**: registro → login → criação de
  perfil → criação de grupo → registro de viagem (`trip`), com o cálculo de custo
  (distância ÷ consumo × preço do combustível) dividido entre participantes
  funcionando corretamente. Dados conferidos direto nos 3 bancos Postgres via
  `kubectl exec ... psql`.

### 1.4 Nota sobre CPU no Minikube

Com poucas CPUs alocadas ao Minikube (testado inicialmente com `--cpus=4`), o
cluster inteiro (incluindo Postgres e RabbitMQ, que não tinham relação nenhuma com
os probes ajustados) entrava em restart-loop por contenção de CPU — os processos
Java/Erlang não conseguiam terminar de inicializar dentro da janela dos probes
antes de serem mortos. Subir para `--cpus=8` (numa máquina com 16 threads
disponíveis) resolveu por completo, junto com a separação liveness/readiness citada
acima. Se for rodar em uma máquina mais limitada, aumente os `initialDelaySeconds`/
`failureThreshold` dos probes proporcionalmente.

## 2. Itens conhecidos, fora de escopo

- **RabbitMQ sem PVC**: dados perdidos em restart do pod. Aceitável para este
  trabalho acadêmico (sem estado de fila crítico).
- **Sem init-container** esperando Postgres/RabbitMQ: os microsserviços podem
  reiniciar 1-2 vezes nos primeiros minutos até as dependências ficarem prontas.
  Autorresolve.
- **CI/CD**: fora de escopo desta entrega — o enunciado não lista isso como
  entregável obrigatório e não havia pipeline pré-existente no repositório.
- **Token do SonarQube hardcoded** em `trip-billing-service/pom.xml`: não
  relacionado à migração para k8s, sinalizado mas não removido (recomenda-se
  rotacionar o token, já que pode estar exposto no histórico do git).

## 3. Para reproduzir

Ver [`k8s/README.md`](./k8s/README.md), com instruções completas em PowerShell
(Windows) e notas para bash (macOS/Linux).
