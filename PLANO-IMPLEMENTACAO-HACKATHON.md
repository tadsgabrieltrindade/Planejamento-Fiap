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

## O que as fases anteriores cobraram

O PDF do hackathon é curto. Os enunciados das fases 1 a 4 mostram o padrão de avaliação esperado.

| Fase | Cobrado | No hackathon |
|---|---|---|
| 1 | DDD, JWT, validação, testes com 80% nos domínios críticos, Swagger, Docker, relatório de vulnerabilidades | Entra quase tudo |
| 2 | Clean Architecture, Kubernetes com HPA, Terraform, CI/CD com deploy, vídeo mostrando escalabilidade | Entra |
| 3 | API Gateway, serverless, branch protegida, logs JSON, dashboards, alertas, RFC, ADR, diagrama ER e de sequência | Entra, menos serverless e nuvem obrigatória |
| 4 | Microsserviços com banco próprio (SQL e NoSQL), SAGA, BDD, 80% por serviço, SonarQube | SAGA, BDD, cobertura e SonarQube entram |

**Diferenças que o grupo deve confirmar**
- As fases 3 e 4 pediram repositórios separados; o ADR-006 propõe mono-repo, e o hackathon aceita "projeto(s)".
- A fase 4 pediu um banco por serviço, com um NoSQL. Aqui só a api-service tem banco, e o hackathon não exige NoSQL.
- O vídeo do hackathon é de até **10 minutos**, não 15.

---

## 4. As 10 etapas (uma por dia)

Tarefas marcadas com (F1) a (F4) vêm do padrão cobrado nos Tech Challenges anteriores: não estão no PDF do hackathon, mas são recomendadas. Cada etapa é também uma issue no repositório oficial, no project "FIAP X - Hackathon".

### Etapa 1 — Dia 1 · Descoberta, requisitos e desenho de arquitetura ✅ concluída

- **Objetivo:** Entender o projeto base e desenhar a arquitetura antes de codar.
- **Exigência do hackathon:** Entregável: documentação da arquitetura.
- **Depende de:** nada

**Tarefas**

- [x] Analisar o projeto base e rodar no Docker
- [x] Event Storming completo e contextos delimitados (F1)
- [x] Linguagem ubíqua, Core e Generic Domain (F1)
- [x] Requisitos funcionais e não funcionais
- [x] Diagramas C4: contexto, contêiner e componente
- [x] RFC-001 e ADRs, ainda como "proposto" (F3)

**Critérios de aceite**

- [x] `docs/` tem requisitos, C4, RFC, ADRs e Event Storming

**Para o vídeo:** Trecho de documentação do vídeo.

### Etapa 2 — Dia 2 · Setup do repositório, esqueleto e ambiente local

- **Objetivo:** Ter a base de código e a infraestrutura local rodando.
- **Exigência do hackathon:** Projeto versionado no GitHub.
- **Depende de:** Etapa 1

**Tarefas**

- [ ] Confirmar a linguagem (Go ou Java) e aceitar os ADRs
- [ ] Proteger a `main`: sem commit direto, Pull Request obrigatório e checagens (F3, F4)
- [ ] Definir o fluxo de branches e o modelo de Pull Request
- [ ] Criar o esqueleto em Clean Architecture dos três serviços, no mono-repo (F2)
- [ ] Docker Compose com PostgreSQL, Redis, RabbitMQ e MinIO, com healthcheck em cada um (F1)
- [ ] `.env.example` sem segredos e scripts para subir e derrubar
- [ ] README com propósito, tecnologias, execução local e diagrama (F1, F3)
- [ ] Pipeline mínimo no GitHub Actions (build e testes) já no primeiro Pull Request

**Critérios de aceite**

- [ ] `docker compose up -d` sobe a infraestrutura com todos os healthchecks verdes
- [ ] Os três serviços compilam e respondem ao healthcheck
- [ ] Um push direto na `main` é recusado

**Para o vídeo:** Comando único subindo o ambiente.

### Etapa 3 — Dia 3 · Autenticação, usuários e segurança

- **Objetivo:** Proteger o sistema por usuário e senha.
- **Exigência do hackathon:** O sistema deve ser protegido por usuário e senha.
- **Depende de:** Etapa 2

**Tarefas**

- [ ] Cadastro com e-mail único e validação de entrada (F1)
- [ ] Login devolvendo JWT com expiração
- [ ] Senha guardada só como hash (bcrypt ou argon2)
- [ ] Middleware JWT em todas as rotas de vídeo
- [ ] Proteções do OWASP Top 10: injeção, limite de tentativas e erros sem detalhe interno
- [ ] Segredos só por variável de ambiente ou Secret
- [ ] LGPD: coletar o mínimo e registrar a finalidade do e-mail
- [ ] Diagrama de sequência do fluxo de autenticação (F3)
- [ ] Swagger das rotas de autenticação (F1)
- [ ] Testes unitários e de integração do fluxo (F1)

**Critérios de aceite**

- [ ] Rota protegida sem token responde 401
- [ ] Um usuário não enxerga nada de outro
- [ ] Nenhuma senha em texto puro no banco ou nos logs

**Para o vídeo:** Cadastro, login e uma chamada recusada sem token.

### Etapa 4 — Dia 4 · Upload de vídeo e persistência

- **Objetivo:** Receber o vídeo e registrar o job.
- **Exigência do hackathon:** O sistema deve persistir os dados. Entregável: script de criação do banco.
- **Depende de:** Etapa 3

**Tarefas**

- [ ] `POST /videos` validando formato e tamanho máximo (decidir o limite)
- [ ] Gravar o arquivo no object storage com ID único por job
- [ ] Modelar `Usuario` e `VideoJob` com migrations
- [ ] Gravar o job como recebido
- [ ] Script SQL de criação do banco, versionado
- [ ] Diagrama ER e explicação dos relacionamentos (F3)
- [ ] Justificar a escolha do banco no ADR-003 (F1, F3)
- [ ] Swagger do upload
- [ ] Testes do caso de uso e do repositório

**Critérios de aceite**

- [ ] Upload devolve o identificador do job sem esperar o processamento
- [ ] O script cria o banco do zero
- [ ] Dois uploads no mesmo segundo não colidem

**Para o vídeo:** Upload e o registro no banco.

### Etapa 5 — Dia 5 · Mensageria, resiliência e SAGA

- **Objetivo:** Não perder nenhuma requisição em picos.
- **Exigência do hackathon:** Em caso de picos, o sistema não deve perder uma requisição.
- **Depende de:** Etapa 4

**Tarefas**

- [ ] Filas e exchanges duráveis, mensagens persistentes
- [ ] Publisher confirms e ack manual
- [ ] Outbox na api-service
- [ ] Retentativas com intervalo e Dead Letter Queue
- [ ] Consumidores idempotentes
- [ ] SAGA coreografada, com a compensação descrita: marcar erro e avisar (F4)
- [ ] Documentar a escolha da SAGA e justificar no README (F4)
- [ ] Contrato das mensagens documentado
- [ ] Teste de integração com o broker

**Critérios de aceite**

- [ ] Com o worker parado, os uploads ficam na fila e são processados quando ele volta
- [ ] Com o RabbitMQ parado, nada se perde: a outbox publica depois
- [ ] Mensagem repetida não duplica resultado

**Para o vídeo:** Parar o worker, enviar vídeos e religar.

### Etapa 6 — Dia 6 · Worker de processamento (ffmpeg, frames e ZIP)

- **Objetivo:** Transformar o vídeo em um ZIP de frames.
- **Exigência do hackathon:** Processar mais de um vídeo ao mesmo tempo.
- **Depende de:** Etapa 5

**Tarefas**

- [ ] Consumir `video.uploaded`
- [ ] Extrair 1 frame por segundo com ffmpeg, como no projeto base
- [ ] Gerar o ZIP e gravar no storage
- [ ] Publicar `video.started`, `video.processed` e `video.failed`
- [ ] Concorrência configurável e várias réplicas
- [ ] Limpar temporários, inclusive em falha
- [ ] Vídeo corrompido vai para erro sem travar a fila
- [ ] Encerrar sem perder o job em andamento
- [ ] Testes unitários com o ffmpeg simulado e um teste com vídeo real

**Critérios de aceite**

- [ ] Vários vídeos enviados juntos são processados em paralelo
- [ ] A falha de um vídeo não afeta os outros
- [ ] Não sobra arquivo temporário

**Para o vídeo:** Vários vídeos processando ao mesmo tempo.

### Etapa 7 — Dia 7 · Status, download e notificações

- **Objetivo:** Fechar a jornada do usuário.
- **Exigência do hackathon:** Listagem de status dos vídeos de um usuário. Notificar o usuário em caso de erro.
- **Depende de:** Etapa 6

**Tarefas**

- [ ] `GET /videos` com os status do usuário, mais recentes primeiro e paginado
- [ ] Atualizar o status a partir dos eventos, sem voltar de um estado final
- [ ] Cache de status no Redis, invalidado na mudança
- [ ] `GET /videos/{id}/download` só para o dono e só se concluído
- [ ] notification-service consumindo `notification.requested`
- [ ] E-mail de erro por SMTP (escolher o provedor; usar um falso em desenvolvimento)
- [ ] Um único aviso por falha
- [ ] Swagger completo ou coleção Postman (F1, F2)
- [ ] Teste BDD do fluxo completo: enviar, processar e baixar (F4)

**Critérios de aceite**

- [ ] O download de vídeo de outro usuário é negado
- [ ] Um processamento com falha gera exatamente um e-mail
- [ ] O fluxo BDD passa

**Para o vídeo:** Listagem, download e o e-mail de erro chegando.

### Etapa 8 — Dia 8 · Testes, qualidade, segurança e CI/CD

- **Objetivo:** Garantir a qualidade e automatizar o pipeline.
- **Exigência do hackathon:** Testes que garantam a qualidade. CI/CD da aplicação.
- **Depende de:** Etapa 7 (os testes começam na Etapa 3)

**Tarefas**

- [ ] Cobertura mínima de 80% em cada serviço (F1, F4)
- [ ] Testes de integração e ponta a ponta no pipeline
- [ ] SonarQube ou SonarCloud com quality gate (F4)
- [ ] Lint e análise estática
- [ ] Scan de vulnerabilidades no código, dependências e imagens, com relatório (F1)
- [ ] Pipeline por serviço: build, testes, qualidade, imagem e publicação (F2, F4)
- [ ] Deploy no Kubernetes e aplicação dos scripts de banco pelo pipeline (F2)
- [ ] Evidências de cobertura no README (F4)

**Critérios de aceite**

- [ ] Pull Request com teste falhando ou quality gate reprovado não entra
- [ ] Merge na `main` publica as imagens
- [ ] Relatório de vulnerabilidades em `docs/`

**Para o vídeo:** Execução do pipeline de ponta a ponta.

### Etapa 9 — Dia 9 · Kubernetes, infraestrutura como código e observabilidade

- **Objetivo:** Escalar e monitorar a aplicação.
- **Exigência do hackathon:** Arquitetura que permita escalar. Stack recomendada: Prometheus e Grafana.
- **Depende de:** Etapa 8

**Tarefas**

- [ ] Dockerfiles multi-stage
- [ ] Manifestos em `/k8s`: Deployments, Services, ConfigMaps e Secrets (F2)
- [ ] Probes de liveness e readiness
- [ ] HPA no worker (F2)
- [ ] Terraform em `/infra` para o cluster local e o banco, com instruções (F2)
- [ ] Ponto de entrada único com Ingress ou API Gateway (F3)
- [ ] Logs estruturados em JSON com ID de correlação (F3)
- [ ] Métricas: latência da API, CPU, memória, fila e uptime (F3)
- [ ] Dashboard: vídeos por dia, tempo médio por status e erros (F3)
- [ ] Alertas para falha de processamento e fila acumulada (F3)
- [ ] Traces com OpenTelemetry (F4)
- [ ] Teste de carga simples para mostrar o HPA

**Critérios de aceite**

- [ ] Sob carga, o número de workers aumenta sozinho
- [ ] Um mesmo job é rastreável nos três serviços pelos logs
- [ ] O alerta de falha dispara

**Para o vídeo:** Carga, escalonamento e dashboard ao vivo.

### Etapa 10 — Dia 10 · Documentação final, vídeo e entrega

- **Objetivo:** Empacotar e entregar.
- **Exigência do hackathon:** Documentação da arquitetura, script do banco, link do GitHub e vídeo de no máximo 10 minutos.
- **Depende de:** Etapa 9

**Tarefas**

- [ ] Revisar C4, RFC, ADRs (como aceitos) e README com o que foi construído
- [ ] Diagrama geral com microsserviços, banco e comunicação (F4)
- [ ] Conferir o script de criação do banco em um ambiente limpo
- [ ] Conferir os requisitos um a um
- [ ] Roteiro do vídeo: documentação, arquitetura e projeto funcionando
- [ ] Gravar o vídeo com **no máximo 10 minutos** (nas fases anteriores eram 15)
- [ ] Publicar no YouTube ou Vimeo, público ou não listado (F2 a F4)
- [ ] PDF de entrega com participantes e links (F1 a F4)
- [ ] Confirmar se o usuário `soat-architecture` precisa de acesso (F1 a F3)

**Critérios de aceite**

- [ ] Uma pessoa de fora consegue rodar o projeto só com o README
- [ ] Todos os links do PDF abrem para quem vai avaliar

**Para o vídeo:** O próprio vídeo.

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