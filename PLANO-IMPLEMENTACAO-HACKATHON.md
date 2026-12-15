# Plano de Implementação — Hackathon FIAP X (Sistema de Processamento de Vídeos)

> **Pós-Tech FIAP — 15SOAT — Fase 5 (Hackathon)**
> Duração: **10 dias** · 10 etapas (≈ 1 por dia) · Projeto do zero reunindo as 5 fases do curso.

---

## Andamento (atualizado em 15/12/2026)

**Situação:** Etapa 1 concluída, com os ADRs aguardando a confirmação do grupo. A Etapa 2 é a próxima e ainda não começou.

**Feito**
- Projeto base analisado e rodando no Docker.
- Requisitos, ADRs, DDD, C4 e Event Storming (3 versões; a vigente é a `docs/arquitetura-v3.md`).
- Desenhos no board do Miro.
- Documentação copiada para o repositório oficial `hackathon-fiapx`, com índice em `docs/README.md`.

**Próximo (Etapa 2)**
- Estratégia de branches e proteção da `main` no repositório oficial.
- Esqueleto em Clean Architecture dos três serviços.
- Docker Compose com Postgres, Redis, RabbitMQ e MinIO, `.env` e README.

**Depende do grupo**
- Confirmar os ADRs, principalmente a linguagem (Go ou Java) antes de criar o esqueleto.

---

## 1. O que o hackathon pede (resumo do PDF)

A empresa fictícia **FIAP X** tem um projeto simples que recebe um vídeo e devolve os **frames (imagens) em um arquivo `.zip`**. Os investidores querem uma **versão robusta** onde o usuário **envia um vídeo e baixa o zip**, mas agora com **boas práticas de arquitetura de software** (o projeto base não tem nenhuma).

Nosso desafio é **reconstruir essa aplicação do zero**, aplicando: desenho de arquitetura, microsserviços, qualidade de software, mensageria e os demais conceitos do curso.

### Requisitos Funcionais (obrigatórios)
- [ ] Processar **mais de um vídeo ao mesmo tempo**.
- [ ] Em caso de **picos, não perder nenhuma requisição**.
- [ ] Sistema **protegido por usuário e senha**.
- [ ] **Listagem de status** dos vídeos de um usuário.
- [ ] Em caso de erro, **notificar o usuário** (e-mail ou outro meio).

### Requisitos Técnicos (obrigatórios)
- [ ] **Persistir** os dados.
- [ ] Arquitetura que permita **ser escalada**.
- [ ] Projeto **versionado no GitHub**.
- [ ] **Testes** que garantam a qualidade.
- [ ] **CI/CD** da aplicação.

### Entregáveis (o que vale nota)
- [ ] **Documentação da arquitetura** proposta.
- [ ] **Script de criação do banco** (ou dos recursos usados).
- [ ] **Link(s) do GitHub** do(s) projeto(s).
- [ ] **Vídeo de até 10 min** mostrando: documentação, arquitetura escolhida e o **projeto funcionando**.

### Stack recomendada pelo PDF
- **Containers:** Docker + Kubernetes **ou** Docker Compose.
- **Mensageria:** RabbitMQ, Kafka ou similar.
- **Banco:** PostgreSQL + Redis (cache) — ou outro à escolha do grupo.
- **Monitoramento:** Prometheus + Grafana, ELK ou similar.
- **CI/CD:** GitHub Actions.

---

## Projeto base (analisado em 15/12/2026)

Aplicação em **Go 1.21 + Gin**, em um único `main.go`, com ffmpeg extraindo 1 frame por segundo. Roda via Docker:

```powershell
docker compose -f projeto-fiapx_projeto_base/docker-compose.yml up -d --build
```

Acesso em http://localhost:8090 (a porta 8080 estava ocupada). O `Dockerfile` original não foi alterado.

**Testado:** um upload gera o ZIP e o download funciona.

**Problemas encontrados (servem de "antes x depois" no vídeo):**
- Uploads no mesmo segundo colidem: em 5 de 6 rodadas simultâneas, um dos dois vídeos falhou no ffmpeg. A causa provável é o nome da pasta temporária e do ZIP, que usa só o horário em segundos.
- O vídeo que falha fica esquecido em `uploads/`.
- Não há login: os ZIPs em `/outputs` abrem para qualquer pessoa.
- A listagem mostra os arquivos de todos (não há usuários) e não há banco.
- O processamento é feito dentro da própria requisição, sem fila.

---

## 2. Arquitetura proposta (visão geral)

Arquitetura de **microsserviços orientada a eventos (mensageria)**, com cada serviço em **Clean Architecture**. A fila é o coração do "não perder requisição" e do "processar vários ao mesmo tempo".

```
                      ┌────────────┐
   (login/upload)     │  Usuário   │   (listar status / baixar zip)
        │             └─────┬──────┘
        ▼                   │
 ┌──────────────────────────────────────┐
 │           api-service (BFF)           │  Auth (JWT) · Upload · Status · Download
 │        [Clean Architecture]           │
 └───┬───────────┬───────────────┬───────┘
     │ grava job  │ publica msg    │ lê status (cache)
     ▼            ▼                ▼
 ┌────────┐  ┌──────────┐     ┌────────┐
 │Postgres│  │ RabbitMQ │     │ Redis  │
 └────────┘  └────┬─────┘     └────────┘
   (jobs/users)   │ video.uploaded
                  ▼
         ┌──────────────────┐   extrai frames (ffmpeg) → zip
         │ processing-worker│   (N réplicas = paralelismo)
         │ [escalável/HPA]  │
         └───┬─────────┬────┘
   atualiza  │         │ publica video.failed / video.processed
   status    ▼         ▼
      ┌────────┐  ┌───────────────────────┐
      │ Storage│  │ notification-service  │ → e-mail ao usuário
      │(MinIO/ │  └───────────────────────┘
      │  S3)   │  (vídeos de entrada + zips de saída)
      └────────┘

 Observabilidade: Prometheus + Grafana + OpenTelemetry (traces/logs/métricas)
 Infra: Docker → Kubernetes (deployments, probes, HPA) · CI/CD: GitHub Actions
```

### Serviços
1. **api-service (BFF/entrada)** — REST. Endpoints: `register`, `login`, `POST /videos` (upload), `GET /videos` (status), `GET /videos/{id}/download`. Autentica (JWT), grava o job no Postgres, sobe o vídeo pro storage e **publica** o evento na fila. Usa Redis para cache de status/sessão.
2. **processing-worker** — **consome** a fila, baixa o vídeo, extrai os frames com **ffmpeg**, gera o `.zip`, salva no storage, **atualiza o status** e publica `video.processed` / `video.failed`. Escala por réplicas (= processa vários vídeos ao mesmo tempo).
3. **notification-service** — consome `video.failed` (e opcionalmente `video.processed`) e envia **e-mail** ao usuário.

### Como cada requisito é atendido
| Requisito | Como |
|---|---|
| Processar vários vídeos juntos | Múltiplas réplicas do worker + consumo concorrente da fila |
| Não perder requisição em picos | Fila **durável** + mensagens persistentes + `ack` manual + **DLQ/retry** |
| Usuário e senha | Auth com JWT + hash de senha (bcrypt/argon2) |
| Listagem de status | `GET /videos` por usuário + cache no Redis |
| Notificar em erro | `notification-service` consumindo evento de falha |
| Persistir dados | PostgreSQL (users/jobs) + object storage (vídeos/zips) |
| Escalável | Desacoplamento por fila + Kubernetes (HPA/probes) |
| GitHub / Testes / CI-CD | Repo + testes (unit/integração/E2E) + GitHub Actions |

> **Linguagem:** o projeto base é em **Go**. Manter Go permite reaproveitar a lógica de ffmpeg + ZIP; se o grupo domina mais **Java + Spring Boot**, o trecho a reescrever é pequeno. **Decidir na Etapa 1** e registrar em um ADR.

---

## 3. Mapa: etapas × conceitos estudados nas fases

| Fase do curso | Conceitos aplicados no hackathon |
|---|---|
| **Fase 1 — Arquitetura de Software** | DDD, Event Storming, requisitos funcionais/não funcionais, **Clean Architecture**, C4 Model, ADR/RFC, Qualidade (TDD, testes unit/integração/E2E, JUnit), Desenvolvimento Seguro (OWASP Top 10, SQLi/XSS, análise estática) |
| **Fase 2 — Kubernetes** | Docker, Docker Compose, Kubernetes (pods, services, configmap/secret, probes, **HPA**), Terraform (IaC), DevOps/CI-CD, **GitHub Actions**, OpenTelemetry |
| **Fase 3 — Monitoramento** | Prometheus + Grafana, API Gateway, Serverless, alertas e dashboards |
| **Fase 4 — Microsserviços** | Padrões de microsserviços, comunicação entre processos, **mensageria**, SAGA Pattern, Data Engineering (Postgres/Redis/Mongo) |
| **Fase 5 — LGPD e Gestão** | **LGPD** (dados pessoais do usuário, segurança dos dados, privacy by design), comunicação/apresentação do vídeo final |

---

## 4. As 10 etapas (uma por dia)

> Cada etapa traz: **objetivo**, **tarefas**, **conceitos/aulas** e **entregável do dia**.
> Por ser trabalho em **grupo**, há *trilhas paralelas* sugeridas (ver seção 5).

### Etapa 1 — Dia 1 · Descoberta, requisitos e desenho de arquitetura ✅ concluída
- **Objetivo:** entender o projeto base e desenhar a arquitetura antes de codar.
- **Tarefas:**
  - [x] Baixar e analisar o **projeto base** e rodar no Docker.
  - [x] **Event Storming / Domain Storytelling**; definir domínio e **bounded contexts**.
  - [x] Levantar **requisitos funcionais e não funcionais**.
  - [x] Diagramas **C4** (Contexto → Contêiner → Componente).
  - [x] Escrever **ADRs** das decisões-chave: linguagem, broker (RabbitMQ), banco, storage, Docker Compose vs K8s, mono vs multi-repo (status "proposto").
- **Conceitos:** Fase 1 (DDD, C4, Requisitos, ADR/RFC).
- **Entregável:** pasta `docs/` com diagramas C4 + ADRs + requisitos.

### Etapa 2 — Dia 2 · Setup do repositório, esqueleto e ambiente local
- **Objetivo:** base de código e infra local rodando.
- **Tarefas:**
  - Criar **repositório(s) no GitHub**, definir branch strategy (ex.: GitFlow/trunk) e proteção de branch.
  - Esqueleto em **Clean Architecture** (entities → use cases → adapters → infra) para cada serviço.
  - **Docker Compose** subindo Postgres, Redis, RabbitMQ e MinIO (storage).
  - `.env`, Makefile/scripts, README inicial.
- **Conceitos:** Fase 1 (Clean Arch), Fase 2 (Docker/Compose), Fase 4 (estrutura de microsserviço).
- **Entregável:** `docker compose up` sobe toda a infra local; esqueletos commitados.

### Etapa 3 — Dia 3 · Autenticação, usuários e segurança
- **Objetivo:** proteger o sistema por usuário e senha.
- **Tarefas:**
  - Cadastro/login com **JWT**; **hash de senha** (bcrypt/argon2).
  - Middleware/guard protegendo as rotas.
  - Boas práticas: validação de input, proteção contra **SQLi/XSS**, OWASP Top 10.
  - **LGPD:** tratar dados pessoais (e-mail/senha) com mínimo necessário, criptografia e consentimento.
- **Conceitos:** Fase 1 (Desenvolvimento Seguro, OWASP), Fase 5 (LGPD).
- **Entregável:** fluxo de login funcionando e rotas protegidas.

### Etapa 4 — Dia 4 · Upload de vídeo e persistência
- **Objetivo:** receber o vídeo e registrar o job.
- **Tarefas:**
  - Endpoint `POST /videos` (upload), salvar arquivo no **object storage** (MinIO/S3).
  - Modelar entidade **VideoJob** (id, userId, status, caminhos, timestamps) e migrations.
  - Persistir job com status inicial `RECEBIDO`.
  - **Script de criação do banco** (entregável oficial!).
- **Conceitos:** Fase 4 (Data Engineering/Postgres), Fase 1 (modelagem de domínio).
- **Entregável:** upload persistindo job + script SQL versionado.

### Etapa 5 — Dia 5 · Mensageria (desacoplamento e resiliência)
- **Objetivo:** garantir que nenhuma requisição se perca em picos.
- **Tarefas:**
  - Integrar **RabbitMQ**; publicar `video.uploaded` ao receber o upload.
  - Filas **duráveis** + mensagens persistentes + **ack manual**.
  - **Dead Letter Queue (DLQ)** + política de retry (resiliência).
  - Avaliar conceitos de **SAGA** (coreografia) para o fluxo de estados.
- **Conceitos:** Fase 4 (Mensageria, comunicação entre processos, SAGA).
- **Entregável:** upload publica evento na fila de forma confiável.

### Etapa 6 — Dia 6 · Worker de processamento (ffmpeg → frames → zip)
- **Objetivo:** o coração do sistema.
- **Tarefas:**
  - **processing-worker** consumindo `video.uploaded`.
  - Extrair frames com **ffmpeg**, gerar `.zip`, subir pro storage.
  - Atualizar status (`PROCESSANDO` → `CONCLUIDO`/`ERRO`) e publicar `video.processed`/`video.failed`.
  - Garantir **concorrência** (processar vários vídeos simultaneamente).
  - Usar **ID único por job** em pastas e arquivos (corrige a colisão do projeto base) e limpar temporários em caso de falha.
- **Conceitos:** Fase 4 (microsserviços), Fase 2 (containers).
- **Entregável:** vídeo enviado vira zip de frames automaticamente.

### Etapa 7 — Dia 7 · Status, download e notificações
- **Objetivo:** fechar a jornada do usuário. Também: avisar o usuário em caso de erro.
- **Tarefas:**
  - `GET /videos` — **listagem de status** por usuário.
  - `GET /videos/{id}/download` — baixar o zip.
  - **Redis** como cache de status; máquina de estados do job bem definida.
  - **notification-service** consumindo `video.failed` (e opcional `video.processed`).
  - Envio de **e-mail** (SMTP/SendGrid/SES); template simples.
  - Tratar reprocessamento e idempotência.
- **Conceitos:** Fase 4 (Redis/cache), Fase 3 (API Gateway/BFF). Fase 4 (eventos), Fase 5 (comunicação).
- **Entregável:** usuário lista seus vídeos e baixa o zip. Além disso: e-mail disparado quando um processamento falha.

### Etapa 8 — Dia 8 · Testes, qualidade e CI/CD
- **Objetivo:** garantir a qualidade e automatizar o pipeline (requisitos obrigatórios).
- **Tarefas:**
  - **Testes unitários** (domínio/use cases), **integração** e **E2E**.
  - Buscar boa **cobertura**; aplicar **TDD** onde fizer sentido.
  - **Análise estática** / lint / SonarQube; quality gate.
  - **GitHub Actions:** pipeline build → testes → lint → build de imagem → push → deploy.
- **Conceitos:** Fase 1 (Qualidade de Software: TDD, JUnit, integração, E2E; análise estática). Fase 2 (CI/CD, GitHub Actions).
- **Entregável:** suíte de testes passando e pipeline verde no GitHub.

### Etapa 9 — Dia 9 · Kubernetes e observabilidade
- **Objetivo:** escalar e monitorar a aplicação.
- **Tarefas:**
  - **Dockerfiles** multi-stage otimizados para cada serviço.
  - Manifests K8s: deployments, services, **configmap/secret**, **probes** (liveness/readiness).
  - **HPA** (autoescala do worker por CPU/profundidade da fila).
  - (Opcional) **Terraform** para provisionar infra na cloud.
  - **Prometheus + Grafana:** métricas e **dashboards**; **alertas**.
  - **OpenTelemetry:** traces/logs/métricas distribuídos.
- **Conceitos:** Fase 2 (Kubernetes, HPA, probes, Terraform, Docker). Fases 2 e 3 (OpenTelemetry, Prometheus, Grafana).
- **Entregável:** aplicação escalando em K8s com dashboards.

### Etapa 10 — Dia 10 · Documentação final, vídeo e entrega
- **Objetivo:** empacotar e entregar.
- **Tarefas:**
  - Finalizar **documentação da arquitetura** (C4, ADRs, README, diagrama de fluxo).
  - Conferir **script de criação do banco** entregável.
  - Checklist final contra **todos os requisitos** (seção 1).
  - **Gravar o vídeo de até 10 min:** documentação → arquitetura escolhida → **projeto funcionando** (demo end-to-end: login → upload → processamento → notificação → download).
  - Submeter **link(s) do GitHub**.
- **Conceitos:** Fase 1 (documentação/C4/ADR), Fase 5 (técnicas de apresentação).
- **Entregável:** **entrega completa** (docs + script + GitHub + vídeo).

---

## 5. Trilhas paralelas (para o grupo)

Como é em equipe, dá para paralelizar a partir da Etapa 2:
- **Trilha Backend/Domínio:** Etapas 3, 4, 6 e 7.
- **Trilha Infra/DevOps:** Etapas 2 (infra), 5 (mensageria), 8 (CI/CD) e 9 (K8s + observabilidade).
- **Trilha Qualidade/Docs:** Etapa 8 (testes desde a 3) + documentação acumulada para a 10.

> Dica: escrever testes **junto** com cada feature (não deixar tudo para a Etapa 8) e ir alimentando a documentação desde o Dia 1.

---

## 6. Checklist final de entrega

- [ ] Documentação da arquitetura (C4 + ADRs + README)
- [ ] Script de criação do banco/recursos
- [ ] Repositório(s) no GitHub (público/organizado)
- [ ] Testes (unit + integração + E2E) e CI/CD verdes
- [ ] Requisitos funcionais 1–5 demonstráveis
- [ ] Requisitos técnicos 1–5 atendidos
- [ ] Vídeo de até 10 min (docs + arquitetura + demo funcionando)

---

## 7. Decisões a confirmar no início (Etapa 1)

> Propostas registradas em `docs/adr/`: Go, mono-repo, Compose no desenvolvimento e Kubernetes local na entrega, MinIO. O provedor de e-mail segue em aberto.

1. **Linguagem/framework:** Go (como o projeto base) ou Java+Spring? Depende do que o grupo domina.
2. **Mono-repo** (mais simples p/ 10 dias) ou **multi-repo** (um por serviço)?
3. **Deploy:** Docker Compose (mais rápido) ou **Kubernetes** (nota maior em escalabilidade)?
4. **Cloud** (AWS/EKS com Terraform) ou **local** (kind/minikube)?
5. **Notificação:** provedor de e-mail (SES/SendGrid/SMTP)?
6. **Storage:** MinIO local ou S3 na cloud?
```