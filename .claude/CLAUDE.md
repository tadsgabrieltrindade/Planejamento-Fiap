# Memória do projeto FIAP X

O Claude Code lê este arquivo ao abrir o projeto. O que foi feito, em ordem, está em [historico.md](historico.md).

## Projeto

Hackathon da Fase 5 da Pós-Tech FIAP 15SOAT: reconstruir um sistema que recebe um vídeo e devolve os frames em um ZIP. Prazo de 10 dias, em 10 etapas, em grupo.

## Onde fica cada coisa

| O quê | Onde |
|---|---|
| Repositório oficial (referência para documentação e código) | https://github.com/TechChallengeFase1/hackathon-fiapx |
| Planejamento (este repositório, público) | https://github.com/tadsgabrieltrindade/Planejamento-Fiap |
| Plano das etapas | `PLANO-IMPLEMENTACAO-HACKATHON.md` |
| Página do plano (pública) | https://claude.ai/artifact/LnyuUzN9e2wQxSncy6zaTy |
| Board do hackathon | https://miro.com/app/board/uXjVECE_gY0=/ |
| Board do projeto anterior (oficina), modelo de Event Storming | https://miro.com/app/board/uXjVGs8Rbt0=/ |

## Como trabalhar aqui

- Conversar em português do Brasil.
- **Nunca versionar o material do curso**: os PDFs têm dados pessoais e são de uso restrito.
- Perguntar antes de commitar e subir, salvo quando o pedido já mandar subir.
- Manter as versões anteriores dos documentos: criar uma nova em vez de sobrescrever.
- Seguir o material das aulas, em especial o da Fase 1 (DDD, C4, RFC, ADR).
- Event Storming na notação do grupo: brainstorm, linha do tempo, aperfeiçoamento, separação em agregados e dicionário de linguagem ubíqua, separando Core e Generic Domain.

## Decisões (todas ainda propostas)

- Três serviços: api-service, processing-worker e notification-service, em Clean Architecture.
- RabbitMQ (DLQ e outbox), PostgreSQL só na api-service, Redis e MinIO ou S3.
- Docker Compose no desenvolvimento, Kubernetes com HPA na entrega, GitHub Actions.
- Mono-repo. Linguagem: Go proposta, Java como alternativa.
- Domínio: Processamento de vídeos é Core; cadastros e notificações são Generic.

## Pendências

- Confirmar Go ou Java antes de criar o esqueleto dos serviços.
- Aprovar a RFC-001 e marcar os ADRs como aceitos.
- Tamanho máximo do vídeo, número de tentativas, provedor de e-mail e tempo de retenção (LGPD).

## Projeto base

Go com Gin e ffmpeg, em `projeto-fiapx_projeto_base/`. Sobe com `docker compose up -d --build` nessa pasta, na porta 8090. Falha com uploads simultâneos e não tem login; o código original não foi corrigido.
