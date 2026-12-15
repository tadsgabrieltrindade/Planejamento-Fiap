# Arquitetura

Board no Miro: https://miro.com/app/board/uXjVECE_gY0=/

## DDD: contextos delimitados

| Contexto | Tipo | Agregado | Comandos | Eventos |
|---|---|---|---|---|
| Identidade | suporte | Usuário | Cadastrar, Autenticar | Usuário cadastrado, Usuário autenticado |
| Processamento de vídeos | núcleo | VideoJob (recebido, processando, concluído, erro) | Enviar, Processar, Listar status, Baixar ZIP | Vídeo enviado, Processamento iniciado, Vídeo processado, Processamento falhou |
| Notificação | genérico | Notificação | Notificar usuário | Notificação enviada |

Política: quando o processamento falhar, enviar e-mail.

## C4 nível 1: contexto

```mermaid
flowchart TD
  u([Usuário]) -->|envia vídeo, consulta status e baixa ZIP| s[FIAP X]
  s -->|pede o envio do aviso de erro| m[Servidor de e-mail]
  m -->|entrega e-mail| u
```

## C4 nível 2: contêineres

```mermaid
flowchart TD
  u([Usuário]) -->|HTTPS| api[api-service]
  api -->|usuários e jobs| pg[(PostgreSQL)]
  api -->|cache de status| rd[(Redis)]
  api -->|grava vídeo e lê ZIP| st[(MinIO ou S3)]
  api -->|video.uploaded e notification.requested| mq[[RabbitMQ]]
  mq -->|video.uploaded| w[processing-worker x N]
  w -->|lê vídeo e grava ZIP| st
  w -->|video.started, processed e failed| mq
  mq -->|eventos de status| api
  mq -->|notification.requested| n[notification-service]
  n -->|SMTP| smtp[Servidor de e-mail]
```

## C4 nível 3: api-service

```mermaid
flowchart TD
  http[Controllers HTTP e JWT] --> uc[Casos de uso]
  ev[Consumidor de status] --> uc
  uc --> ent[Entidades: Usuário e VideoJob]
  uc -->|interface| repo[Repositórios PostgreSQL e Redis]
  uc -->|interface| sto[Gateway de storage]
  uc -->|interface| pub[Outbox e publicador]
```

## C4 nível 3: processing-worker

```mermaid
flowchart TD
  c[Consumidor de video.uploaded] --> uc[Processar vídeo]
  uc -->|interface| ff[Extrator ffmpeg]
  uc -->|interface| zip[Compactador ZIP]
  uc -->|interface| sto[Gateway de storage]
  uc -->|interface| pub[Publicador de eventos]
```
