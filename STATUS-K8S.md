# Status — Trabalho Prático 3 (Kubernetes)

Este arquivo resume o que já foi feito para a migração do projeto para Kubernetes,
o que ainda falta e os próximos passos para deixar tudo pronto para a avaliação.
Instruções de execução completas e detalhadas estão em [`k8s/README.md`](./k8s/README.md).

## 1. O que já foi feito

### 1.1 Ajustes no código das aplicações

- **`auth-service`** e **`trip-billing-service`**: adicionadas as dependências
  `spring-boot-starter-actuator` e `micrometer-registry-prometheus` (nos `pom.xml`),
  além do bloco `management:` nos `application.yml/yaml` expondo
  `/actuator/health` e `/actuator/prometheus`. Antes disso, o `prometheus.yml`
  original já tentava coletar métricas desses dois serviços, mas eles não tinham
  a dependência — ou seja, o scrape nunca funcionava de fato.
- **`auth-service`**: o `jwt.secret` estava hardcoded no `application.yaml`; foi
  parametrizado para `${JWT_SECRET:...}`, igual já era feito no `user-group-service`.
- **`trip-billing-service`**: `RABBITMQ_USER`/`RABBITMQ_PASS` estavam hardcoded
  como `guest`/`guest`; foram parametrizados via variável de ambiente.
- Validado: os dois serviços alterados compilam (`./mvnw compile`) e as imagens
  Docker (`auth-service:local`, `trip-billing-service:local`) foram buildadas
  com sucesso localmente para confirmar que o `Dockerfile` continua funcionando.

### 1.2 Diretório `k8s/` (43 manifests)

Criado do zero, cobrindo os 3 microsserviços + toda a infraestrutura de apoio:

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
  annotations `prometheus.io/scrape`, em vez de targets fixos — assim ele enxerga
  as 2 réplicas de cada serviço sem configuração manual. Grafana já vem com o
  datasource do Prometheus provisionado automaticamente.

### 1.3 Validações já realizadas (sem cluster)

- Todos os 43 YAMLs foram parseados com sucesso (`yaml.safe_load_all`), sem erros
  de sintaxe.
- `docker compose config` no `docker-compose.yml` original continua válido.
- `./mvnw compile` roda limpo no `auth-service` e `trip-billing-service` com as
  novas dependências.
- `docker build` das imagens `auth-service:local` e `trip-billing-service:local`
  concluído com sucesso (confirma que o `Dockerfile` gera a imagem final
  corretamente com as mudanças).

## 2. O que falta

**Tudo que exige um cluster Kubernetes rodando de verdade.** O ambiente onde esse
trabalho foi feito não tem Minikube instalado, então nada abaixo foi executado
ainda — só preparado:

- [ ] Instalar/iniciar o Minikube na sua máquina
- [ ] Buildar as 3 imagens (`auth-service`, `user-group-service`,
      `trip-billing-service`) **dentro do daemon Docker do Minikube**
      (os builds já feitos foram no Docker local, não valem para o cluster)
- [ ] Aplicar os manifests (`kubectl apply -f k8s/namespace.yaml` seguido de
      `kubectl apply -R -f k8s/`)
- [ ] Confirmar que todos os pods sobem e ficam `Running`/`Ready`
      (bancos, RabbitMQ, os 3 microsserviços com 2 réplicas cada, Prometheus,
      Grafana)
- [ ] Testar a aplicação de ponta a ponta através do Ingress (registro/login via
      `/auth`, criação de grupo via `/groups`, etc.) para confirmar que a
      migração não quebrou nenhum fluxo
- [ ] Confirmar no Prometheus (`Status > Targets`) que os serviços aparecem
      `UP`, incluindo as duas réplicas de cada
- [ ] Confirmar no Grafana que o datasource Prometheus está funcionando e que dá
      para consultar as métricas coletadas
- [ ] Capturar evidências (prints/output de `kubectl get pods -o wide`) para o
      entregável, mostrando múltiplos pods em execução por serviço

## 3. Próximos passos (ordem sugerida)

1. `minikube start --cpus=4 --memory=6144`
2. `minikube addons enable ingress`
3. `eval $(minikube docker-env)` e buildar as 3 imagens:
   ```bash
   docker build -t auth-service:local ./auth-service
   docker build -t user-group-service:local ./user-group-service
   docker build -t trip-billing-service:local ./trip-billing-service
   ```
4. `kubectl apply -f k8s/namespace.yaml`
5. `kubectl apply -R -f k8s/`
6. `kubectl get pods -n fuelsplit --watch` até tudo ficar `Running`
7. Configurar `/etc/hosts` (ou `minikube tunnel`) para acessar `fuelsplit.local`
   e testar as rotas da API
8. `kubectl port-forward -n fuelsplit svc/prometheus 9090:9090` e
   `svc/grafana 3000:3000` para conferir a observabilidade
9. Rodar `kubectl scale deployment <nome> -n fuelsplit --replicas=3` em algum
   serviço como demonstração extra de escalabilidade (opcional, mas reforça a
   evidência pedida no item 4.2 do enunciado)
10. Coletar as evidências (prints) para o relatório/entrega

Se algum passo der erro, colar o output aqui para diagnóstico — o setup foi
todo escrito e validado estaticamente, mas só a execução real no cluster vai
confirmar que está 100% funcional.
