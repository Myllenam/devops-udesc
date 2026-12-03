# Biblioteca — Microsserviços e DevOps (UDESC)

Sistema acadêmico de gerenciamento de biblioteca em **Java 21 e Spring Boot**, com quatro microsserviços, **SAGA com RabbitMQ**, PostgreSQL, Nginx, CI/CD e observabilidade.

Este repositório reúne as **três etapas do trabalho**. Clique na etapa desejada para expandir sua documentação, sem sair deste README.

| Etapa | Foco | Principais entregas |
| --- | --- | --- |
| **T1 — Docker** | Execução local com Docker Compose | Subir a aplicação, seus microsserviços e dependências em containers e verificar as APIs |
| **T2 — CI/CD e ambientes** | Docker Compose, GHCR e Render | Git Flow, testes, JaCoCo, SonarQube Cloud, DEV/HOMOL, SemVer, Dependabot, Prometheus e Grafana |
| **T3 — Orquestração Kubernetes** | Minikube local | Deployments com 2 réplicas, Ingress, ConfigMaps, Secrets, PVCs, RabbitMQ, Prometheus e Grafana dentro do cluster |

> **Observação:** o T1 executa a aplicação localmente no Docker Compose; o T2 acrescenta automação, ambientes remotos e observabilidade; o T3 implanta a solução no Minikube. Não é necessário iniciar esses ambientes simultaneamente.

---

<details id="t1">
<summary><strong>🐳 T1 — Execução da Biblioteca com Docker e Docker Compose</strong> · clique para expandir</summary>

## 1. Objetivo

No **Trabalho 1**, o foco foi executar a aplicação de Biblioteca localmente com **Docker**, utilizando **Docker Compose** para subir os containers necessários. A proposta desta etapa foi colocar o sistema em funcionamento de forma conteinerizada, antes das evoluções de CI/CD (T2) e Kubernetes (T3).

## 2. Componentes executados

A aplicação é formada pelos microsserviços **Auth**, **Usuários**, **Livros** e **Empréstimos**, com um **API Gateway Nginx** na entrada. O ambiente local também utiliza **PostgreSQL** para persistência e **RabbitMQ** para a comunicação assíncrona da SAGA.

O arquivo `docker-compose.yml` organiza a execução desses componentes e suas configurações de rede, portas e variáveis de ambiente.

## 3. Pré-requisitos

- Docker Desktop (ou Docker Engine com Docker Compose)
- Git
- Portas necessárias disponíveis na máquina

## 4. Como executar

Clone o projeto e prepare as variáveis de ambiente:

```bash
git clone https://github.com/Myllenam/devops-udesc.git
cd devops-udesc
cp .env.example .env
```

Edite o arquivo `.env` e defina as variáveis necessárias, como senhas dos bancos, credenciais do RabbitMQ e segredo JWT. **Não envie o `.env` para o GitHub.**

Suba os containers:

```bash
docker compose up -d --build
```

Confira se os containers foram iniciados:

```bash
docker compose ps
```

Para consultar os logs de um serviço, por exemplo:

```bash
docker compose logs -f livros
```

## 5. Teste rápido

Com o Gateway disponível na porta HTTP `80` (configuração local padrão), teste a rota de Livros:

```bash
curl -i http://localhost/livros
```

É possível utilizar o Postman para testar as demais rotas da aplicação, incluindo autenticação e empréstimos. A documentação detalhada da API e da SAGA está na seção do **T2**.

## 6. Encerrar a aplicação

```bash
docker compose down
```

Esse comando interrompe e remove os containers e a rede criados pelo Compose, **sem apagar os volumes nomeados por padrão**. Evite `docker compose down -v` se quiser preservar os dados locais.

## 7. Resultado da etapa

A entrega do T1 consistiu em **executar o sistema localmente por meio de containers Docker**, verificando que os serviços e suas dependências podiam ser iniciados e acessados pelo ambiente conteinerizado. O T2 ampliou esse ambiente com CI/CD e deploy remoto; o T3, com orquestração Kubernetes.

</details>

---

<details id="t2">
<summary><strong>📦 T2 — Integração e entrega contínuas (Docker Compose, Render e GHCR)</strong> · clique para expandir</summary>

> **Projeto acadêmico — T2.** Os ambientes públicos utilizam serviços gratuitos do Render e podem demorar a responder após inatividade. Prometheus e Grafana executam localmente via Docker Compose e monitoram os serviços hospedados em DEV e HOMOL.

## 1. Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Microsserviços | Java 21, Spring Boot, Maven, Spring Data JPA |
| API Gateway | Nginx |
| Persistência | PostgreSQL 16; um banco por serviço no Docker Compose local e schemas segregados na hospedagem |
| Mensageria | RabbitMQ (Docker Compose local / CloudAMQP na nuvem) |
| Documentação das APIs | Springdoc / OpenAPI / Swagger UI |
| Testes e qualidade | Maven, JUnit, JaCoCo, SonarQube Cloud |
| CI/CD e imagens | GitHub Actions, Docker, GitHub Container Registry (GHCR), Render Deploy Hooks |
| Versionamento e dependências | Semantic Versioning (SemVer), Git tags, Dependabot |
| Monitoramento | Spring Boot Actuator, Micrometer, Prometheus, Grafana |

## 2. Arquitetura
```mermaid
flowchart TD
    Cliente[Cliente / Postman] --> Gateway[API Gateway — Nginx]
    Gateway --> Auth[Auth]
    Gateway --> Usuarios[Usuários]
    Gateway --> Livros[Livros]
    Gateway --> Emprestimos[Empréstimos]
    Auth <-->|HTTP| Usuarios
    Usuarios <-->|Validação JWT via HTTP| Auth
    Livros --> DBL[(PostgreSQL — schema Livros)]
    Auth --> DBA[(PostgreSQL — schema Auth)]
    Usuarios --> DBU[(PostgreSQL — schema Usuários)]
    Emprestimos --> DBE[(PostgreSQL — schema Empréstimos)]
    Emprestimos <-->|Eventos da SAGA| RabbitMQ[(RabbitMQ)]
    Livros <-->|Eventos| RabbitMQ
    Prometheus[Prometheus local] -->|HTTPS /actuator/prometheus| Auth
    Prometheus -->|HTTPS /actuator/prometheus| Usuarios
    Prometheus -->|HTTPS /actuator/prometheus| Livros
    Prometheus -->|HTTPS /actuator/prometheus| Emprestimos
    Grafana[Grafana local] --> Prometheus
```

### Responsabilidades

- **Auth:** cadastro/autenticação, emissão e validação de tokens JWT; integração com Usuários.

- **Usuários:** dados cadastrais de usuários; validação de tokens via Auth quando aplicável.

- **Livros:** cadastro, consulta e controle do acervo/estoque.

- **Empréstimos:** solicitação, consulta de status e devolução; coordenação da SAGA.

- **API Gateway:** ponto de entrada único e encaminhamento das rotas HTTP.

### SAGA de empréstimo

A solicitação `POST /emprestimos` inicia uma operação assíncrona, que recebe um identificador `sagaId`. O status pode ser consultado em `GET /emprestimos/{sagaId}`. Entre os estados previstos estão `INICIADA`, `LIVRO_RESERVADO`, `USUARIO_VALIDADO`, `CONCLUIDA` e os estados de falha/compensação. O RabbitMQ transporta eventos usados na coordenação da operação. O fluxo foi testado no ambiente DEV.

> O retorno `202 Accepted` confirma o recebimento da solicitação, **não** a conclusão da SAGA. Consulte o status até o estado terminal para confirmar o resultado.

## 3. Estrutura do repositório
```text
.
├── .github/workflows/       # CI/CD por serviço
├── api-gateway/             # Nginx e template de roteamento
├── auth/                    # Microsserviço de autenticação
├── usuarios/                # Microsserviço de usuários
├── livros/                  # Microsserviço de livros
├── emprestimos/             # Microsserviço de empréstimos / SAGA
├── monitoring/              # Docker Compose do Prometheus/Grafana
├── docker-compose.yml       # Stack de desenvolvimento local
├── .env.example             # Modelo de variáveis locais
└── README.md
```

## 4. Execução local com Docker Compose

**Pré-requisitos:** Docker com Compose; Git. Para executar serviços fora do Docker, Java 21 e Maven.
```bash
git clone https://github.com/Myllenam/devops-udesc.git
cd devops-udesc
cp .env.example .env
```

Preencha o `.env` local com os valores exigidos pelo Compose (`*_DB_PASSWORD`, `RABBITMQ_USER`, `RABBITMQ_PASSWORD`, `JWT_SECRET` etc.). **Não versione nem compartilhe as credenciais.**
```bash
docker compose up -d --build
docker compose ps
```

O Gateway local utiliza, por padrão, a porta HTTP **80**, se estiver disponível no computador:
```bash
curl -i http://localhost/livros
```

Os serviços usam os nomes Docker (`auth`, `usuarios`, `livros`, `emprestimos`) na comunicação interna. As variáveis do Compose devem apontar para esses nomes, não para as URLs do Render. Para encerrar:
```bash
docker compose down
```

Use `docker compose down -v` **somente** se quiser apagar os volumes e dados locais.

## 5. Ambientes na nuvem

Os Web Services são publicados individualmente no Render, com imagens Docker disponibilizadas pelo GHCR. Em hospedagem, o PostgreSQL é compartilhado por limitação do plano gratuito, com **um schema por microsserviço e ambiente**.

| Componente | DEV | HOMOL |
| --- | --- | --- |
| API Gateway | https://biblioteca-gateway-dev.onrender.com | https://biblioteca-gateway-homol.onrender.com |
| Auth | https://biblioteca-auth-dev.onrender.com | https://biblioteca-auth-homol.onrender.com |
| Usuários | https://biblioteca-usuarios-dev.onrender.com | https://biblioteca-usuarios-homol.onrender.com |
| Livros | https://biblioteca-livros-dev.onrender.com | https://biblioteca-livros-homol.onrender.com |
| Empréstimos | https://biblioteca-emprestimos-dev.onrender.com | https://biblioteca-emprestimos-homol.onrender.com |

**Configurações por ambiente:**

| Item | DEV | HOMOL |
| --- | --- | --- |
| Branch | `develop` | `main` |
| Tag GHCR | `:develop` | `:main` |
| Spring profile | `dev` | `homol` |
| Swagger UI / OpenAPI | Habilitados | Desabilitados |
| Schemas PostgreSQL | `dev_auth`, `dev_usuarios`, `dev_livros`, `dev_emprestimos` | `homol_auth`, `homol_usuarios`, `homol_livros`, `homol_emprestimos` |
| URLs de integração | Endpoints `-dev` | Endpoints `-homol` |

### Variáveis no Render

Os serviços Spring Boot usam, conforme suas dependências:

- `SPRING_PROFILES_ACTIVE`

- `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`

- `SPRING_DATASOURCE_HIKARI_SCHEMA`, `SPRING_JPA_PROPERTIES_HIBERNATE_DEFAULT_SCHEMA`

- `AUTH_SERVICE_URL` (em serviços que validam tokens no Auth)

- `USUARIOS_SERVICE_URL` (no Auth, para comunicação com Usuários)

- `SPRING_RABBITMQ_ADDRESSES` (em serviços que utilizam o broker)

- `METRICS_TOKEN` (quando o endpoint de métricas possuir proteção por token)

O Nginx recebe `PORT`, `AUTH_URL`, `USUARIOS_URL`, `LIVROS_URL` e `EMPRESTIMOS_URL`. Em Render, as URLs devem usar **HTTPS** e apontar para o mesmo ambiente.

> **Isolamento de mensageria:** os ambientes podem compartilhar uma instância CloudAMQP, mas as filas/exchanges e os consumidores devem ser separados por ambiente antes de executar operações de SAGA simultâneas em DEV e HOMOL. Não considerar o isolamento validado sem testar as configurações efetivas.

### Swagger

Em DEV, por exemplo:

- Auth: https://biblioteca-auth-dev.onrender.com/swagger-ui/index.html

- Documentação OpenAPI: `GET https://biblioteca-auth-dev.onrender.com/v3/api-docs`

Em HOMOL, os endpoints de documentação devem estar desabilitados (por exemplo, `/v3/api-docs` deve retornar `404`), enquanto os endpoints funcionais permanecem disponíveis.

## 6. API: teste rápido

Defina como base no Postman:
```text
{{baseUrl}} = https://biblioteca-gateway-dev.onrender.com
```

| Método | Rota | Finalidade |
| --- | --- | --- |
| POST | `/auth/register` | Cadastrar usuário |
| POST | `/auth/login` | Obter JWT |
| POST | `/auth/validate` | Validar JWT |
| GET | `/livros` | Consultar livros |
| POST | `/emprestimos` | Iniciar SAGA de empréstimo |
| GET | `/emprestimos/{sagaId}` | Consultar estado da SAGA |
| PATCH | `/emprestimos/{id}/devolucao` | Registrar devolução |
| GET | `/emprestimos/usuario/{usuarioId}` | Consultar empréstimos do usuário |
| GET | `/emprestimos/quantidade` | Consultar quantidade total |

Para rotas autenticadas, envie `Authorization: Bearer \<JWT>`. O JWT é obtido após `POST /auth/login`. O corpo da solicitação de empréstimo contém IDs válidos, por exemplo:
```json
{
  "livroId": 1,
  "usuarioId": 1
}
```

**Roteiro de demonstração:** cadastrar usuário, autenticar, cadastrar/consultar um livro disponível, iniciar empréstimo, registrar o `sagaId`, consultar seu status e conferir os efeitos esperados da SAGA. Os identificadores acima são ilustrativos.

## 7. Git Flow e CI/CD

A estratégia de branches é:
```text
feature/*  → Pull Request → develop (DEV)
                                  ↓
                              Pull Request
                                  ↓
                               main (HOMOL)
```

Os pipelines independentes ficam em `.github/workflows/` e acompanham os componentes (`ci-auth.yml`, `ci-usuarios.yml`, `ci-livros.yml`, `ci-emprestimos.yml`, `ci-gateway.yml`). O fluxo implementado inclui:

1. Execução mediante alteração nos caminhos do serviço ou do próprio workflow.

2. Checkout, configuração do JDK 21 (serviços Java), build e testes Maven.

3. Geração/verificação de relatório JaCoCo nos pipelines configurados.

4. Análise do SonarQube Cloud nas condições definidas pelo workflow (especialmente `main` e PR para `main`).

5. Construção e publicação de imagens no GHCR somente após o sucesso da validação.

6. Acionamento de **Deploy Hook** específico do Render, conforme a branch e o serviço.

**Regras de deploy:**

- `push` em `develop` → imagem `:develop` → serviço `biblioteca-<componente>-dev`.

- `push` em `main` → imagem `:main` → serviço `biblioteca-<componente>-homol`.

- O serviço correspondente é atualizado de forma independente; os demais não precisam ser reconstruídos pela mesma alteração.

As imagens seguem o padrão:
```text
ghcr.io/myllenam/devops-udesc-auth:develop
ghcr.io/myllenam/devops-udesc-usuarios:develop
ghcr.io/myllenam/devops-udesc-livros:develop
ghcr.io/myllenam/devops-udesc-emprestimos:develop
ghcr.io/myllenam/devops-udesc-api-gateway:develop
```

Para HOMOL, use `:main`. Também são publicadas tags relacionadas ao SHA do commit.

### Versionamento semântico e releases

O repositório utiliza **Semantic Versioning (SemVer)** no formato `MAJOR.MINOR.PATCH`. O projeto é um **monorepo com versionamento único**: a tag Git representa uma versão da Biblioteca completa, incluindo Auth, Usuários, Livros, Empréstimos e API Gateway.

- **MAJOR** (`2.0.0`): mudanças incompatíveis com versões anteriores.
- **MINOR** (`1.1.0`): novas funcionalidades compatíveis.
- **PATCH** (`1.0.1`): correções compatíveis.

**Release versionada:** [`v1.0.1`](https://github.com/Myllenam/devops-udesc/tags) (tag Git publicada; as imagens correspondentes estão no GHCR). Os cinco pipelines foram acionados por essa tag e as cinco imagens `:1.0.1` foram confirmadas no GHCR.

| Componente | Imagem da release `1.0.1` |
| --- | --- |
| Auth | `ghcr.io/myllenam/devops-udesc-auth:1.0.1` |
| Usuários | `ghcr.io/myllenam/devops-udesc-usuarios:1.0.1` |
| Livros | `ghcr.io/myllenam/devops-udesc-livros:1.0.1` |
| Empréstimos | `ghcr.io/myllenam/devops-udesc-emprestimos:1.0.1` |
| API Gateway | `ghcr.io/myllenam/devops-udesc-api-gateway:1.0.1` |

O `docker/metadata-action` produz tags de imagem conforme o evento: `develop` e `main` para branches, `1.0.1` para a tag Git `v1.0.1` e `sha-<commit>` para rastreabilidade.

**Criar uma nova release:** após aprovar os pipelines e integrar as mudanças em `main`, crie uma nova tag semântica apontando para o commit da `main`:
```bash
git checkout main
git pull origin main
git tag -a v1.0.2 -m "Release v1.0.2 - Biblioteca"
git push origin v1.0.2
```

> O comando acima é somente um **exemplo para uma futura versão**, não deve ser executado durante a demonstração da `v1.0.1`. A publicação de tags versionadas aciona build, testes e publicação no GHCR, **sem executar deploy automático no Render**. O Render continua acompanhando somente as tags `develop` e `main`. A existência de uma tag demonstra uma release identificável; a estabilidade deve ser atestada pelos testes e validações funcionais.

### Dependabot: atualizações de dependências

O arquivo [`.github/dependabot.yml`](.github/dependabot.yml) habilita verificações semanais de dependências dos quatro módulos Maven, das GitHub Actions e de arquivos Docker. O Dependabot cria **Pull Requests separados** com propostas de atualização, que passam pelo fluxo de revisão e testes do projeto.

**Evidência de funcionamento:** após a configuração, o bot abriu **31 Pull Requests** de atualização (quantidade observada na ocasião; pode mudar). Entre os exemplos estavam atualizações de Spring Boot, JaCoCo, GitHub Actions e imagens-base Docker. Consulte os [PRs do Dependabot](https://github.com/Myllenam/devops-udesc/pulls?q=is%3Apr+author%3Aapp%2Fdependabot).

As sugestões não são incorporadas automaticamente. Cada PR deve ser avaliado antes do merge, especialmente atualizações major de Java ou de versões de bibliotecas que possam quebrar compatibilidade. PRs com verificações vermelhas **não devem ser integrados sem investigação**.

**Segredos de CI/CD:** os Deploy Hooks e tokens de serviços externos ficam em **GitHub Actions Secrets**, nunca no repositório. Os hooks seguem a convenção `RENDER_DEPLOY_HOOK_<SERVICO>_DEV` e `RENDER_DEPLOY_HOOK_<SERVICO>_HOMOL`.

- [GitHub Actions](https://github.com/Myllenam/devops-udesc/actions)

- [Packages / GHCR](https://github.com/Myllenam?tab=packages)

- [SonarQube Cloud](https://sonarcloud.io/)

## 8. Monitoramento: Prometheus e Grafana

O **Prometheus** e o **Grafana** são iniciados no computador do avaliador, mas as fontes de métricas são os serviços publicados no Render. O Prometheus consulta os endpoints HTTPS `/actuator/prometheus` de DEV e HOMOL e o Grafana apresenta dashboards com dados coletados.

### Inicialização

Crie o arquivo `monitoring/.env` (não versionado):
```dotenv
GRAFANA_ADMIN_PASSWORD=defina_uma_senha_local
```

Se os endpoints de métricas estiverem protegidos por token, crie `monitoring/prometheus/secrets/metrics_token` com **somente o token**, sem prefixo `Bearer`, e mantenha esse diretório no `.gitignore`. O token deve corresponder ao configurado nos serviços Render. A configuração de coleta encontra-se em `monitoring/prometheus/prometheus.yml`.
```bash
docker compose -f monitoring/docker-compose.yml up -d
```

| Ferramenta | URL local | Uso |
| --- | --- | --- |
| Prometheus | http://localhost:9090 | Consultas PromQL |
| Targets | http://localhost:9090/targets | Verificar serviços `UP` / `DOWN` |
| Grafana | http://localhost:3000 | Dashboards (usuário local padrão: `admin`) |

No Grafana, configure a fonte de dados **Prometheus** com a URL **`http://prometheus:9090`** (endereço entre os containers, não `localhost:9090`).

### Consultas PromQL para demonstração

**Disponibilidade por ambiente:**
```promql
up{job=~"biblioteca-dev|biblioteca-homol"}
```

**Memória heap por serviço:**
```promql
sum by (ambiente, instance) (jvm_memory_used_bytes{area="heap"})
```

**Uso de CPU do processo Java (percentual):**
```promql
process_cpu_usage{job=~"biblioteca-dev|biblioteca-homol"} * 100
```

**Threads JVM:**
```promql
jvm_threads_live_threads{job=~"biblioteca-dev|biblioteca-homol"}
```

Os gráficos podem ser construídos no Grafana ou adaptados a partir de dashboards JVM/Micrometer. Os filtros `job`, `instance` e `ambiente` refletem as labels configuradas no Prometheus.

### Observações sobre o monitoramento

- O status `UP` do Prometheus confirma o sucesso da coleta, **não** a saúde completa das operações de negócio.

- Alguns serviços gratuitos do Render podem suspender por inatividade e demorar a iniciar; durante esse período podem surgir timeouts, falhas `502` ou targets `DOWN`.

- Consultas frequentes do Prometheus podem manter serviços ativos e consumir a franquia gratuita do Render. Execute a coleta somente durante testes/demonstrações quando apropriado.

- O acesso a `/actuator/prometheus` deve ser protegido em sistemas reais. A implementação acadêmica pode ter proteção desigual entre os microsserviços; não considerar todos os endpoints seguros sem testar `401` sem token e `200` com token.

Para encerrar a infraestrutura local de monitoramento:
```bash
docker compose -f monitoring/docker-compose.yml stop
```

## 9. Verificações e evidências de entrega

Checklist recomendado para a demonstração:

- [x] Pipeline de CI e publicação no GHCR executado para a release `v1.0.1` em todos os cinco componentes.

- [x] Deploy automático DEV após alteração em `develop` demonstrado.

- [x] Deploy automático HOMOL após alteração em `main` demonstrado.

- [x] Gateway DEV e HOMOL encaminhando chamadas aos microsserviços.

- [x] PostgreSQL com schemas distintos por ambiente/serviço.

- [x] Swagger disponível em DEV e indisponível em HOMOL.

- [x] Fluxo da SAGA até um estado final demonstrado, incluindo mensagens do RabbitMQ.

- [x] Isolamento das filas de DEV e HOMOL verificado antes de testes concorrentes.

- [x] Prometheus mostrando os targets dos dois ambientes (DEV confirmado; HOMOL requer conferência final).

- [x] Grafana exibindo métricas reais de JVM e HTTP de serviços DEV.
- [x] Grafana e Prometheus com as métricas dos quatro serviços HOMOL confirmadas.
- [x] Tag Git `v1.0.1` criada e imagens `:1.0.1` dos cinco componentes publicadas no GHCR.
- [x] Dependabot configurado e abrindo PRs de atualização de dependências (31 observados).

### Comandos úteis
```bash
# Gateway DEV
curl -i https://biblioteca-gateway-dev.onrender.com/livros
# Swagger DEV (exemplo Auth)
curl -i https://biblioteca-auth-dev.onrender.com/v3/api-docs
# Swagger HOMOL — resultado esperado: 404
curl -i https://biblioteca-auth-homol.onrender.com/v3/api-docs
# Listar tabelas de DEV e HOMOL via psql, após conectar ao PostgreSQL
# SELECT table_schema, table_name FROM information_schema.tables
# WHERE table_schema LIKE 'dev_%' OR table_schema LIKE 'homol_%'
# ORDER BY table_schema, table_name;
```

## 10. Limitações conhecidas

- **Render Free:** serviços podem suspender após inatividade, causando inicialização demorada; um `502` isolado não prova erro de aplicação.

- **PostgreSQL gratuito:** uso de um banco compartilhado e schemas, em vez de instâncias de banco independentes na nuvem.

- **Mensageria compartilhada:** DEV e HOMOL exigem isolamento efetivo de filas/exchanges para evitar interferência.

- **Monitoramento local:** Prometheus e Grafana não ficam permanentemente disponíveis quando o computador está desligado.

- **Credenciais e métricas:** valores de tokens e senhas não são versionados; endpoints Actuator públicos são inadequados para produção.

## 11. Repositório

Código-fonte e workflows: https://github.com/Myllenam/devops-udesc

Projeto desenvolvido para a disciplina de DevOps da UDESC.

</details>

---

<details id="t3">
<summary><strong>☸️ T3 — Kubernetes, Minikube e observabilidade</strong> · clique para expandir</summary>

O T3 mantém os mesmos quatro microsserviços e o padrão SAGA, mas executa a aplicação em um cluster Kubernetes local, usando **Minikube com driver Docker**. Cada microsserviço Java possui **duas réplicas**. A infraestrutura inclui quatro PostgreSQL independentes, RabbitMQ, Gateway Nginx, Ingress Nginx, Prometheus e Grafana **dentro do cluster**.

> **Distinção importante:** as seções anteriores documentam o T2 (Docker Compose e Render). Os comandos a seguir documentam o T3 (Minikube). Não é necessário iniciar os dois ambientes ao mesmo tempo; isso evita conflitos de portas e excesso de consumo de memória.

## 1. Arquitetura do T3

```mermaid
flowchart TD
    Cliente[Postman / Navegador] --> Ingress[Ingress Nginx]
    Ingress --> Gateway[Gateway Nginx - 2 réplicas]
    Gateway --> A[Auth - 2 réplicas]
    Gateway --> U[Usuários - 2 réplicas]
    Gateway --> L[Livros - 2 réplicas]
    Gateway --> E[Empréstimos - 2 réplicas]
    A --> DBA[(PostgreSQL Auth)]
    U --> DBU[(PostgreSQL Usuários)]
    L --> DBL[(PostgreSQL Livros)]
    E --> DBE[(PostgreSQL Empréstimos)]
    E <-->|Eventos SAGA| MQ[(RabbitMQ)]
    L <-->|Eventos| MQ
    U <-->|Validação / respostas| MQ
    P[Prometheus no cluster] -->|/actuator/prometheus| A
    P -->|/actuator/prometheus| U
    P -->|/actuator/prometheus| L
    P -->|/actuator/prometheus| E
    G[Grafana no cluster] --> P
```

Os recursos Kubernetes ficam em `k8s/`, separados por componente. São utilizados **Deployments**, **Services**, **ConfigMaps**, **Secrets**, **PersistentVolumeClaims (PVCs)** e **Ingress**. O serviço de métricas usa descoberta de pods, permitindo acompanhar individualmente as duas réplicas Java por microsserviço.

| Componente | Réplicas desejadas no T3 | Imagem |
| --- | ---: | --- |
| Auth | 2 | `myllenamiranda/biblioteca-auth:k8s` |
| Usuários | 2 | `myllenamiranda/biblioteca-usuarios:k8s` |
| Livros | 2 | `myllenamiranda/biblioteca-livros:k8s` |
| Empréstimos | 2 | `myllenamiranda/biblioteca-emprestimos:k8s` |
| Gateway | 2 | `nginx:stable-alpine` |
| PostgreSQL (um por serviço) | 1 por banco | `postgres:16-alpine` |
| RabbitMQ | 1 | `rabbitmq:3-management-alpine` |
| Prometheus / Grafana | 1 cada | imagens oficiais |

## 2. Pré-requisitos e primeira instalação

- Docker Desktop iniciado e funcional (`docker info`).
- Minikube, kubectl e Git instalados.
- Imagens Docker Hub acessíveis pelo cluster.
- Para reproduzir a configuração utilizada no Mac ARM64: cluster com **4 CPUs e 6144 MiB de memória** (ajustar de acordo com a capacidade do computador).
- Secrets locais preenchidos com credenciais de desenvolvimento próprias. **Não utilizar credenciais demonstrativas em ambientes expostos.**

```bash
# Na pasta do repositório
docker info
minikube start --driver=docker --cpus=4 --memory=6144
minikube addons enable ingress
kubectl get nodes
kubectl get pods -n ingress-nginx
```

Antes de implantar, **prepare os arquivos `secret.yaml` locais** de cada componente, seguindo os respectivos exemplos versionados no repositório. Confira os nomes, as chaves de cada Secret, as URLs dos Services e o valor do `METRICS_TOKEN` compartilhado entre serviços e o coletor Prometheus. Mantenha os Secrets reais fora do Git e **não execute os arquivos de exemplo como se fossem as credenciais finais**.

Para uma instalação nova, aplique os manifests **por dependência**, a partir das pastas de `k8s/`:

1. ConfigMaps, Secrets, PVCs e Services de **PostgreSQL e RabbitMQ**; depois seus Deployments.
2. ConfigMaps, Secrets e Services de **Auth, Usuários, Livros e Empréstimos**; depois seus Deployments.
3. ConfigMap, Service e Deployment do **Gateway** e o `k8s/ingress.yaml`.
4. ServiceAccount/RBAC, ConfigMap, Secret, PVC, Service e Deployment do **Prometheus**; então ConfigMap, Secret, PVC, Service e Deployment do **Grafana**.

As pastas contêm manifests por serviço; use `kubectl apply -f <caminho-do-manifest.yaml>` para aplicar cada recurso. A ordem acima evita inicializar aplicações antes das dependências. **Não aplicar indiscriminadamente arquivos `*example*` ou Secrets reais no controle de versão.** Para checar os nomes disponíveis antes da instalação:

```bash
find k8s -type f \( -name '*.yaml' -o -name '*.yml' \) | sort
```

Após aplicar os manifests:

```bash
kubectl rollout status deployment/auth --timeout=180s
kubectl rollout status deployment/usuarios --timeout=180s
kubectl rollout status deployment/livros --timeout=180s
kubectl rollout status deployment/emprestimos --timeout=180s
kubectl rollout status deployment/gateway --timeout=180s
kubectl get deployments
kubectl get pods
kubectl get pvc
kubectl get ingress
```

> **Retomada:** se o cluster já foi configurado, não precisa reaplicar todos os arquivos. Basta iniciar o Docker Desktop e executar `minikube start`. Os Deployments recriam ou reiniciam os pods conforme necessário.

## 3. Comandos de retomada e interfaces (T3)

```bash
# Iniciar o ambiente já instalado
minikube start
minikube status
kubectl get nodes
kubectl get deployments
kubectl get pods
kubectl get pvc

# Opcional: abrir interface de administração Kubernetes
minikube dashboard
```

Para acessar as interfaces, execute **cada port-forward em um terminal separado** e mantenha o processo aberto:

| Ferramenta | Comando | Endereço local |
| --- | --- | --- |
| Ingress / Gateway | `kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8088:80` | `http://localhost:8088` |
| RabbitMQ Management | `kubectl port-forward svc/rabbitmq 15672:15672` | `http://localhost:15672` |
| Prometheus | `kubectl port-forward svc/prometheus 9090:9090` | `http://localhost:9090/targets` |
| Grafana | `kubectl port-forward svc/grafana 3001:3000` | `http://localhost:3001` |

As credenciais de administração são configuradas nos **Secrets locais** correspondentes. Não devem ser publicadas no README ou no repositório.

Teste do Ingress e do roteamento de Livros:

```bash
curl -i http://localhost:8088/gateway-health
curl -i http://localhost:8088/livros
```

No teste realizado em **2 de dezembro de 2026**, o endpoint `/gateway-health` retornou `HTTP 200` com corpo `OK`, e `/livros` retornou `HTTP 200`. Outros endpoints podem exigir JWT (código `401`/`403` sem autenticação). Para testes no Postman, defina `baseUrl` como `http://localhost:8088` e utilize as rotas e credenciais descritas na seção **API: teste rápido**.

## 4. SAGA e RabbitMQ no Kubernetes

O Empréstimos coordena o processo assíncrono. A operação de teste é iniciada por `POST /emprestimos`, com IDs válidos de usuário/livro; a confirmação depende do acompanhamento de `GET /emprestimos/{sagaId}` até o estado final. Um retorno `202 Accepted` isolado não prova conclusão da SAGA.

Durante os testes do T3, a interface do RabbitMQ apresentou as seguintes filas:

- `livros.reservar.queue`
- `livros.devolver.queue`
- `livros.compensar.queue`
- `usuarios.validar.queue`
- `saga.emprestimo.reply.queue`

Foram observadas **cinco filas**, conexões e consumidores ativos, sem mensagens acumuladas no momento da captura. Isso comprova a disponibilidade da infraestrutura de mensageria, mas não substitui a verificação do **resultado final da SAGA** ou de um cenário de compensação.

```bash
# Estado das filas
kubectl exec deployment/rabbitmq -- rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers

# Logs dos microsserviços durante os testes
kubectl logs deployment/emprestimos --since=5m
kubectl logs deployment/livros --since=5m
kubectl logs deployment/usuarios --since=5m
```

## 5. Observabilidade no Kubernetes

O Prometheus e o Grafana são executados como Deployments Kubernetes, com armazenamento persistente. O job de coleta **`biblioteca-k8s`** descobre pods das aplicações, acessa `/actuator/prometheus` e fornece os labels `app` e `pod` para identificar microsserviços e réplicas.

Na validação do T3, o Prometheus mostrou **8/8 targets das aplicações em estado `UP`** (duas réplicas de cada microsserviço). No Grafana, o dashboard foi ajustado para usar variáveis:

| Variável | Consulta / origem |
| --- | --- |
| `application` | Valores do label `app` da métrica `up` |
| `instance` | Valores do label `pod`, filtrados por `app = $application` |

Exemplos de PromQL para os painéis:

```promql
sum(up{job="biblioteca-k8s"})
```

```promql
sum by (app) (up{job="biblioteca-k8s"})
```

```promql
process_uptime_seconds{job="biblioteca-k8s",app="$application",pod="$instance"}
```

```promql
sum(jvm_memory_used_bytes{job="biblioteca-k8s",app="$application",pod="$instance",area="heap"})
```

```promql
process_cpu_usage{job="biblioteca-k8s",app="$application",pod="$instance"} * 100
```

Para o datasource **Prometheus no Grafana dentro do cluster**, utilize `http://prometheus:9090` (nome do Service, e não `localhost`).

## 6. Resiliência: teste de autorrecuperação

O Deployment `livros` mantém `replicas: 2`. Em teste no T3, um pod foi excluído e o Kubernetes criou uma nova instância automaticamente; a nova instância apareceu como `Running` no Dashboard.

Para reproduzir durante a apresentação:

```bash
kubectl get pods -l app=livros
# Substituir pelo nome exato de UM pod listado
kubectl delete pod NOME_DO_POD
kubectl rollout status deployment/livros --timeout=180s
kubectl get pods -l app=livros
kubectl get deployment livros
```

O resultado esperado ao final é `READY 2/2` para o Deployment de Livros. Não exclua deliberadamente pods de banco de dados ou RabbitMQ para esta demonstração.

## 7. CI/CD para o T3

Os cinco workflows existentes em `.github/workflows/` executam validações por componente e publicam imagens no **GHCR**, com hooks de deploy para o **Render** em `develop`/`main` (fluxo do T2).

Para o T3, as imagens Java em uso no cluster são publicadas no Docker Hub com tag `:k8s` e precisam ser compatíveis com `linux/arm64` (Mac) e `linux/amd64` (ambientes x86). A ampliação proposta dos workflows consiste em:

1. Configurar QEMU e Docker Buildx.
2. Fazer login no Docker Hub com `DOCKERHUB_USERNAME` e `DOCKERHUB_TOKEN`, armazenados em **GitHub Actions Secrets**.
3. Publicar imagens multiarch para Auth, Usuários, Livros e Empréstimos, preservando GHCR/Render.
4. Restringir a publicação da tag `:k8s` à branch designada para o T3 (por exemplo, `develop`).
5. Atualizar as imagens no **Minikube local** manualmente, após a execução bem-sucedida dos workflows.

**Situação da automação:** a publicação no GHCR e os hooks Render estão configurados nos workflows existentes. A publicação multiarch no Docker Hub **deve ser considerada pendente até a alteração ser aplicada aos quatro workflows e confirmada por execução bem-sucedida no GitHub Actions**. O cluster funcional foi validado com imagens `:k8s` previamente publicadas no Docker Hub.

Para uma atualização controlada, prefira publicar **tags imutáveis/versionadas** e atualizar o Deployment para a nova versão. Como alternativa, se o projeto permanecer usando `:k8s`, confira a política de pull e force a recriação dos pods para que a nova imagem seja obtida; `rollout restart` sozinho não garante baixar novamente uma tag reutilizada quando a política é `IfNotPresent`.

## 8. Evidências e roteiro de avaliação do T3

| Demonstração | Evidência sugerida |
| --- | --- |
| Cluster íntegro | `kubectl get nodes`, `kubectl get deployments` |
| Duas réplicas por microsserviço | `kubectl get pods` ou Kubernetes Dashboard |
| Persistência | `kubectl get pvc` com volumes `Bound` |
| Ingress e Gateway | `curl -i http://localhost:8088/gateway-health` |
| APIs funcionando | Postman, incluindo autenticação e Livros |
| Mensageria | RabbitMQ Management: filas, conexões, consumidores, taxas |
| SAGA completa | Postman: status final de empréstimo e efeitos associados |
| Métricas | Prometheus Targets com 8/8 pods `UP` |
| Gráficos | Dashboard do Grafana com filtros por serviço e pod |
| Autorrecuperação | Exclusão de um pod `livros` e retorno a `2/2` |
| CI/CD | GitHub Actions: execução bem-sucedida e tags publicadas |

Antes da avaliação, execute `kubectl get deployments` e confirme que Auth, Usuários, Livros e Empréstimos estão com `READY 2/2`. Abra as quatro interfaces via `port-forward` e utilize dados de teste preparados no Postman. Salve as capturas em uma pasta de evidências **sem credenciais nem tokens**.

## 9. Encerramento do ambiente T3

Interrompa os `port-forward` com `Ctrl+C` em cada terminal e desligue o cluster sem apagar recursos:

```bash
minikube stop
```

Para retomar, inicie o Docker Desktop e execute `minikube start`. **Não use `minikube delete`**, a menos que queira remover o cluster e recriar a instalação.

</details>
