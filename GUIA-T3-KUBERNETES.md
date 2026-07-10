# Guia Completo — Trabalho Prático 3 (Kubernetes)

> Documento escrito para quem não é da área técnica conseguir entender o que foi
> feito, por quê, o que mudou em relação ao T2, e principalmente **como
> demonstrar tudo isso para o professor**.

---

## 0. Visão macro — o que exatamente está rodando na sua máquina

Antes de entrar em detalhe, vale entender a "boneca russa" de camadas que está
ativa agora no seu computador. De fora para dentro:

```
Seu computador Windows
└── Docker Desktop (liga uma máquina virtual Linux escondida)
    └── Minikube (usa essa máquina virtual para criar um cluster Kubernetes)
        └── Cluster Kubernetes (o "sistema operacional" que gerencia tudo abaixo)
            └── Namespace "fuelsplit" (uma "gaveta" isolada dentro do cluster,
                onde moram só as coisas deste projeto)
                ├── 3 bancos de dados (Postgres) — 1 pod cada
                ├── 1 fila de mensagens (RabbitMQ) — 1 pod
                ├── 1 Prometheus (coleta métricas) — 1 pod
                ├── 1 Grafana (mostra dashboards) — 1 pod
                ├── auth-service — 2 pods (cópias idênticas)
                ├── user-group-service — 2 pods (cópias idênticas)
                └── trip-billing-service — 2 pods (cópias idênticas)
```

Total: **12 pods** rodando ao mesmo tempo dentro de **1 máquina virtual** que o
Docker Desktop mantém escondida. Um "pod" é, na prática, um contêiner Docker
rodando de forma gerenciada — a mesma tecnologia de container que vocês já usavam
no T2, só que agora quem decide onde/quando cada container roda é o Kubernetes,
não você digitando `docker run`.

### 0.1 Como cada peça foi construída (o "build")

- **Os 3 microsserviços** (`auth-service`, `user-group-service`,
  `trip-billing-service`): cada um tem um `Dockerfile` na sua pasta, que descreve
  a receita "pegue o código Java, compile com Maven, empacote num JAR, coloque
  dentro de uma imagem com Java instalado". O comando `docker build` lê essa
  receita e gera uma **imagem** (`auth-service:local`, etc.) — um pacote pronto
  para rodar, sem precisar instalar Java/Maven na hora de executar.
- **Os bancos, a fila, o Prometheus e o Grafana**: não construímos nada — usamos
  imagens já prontas, publicadas pelos próprios criadores dessas ferramentas
  (`postgres:16-alpine`, `rabbitmq:3.12-management-alpine`,
  `prom/prometheus:v2.51.0`, `grafana/grafana:10.4.2`). O Kubernetes baixa essas
  imagens da internet na primeira vez que sobe o cluster.
- **As imagens dos 3 microsserviços foram construídas *dentro* do Minikube**
  (não no Docker "normal" do Windows) — por isso o cluster não depende de nenhum
  repositório externo de imagens (registry) para funcionar; ele já tem tudo que
  precisa guardado localmente.
- **Os arquivos `.yaml` dentro de `k8s/`** são as "plantas baixas" que dizem ao
  Kubernetes: "quero 2 cópias do auth-service, usando a imagem tal, escutando na
  porta tal, com essas variáveis de ambiente, exposto nessa rota". O comando
  `kubectl apply -f k8s/` lê essas plantas e o Kubernetes se encarrega de deixar
  a realidade igual ao que está descrito nelas — inclusive **corrigindo sozinho**
  se algo sair do combinado (por isso, se um pod morre, um novo aparece sozinho).

### 0.2 O que "orquestrar" quer dizer na prática

Repare que você não roda nenhum desses 12 pods manualmente, um por um. Você só
diz ao Kubernetes o **estado desejado** ("quero 2 cópias de cada microsserviço,
sempre saudáveis") e ele fica de olho, o tempo todo, garantindo isso — reiniciando
o que cai, distribuindo os pedidos entre as réplicas, etc. É essa vigilância
automática, 24/7, que separa "eu subi uns containers" de "eu tenho um sistema
orquestrado".

---

## 1. Resumo em uma frase

O projeto (3 microsserviços + bancos de dados + fila de mensagens + monitoramento)
que antes rodava espalhado em serviços de nuvem gratuitos (Render) agora roda
**inteiro dentro de um cluster Kubernetes local** (Minikube), com múltiplas cópias
de cada serviço rodando ao mesmo tempo, e um painel de monitoramento (Prometheus +
Grafana) observando tudo de dentro do próprio cluster.

---

## 2. O que mudou do T2 para o T3 (e por quê)

### 2.1 O modelo do T2

No T2 ("CI/CD e Observabilidade"), cada integrante do grupo era dono de **um**
microsserviço, e o modelo de implantação era:

| Aspecto | Como era no T2 |
|---|---|
| Onde rodava | Um serviço de nuvem gratuito (Render ou equivalente), um "site" por microsserviço |
| Quem cuidava de subir o serviço | O próprio Render — você mandava o código, ele criava e rodava o container |
| Múltiplas cópias do serviço? | Não era exigido — cada serviço rodava como uma instância só |
| Ambientes | Duas URLs por serviço: uma de "DEV" (branch `develop`) e uma de "HOMOL" (branch `main`) |
| Pipeline | Um GitHub Actions por serviço, cada aluno com o seu |
| Observabilidade | Prometheus/Grafana também hospedados (localmente ou em algum serviço), apontando para as URLs públicas de cada serviço |

Ou seja: **cada peça vivia isolada**, comunicando-se pela internet, e a
responsabilidade de "manter o serviço no ar" era do Render.

### 2.2 O modelo do T3

No T3 ("Deploy em Kubernetes"), a proposta é diferente: **tirar a nuvem paga da
equação** e colocar você mesmo no controle de orquestrar tudo, localmente, com a
mesma ferramenta que empresas usam em produção (Kubernetes).

| Aspecto | Como é agora no T3 |
|---|---|
| Onde roda | Dentro de um cluster Kubernetes local, criado com o Minikube, na sua própria máquina |
| Quem cuida de subir o serviço | O próprio Kubernetes — você descreve em arquivos (`k8s/*.yaml`) como cada peça deve rodar, e o Kubernetes garante que ela fique daquele jeito |
| Múltiplas cópias do serviço? | **Sim, obrigatório** — cada um dos 3 microsserviços roda com 2 cópias (réplicas) simultâneas |
| Ambientes | Não existe mais DEV/HOMOL separados — é um único cluster, mas com "vida" para escalar e se autorrecuperar |
| Pipeline | Fora do escopo desta entrega (o enunciado do T3 não exige CI/CD como item avaliado — o foco é 100% Kubernetes + Observabilidade) |
| Observabilidade | Prometheus e Grafana **rodam dentro do próprio cluster**, como mais dois "moradores" dele, descobrindo sozinhos onde estão as réplicas dos outros serviços |

### 2.3 A ideia por trás da mudança

O T2 ensinou "como publicar um serviço na nuvem com pipeline automatizado".
O T3 ensina "como um conjunto de serviços é **orquestrado** — ou seja, como
garantir que várias cópias de cada serviço fiquem de pé ao mesmo tempo, se
autorrecuperem quando algo cai, e sejam monitoradas — sem depender de uma nuvem
paga fazer esse trabalho por você".

É a diferença entre **"hospedar um site"** (T2) e **"operar um sistema
distribuído"** (T3). O Kubernetes é a ferramenta padrão da indústria para esse
segundo problema.

---

## 3. O que já existia antes desta etapa (trabalho do Felipe)

Antes de eu (Claude) entrar, o Felipe já tinha feito a parte de planejamento e
"papel" da migração:

- Criou os **43 arquivos** dentro da pasta `k8s/`, um conjunto completo de
  `Deployment`, `Service`, `ConfigMap`, `Secret` e `Ingress` para cada um dos 3
  microsserviços, mais os bancos de dados, o RabbitMQ e o Prometheus/Grafana.
- Ajustou o código dos serviços `auth-service` e `trip-billing-service` para
  expor métricas (Actuator + Prometheus) e parametrizar segredos (JWT, RabbitMQ)
  em vez de deixá-los fixos no código.
- Validou tudo isso **estaticamente** — ou seja, conferiu que os arquivos YAML
  não tinham erro de sintaxe, que o código compilava, que as imagens Docker
  buildavam. Mas **nunca chegou a rodar em um cluster Kubernetes de verdade**,
  porque a máquina dele não tinha o Minikube instalado.

Isso ficou registrado no arquivo `STATUS-K8S.md`, que ele gerou com o Claude dele
e te passou para continuar o trabalho.

---

## 4. O que eu fiz nesta etapa (passo a passo)

### 4.1 Revisão do que já existia

Antes de mexer em qualquer coisa, revisei os 43 manifests do Felipe, o código dos
3 microsserviços e os arquivos originais (`docker-compose.yml`, `nginx.conf`)
linha por linha, comparando um com o outro. O trabalho dele estava **quase todo
certo** — nomes de variáveis, portas, credenciais, rotas do Ingress, tudo batendo
certinho. Encontrei só um problema real de código, que detalho abaixo.

### 4.2 Bug corrigido #1 — Segurança bloqueando o próprio monitoramento

**O problema:** o código do `auth-service` e do `user-group-service` usa Spring
Security para proteger as rotas da API (exigir login). Só que a lista de rotas
"livres" (sem precisar de login) não incluía o endereço interno que o Kubernetes
usa para perguntar "você está vivo?" (`/actuator/health`) nem o que o Prometheus
usa para coletar métricas (`/actuator/prometheus`).

**Consequência, se não corrigido:** o Kubernetes pergunta "você está bem?" para
esses dois serviços, recebe um "não autorizado" como resposta, interpreta isso
como "o serviço não está saudável", e **mata e reinicia o container em loop, para
sempre**. Ou seja, os dois serviços nunca ficariam prontos, e o Prometheus nunca
conseguiria coletar métricas deles.

**Correção:** adicionei essas duas rotas internas à lista de rotas livres, em
`auth-service/.../config/SecurityConfig.java` e
`user-group-service/.../config/SecurityConfig.java`. Uma linha em cada arquivo.

### 4.3 Preparar o ambiente e subir o cluster de verdade

Esta era a parte que faltava — o Felipe não tinha como testar isso, e o
enunciado do T3 **exige explicitamente** que o cluster esteja funcionando de
verdade no momento da avaliação. Então:

1. Iniciei o Docker Desktop (precisa estar rodando para o Minikube funcionar).
2. Instalei o Minikube nesta máquina Windows.
3. Subi um cluster Kubernetes local com o Minikube.
4. Buildei as 3 imagens Docker dos microsserviços dentro do próprio cluster
   (assim ele não depende de baixar nada da internet para rodar os serviços).
5. Apliquei todos os 43 manifests do Felipe no cluster (`kubectl apply`).

### 4.4 Bugs que só apareceram ao rodar de verdade

Aqui é o motivo pelo qual "rodar de verdade" era importante — apareceram dois
problemas que **nenhuma revisão de arquivo teria pego**, só apareceram com o
cluster realmente ligado:

**Bug #2 — Pouca CPU disponível.** Na primeira tentativa (4 CPUs alocadas ao
Minikube), com 12 "moradores" (bancos, fila, monitoramento, 6 cópias dos
microsserviços) todos tentando ligar ao mesmo tempo, a máquina virtual do
Kubernetes ficou sobrecarregada. Os processos demoravam tanto para iniciar
(disputando CPU entre si) que o Kubernetes achava que eles tinham travado e ia
matando e reiniciando tudo em loop — inclusive coisas que não tinham nada de
errado, como os bancos de dados. **Correção:** recriei o cluster com mais CPU
alocada (8 de 16 disponíveis nesta máquina).

**Bug #3 — Um problema derrubando o resto em cascata.** Mesmo com mais CPU, o
RabbitMQ (fila de mensagens) ainda demorava para estabilizar. E como o "health
check" dos outros 2 microsserviços que dependem dele verificava tudo junto num
endereço só (`/actuator/health`, que reporta "não estou bem" se o RabbitMQ está
fora do ar), toda vez que o RabbitMQ soluçava, o Kubernetes matava e reiniciava
os microsserviços também — mesmo eles estando perfeitamente saudáveis, só
esperando o RabbitMQ voltar. **Correção:** separei a checagem em duas perguntas
diferentes — "o processo está vivo?" (não depende de mais nada) e "está pronto
para receber pedidos?" (aí sim pode depender do banco/fila) — e troquei a forma
como o próprio Kubernetes verifica o RabbitMQ por uma checagem mais leve.

Depois dessas duas correções, o cluster ficou **totalmente estável**: os 12
pods (unidades de execução do Kubernetes) ficaram de pé com **zero reinícios**.

### 4.5 Validação de ponta a ponta

Por fim, testei o sistema inteiro como um usuário real testaria:

- Cadastro de usuário → login → criação de perfil → consulta de grupos → consulta
  de viagens, tudo passando pela "porta de entrada" do cluster (o Ingress),
  exatamente como passava pelo Nginx no `docker-compose` antes.
- Conferido no Prometheus que as 6 réplicas (2 de cada um dos 3 serviços) estão
  sendo monitoradas e aparecem como "up".
- Conferido no Grafana que ele consegue conversar com o Prometheus e puxar as
  métricas coletadas.

### 4.6 Grafana sem dashboard nenhum

Ao testar o Grafana pela primeira vez, ele abria certinho, mas a tela vinha
vazia — o Felipe tinha provisionado só a "conexão" com o Prometheus (o
datasource), não nenhum painel visual. Criei um dashboard completo
("FuelSplit — Visão Geral"), com 6 painéis (réplicas ativas, requisições por
segundo, latência, memória, erros, uptime), e configurei o Grafana para
carregá-lo sozinho sempre que sobe — sem precisar montar nada na interface na
hora da apresentação. Ver seção 6.5 para os detalhes.

### 4.7 Documentação atualizada

Reescrevi o `k8s/README.md` (instruções técnicas de como rodar, em PowerShell,
já que esta máquina é Windows) e o `STATUS-K8S.md` (registro do que foi feito e
validado), e criei este arquivo que você está lendo agora.

---

## 5. O que está pronto, comparado com o que o professor vai cobrar

Baseado no enunciado do T3 (`Trabalho Pratico 3 - v2 .pdf`):

| Exigência do enunciado | Situação |
|---|---|
| Diretório `k8s/` com os manifests | ✅ 43 arquivos, cobrindo os 3 microsserviços + infraestrutura |
| Deployment, Service, ConfigMap, Secret, Ingress **por microsserviço** | ✅ Cada um dos 3 tem seu próprio conjunto completo |
| Nenhuma configuração fixa no código | ✅ Tudo vem de ConfigMap/Secret |
| Mínimo 2 réplicas por microsserviço | ✅ `replicas: 2`, confirmado rodando |
| Evidência de múltiplos pods em execução | ✅ `kubectl get pods` mostra as 2 cópias de cada serviço |
| Prometheus rodando dentro do cluster | ✅ |
| Grafana rodando dentro do cluster | ✅ |
| Cluster funcional no momento da avaliação | ✅ (cluster está de pé agora — ver seção 7 sobre como deixá-lo pronto no dia) |
| README com instruções de execução | ✅ `k8s/README.md` |

---

## 6. Como usar o que foi construído (comandos essenciais)

Tudo roda pelo terminal (PowerShell, já que sua máquina é Windows). Os comandos
abaixo são os mesmos que estão documentados em detalhe no `k8s/README.md` —
aqui vai só o "essencial" para você conseguir operar sozinho.

### 6.1 Ver se o cluster está de pé

```powershell
minikube status
kubectl get pods -n fuelsplit
```

Se aparecer uma lista de 12 "pods" com status `Running` e `1/1` na coluna
`READY`, está tudo funcionando.

### 6.2 Se o cluster estiver desligado, religar

```powershell
minikube start --driver=docker --cpus=8 --memory=7000
kubectl get pods -n fuelsplit --watch
```

Espere até todos os pods ficarem `Running`/`1/1` (pode levar 1-2 minutos, e é
normal ver 1 ou 2 reinícios nos primeiros segundos enquanto os bancos de dados
sobem — isso não é erro).

### 6.3 Acessar a aplicação (testar as rotas da API)

```powershell
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

Deixe esse comando rodando em um terminal, e em outro:

```powershell
$body = @{ email = "professor@teste.com"; password = "senha123" } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8080/auth/register" -Method Post `
  -Headers @{ Host = "fuelsplit.local" } -ContentType "application/json" -Body $body
```

#### 6.3.1 Fluxo completo (registro → perfil → grupo → viagem)

O exemplo acima só cadastra o login. Para demonstrar o sistema de verdade
(dividir o custo de uma viagem entre participantes), o roteiro completo — já
testado e funcionando de ponta a ponta — é este. Cole tudo de uma vez, na mesma
janela do PowerShell (com o `port-forward` acima já rodando em outro terminal):

```powershell
# 1) Registrar usuário no auth-service
$loginBody = @{ email = "professor@teste.com"; password = "senha123" } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8080/auth/register" -Method Post `
  -Headers @{ Host = "fuelsplit.local" } -ContentType "application/json" -Body $loginBody

# 2) Login (pega o token)
$login = Invoke-RestMethod -Uri "http://localhost:8080/auth/login" -Method Post `
  -Headers @{ Host = "fuelsplit.local" } -ContentType "application/json" -Body $loginBody
$token = $login.token
$headers = @{ Host = "fuelsplit.local"; Authorization = "Bearer $token" }

# 3) Criar o perfil no user-group-service (usa o userId retornado no passo 2)
$profileBody = @{ authUserId = $login.userId; name = "Professor Teste"; email = "professor@teste.com"; phone = "47999999999" } | ConvertTo-Json
$profile = Invoke-RestMethod -Uri "http://localhost:8080/users" -Headers $headers -Method Post -ContentType "application/json" -Body $profileBody

# 4) Criar um grupo (quem cria vira dono/OWNER automaticamente)
$groupBody = @{ name = "Grupo Demo"; baseDistanceKm = 12.5; fuelPricePerLiter = 5.89 } | ConvertTo-Json
$group = Invoke-RestMethod -Uri "http://localhost:8080/groups" -Headers $headers -Method Post -ContentType "application/json" -Body $groupBody

# 5) Registrar uma viagem (trip) nesse grupo
$tripBody = @{
    groupId = $group.id
    date = "2026-07-10"
    distanceKm = 12.5
    fuelConsumptionKmL = 12.0
    fuelPricePerLiter = 5.89
    originLat = -27.0
    originLng = -49.6
    participantIds = @($profile.id)
} | ConvertTo-Json
$trip = Invoke-RestMethod -Uri "http://localhost:8080/trips" -Headers $headers -Method Post -ContentType "application/json" -Body $tripBody
$trip | ConvertTo-Json -Depth 5
```

O `$trip` retornado já mostra o **custo total calculado automaticamente**
(distância ÷ consumo × preço do combustível) dividido entre os participantes —
essa é a regra de negócio do `trip-billing-service` rodando de verdade dentro
do pod.

> **Cuidado com um detalhe do PowerShell**: se você salvar um valor (como o
> `groupId`) num arquivo temporário e ler de volta com `Get-Content -Raw` para
> usar depois, ele volta "contaminado" com propriedades extras do PowerShell
> (`PSPath`, etc.) e quebra o JSON enviado. Prefira manter tudo numa sessão só,
> como no roteiro acima, em vez de salvar em arquivo e reabrir depois.

#### 6.3.2 Como provar que os dados ficaram salvos no banco de verdade

Os 3 microsserviços **não compartilham banco** — cada um tem seu próprio
Postgres dentro do cluster. Para entrar em cada um e rodar uma consulta SQL
direto (sem precisar instalar nenhum cliente de banco na sua máquina — o `psql`
já vem dentro do container do Postgres):

```powershell
# Usuário criado no auth-service (banco authdb)
$pod = kubectl get pods -n fuelsplit -l app=postgres-auth -o jsonpath='{.items[0].metadata.name}'
kubectl exec -n fuelsplit $pod -- psql -U auth_user -d authdb -c "SELECT id, email, role, created_at FROM auth_users;"

# Perfil e grupo criados no user-group-service (banco groupsdb, schema users_groups)
$pod = kubectl get pods -n fuelsplit -l app=postgres-groups -o jsonpath='{.items[0].metadata.name}'
kubectl exec -n fuelsplit $pod -- psql -U groups_user -d groupsdb -c "SELECT id, name, email FROM users_groups.users;"
kubectl exec -n fuelsplit $pod -- psql -U groups_user -d groupsdb -c "SELECT id, name, status FROM users_groups.carona_groups;"

# Viagem criada no trip-billing-service (banco tripsdb)
$pod = kubectl get pods -n fuelsplit -l app=postgres-trips -o jsonpath='{.items[0].metadata.name}'
kubectl exec -n fuelsplit $pod -- psql -U trips_user -d tripsdb -c "SELECT id, group_id, distance_km, total_cost, created_at FROM trips;"
kubectl exec -n fuelsplit $pod -- psql -U trips_user -d tripsdb -c "SELECT id, trip_id, user_id, amount_owed, paid FROM trip_participants;"
```

Isso é **ótimo para mostrar ao professor**: você registra algo pela API (passo
6.3.1) e, na sequência, entra direto no banco rodando dentro do pod e mostra a
linha nova lá — prova visual de ponta a ponta.

> Nota de fluxo de negócio (não é particularidade do Kubernetes): como
> `auth-service` e `user-group-service` têm bancos separados, depois de
> `POST /auth/register` é preciso também criar o perfil em `POST /users` (passo 3
> acima) antes de `/groups` reconhecer o usuário — mesmo comportamento que já
> existia no docker-compose.

### 6.4 Ver o Prometheus (monitoramento)

```powershell
kubectl port-forward -n fuelsplit svc/prometheus 19090:9090
```

Abra `http://localhost:19090` no navegador → menu **Status > Targets**.

### 6.5 Ver o Grafana (dashboards)

```powershell
kubectl port-forward -n fuelsplit svc/grafana 13000:3000
```

Abra `http://localhost:13000` no navegador → login `admin` / `admin`.

> **Atualização**: no início, o Felipe só tinha configurado a *conexão* do
> Grafana com o Prometheus (o "datasource"), mas nenhum *dashboard* — por isso,
> ao abrir, a tela vinha vazia. Criei e provisionei um dashboard pronto,
> **"FuelSplit — Visão Geral (Kubernetes)"**, que já aparece automaticamente na
> tela inicial (`Dashboards` no menu à esquerda) assim que o Grafana sobe — não
> precisa criar nada na mão. Ele mostra, em tempo real:
> - quantas réplicas de cada microsserviço estão de pé (o painel de cima, que
>   deve mostrar "2" para os 3 serviços — ótimo para provar a réplicação ao
>   professor com um único olhar);
> - requisições HTTP por segundo, por serviço;
> - latência (p99) por serviço;
> - memória da JVM usada por pod;
> - taxa de erros 5xx;
> - tempo que cada pod está no ar (uptime).
>
> Esse dashboard está definido como código em
> `k8s/monitoring/grafana/configmap-dashboards.yaml` — ou seja, ele nasce pronto
> toda vez que o cluster sobe, sem depender de alguém montar os painéis na mão
> pela interface (essa técnica se chama "dashboard as code").

### 6.6 Desligar tudo no final

```powershell
minikube stop
```

(Isso só "pausa" o cluster — os dados e a configuração continuam salvos, e
`minikube start` no dia seguinte traz tudo de volta do jeito que estava.)

---

## 7. Roteiro para apresentar ao professor

Sugestão de ordem para a demonstração, do mais simples/visual para o mais técnico:

### Passo 1 — Mostrar a estrutura de arquivos (1 min)

Abra a pasta `k8s/` e mostre a organização: uma pasta por microsserviço, cada
uma com `deployment.yaml`, `service.yaml`, `configmap.yaml`, `secret.yaml`,
`ingress.yaml`. Isso já responde visualmente ao requisito "estrutura de deploy".

### Passo 2 — Mostrar o cluster rodando (2 min)

```powershell
kubectl get pods -n fuelsplit -o wide
```

Aponte para a coluna `READY` (`1/1` em todos) e para os nomes repetidos
(`auth-service-xxxxx-aaaaa` e `auth-service-xxxxx-bbbbb`) — isso é a prova visual
das **múltiplas réplicas** exigidas no enunciado.

```powershell
kubectl get deployments -n fuelsplit
```

Mostra a coluna `READY` como `2/2` para os 3 microsserviços — outra forma de
provar a réplicação.

### Passo 3 — Demonstração ao vivo de escalabilidade (2 min, opcional mas impressiona)

```powershell
kubectl scale deployment auth-service -n fuelsplit --replicas=3
kubectl get pods -n fuelsplit -l app=auth-service --watch
```

Mostra, em tempo real, uma terceira cópia do serviço subindo sozinha. Depois
volte para 2:

```powershell
kubectl scale deployment auth-service -n fuelsplit --replicas=2
```

### Passo 4 — Mostrar a API funcionando de ponta a ponta (3 min)

Use o roteiro completo da seção 6.3.1 (registro → login → perfil → grupo →
viagem) — termine mostrando o `$trip` com o custo calculado. Se quiser reforçar
ainda mais, use a seção 6.3.2 para entrar no banco de dados e mostrar a linha
recém-criada, provando que não é só uma resposta bonita da API, o dado ficou
persistido de verdade.

### Passo 5 — Mostrar o Prometheus coletando métricas (2 min)

Comandos da seção 6.4. Na tela **Status > Targets**, mostre que aparecem 6
linhas (2 de cada serviço), todas em verde/`UP`. Isso prova a observabilidade
funcionando dentro do cluster, coletando de todas as réplicas automaticamente.

### Passo 6 — Mostrar o Grafana com o dashboard (2 min)

Comandos da seção 6.5. No menu à esquerda, vá em **Dashboards** e abra
"FuelSplit — Visão Geral (Kubernetes)". Aponte para o painel de réplicas no
topo (mostra "2" para os 3 serviços) e, se quiser, gere mais tráfego repetindo
o roteiro da seção 6.3.1 em outro terminal enquanto o dashboard está aberto —
os gráficos de requisições por segundo se atualizam sozinhos a cada 15s.

### Passo 7 — Fechar com a documentação

Mostre o `k8s/README.md` (instruções completas) e o `STATUS-K8S.md` (registro
do que foi validado) como os entregáveis escritos.

---

## 8. Perguntas que o professor pode fazer (e como responder)

**"Por que vocês usaram Minikube e não um cluster na nuvem?"**
O próprio enunciado pede um cluster local (Minikube), justamente para não
depender de custos de nuvem — é o ambiente padrão para aprender Kubernetes
antes de ir para produção.

**"O que acontece se um pod cair?"**
O Kubernetes detecta (pelo "health check") e sobe outro automaticamente para
repor — é o que chamamos de auto-healing. Dá pra demonstrar matando um pod
manualmente: `kubectl delete pod <nome> -n fuelsplit` e mostrando que um novo
aparece sozinho no lugar.

**"Como vocês garantem que senhas não ficam expostas no código?"**
Todas as credenciais (senha de banco, JWT, RabbitMQ) ficam em objetos `Secret`
do Kubernetes, injetados como variável de ambiente no container — nunca
escritos direto no código-fonte. Isso está documentado na seção 8 do
`k8s/README.md`.

**"E se dois microsserviços diferentes precisam da mesma credencial?"**
É o caso do JWT: tanto o `auth-service` quanto o `user-group-service` precisam
do mesmo segredo (um assina o token, o outro confere se é válido). Existe um
`Secret` único e compartilhado (`k8s/shared/jwt-secret.yaml`) referenciado
pelos dois.

**"Isso substitui o CI/CD do T2?"**
Não — o T3 tem outro foco (orquestração + observabilidade dentro do cluster).
O enunciado do T3 não pede CI/CD como item avaliado, então essa parte não foi
refeita nesta entrega; o pipeline do GitHub Actions criado no T2 continua
existindo como um trabalho anterior, separado.

---

## 9. Onde encontrar cada coisa (referência rápida)

| Quero saber sobre... | Arquivo |
|---|---|
| Instruções técnicas completas (como rodar do zero) | `k8s/README.md` |
| Registro do que foi feito e validado | `STATUS-K8S.md` |
| Este resumo para explicar ao professor | `GUIA-T3-KUBERNETES.md` (este arquivo) |
| Enunciado original do T3 | `Trabalho Pratico 3 - v2 .pdf` |
| Enunciado original do T2 (para comparação) | `T2 - Especificação - DevOps-V1.pdf` |
| Configuração de cada microsserviço no Kubernetes | pastas `k8s/auth-service/`, `k8s/user-group-service/`, `k8s/trip-billing-service/` |
| Configuração de banco de dados e fila | pastas `k8s/postgres-auth/`, `k8s/postgres-groups/`, `k8s/postgres-trips/`, `k8s/rabbitmq/` |
| Configuração de monitoramento | pasta `k8s/monitoring/` |
