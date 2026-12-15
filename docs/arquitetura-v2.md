# Arquitetura (versão 2)

> Evolui o Event Storming da [versão 1](arquitetura.md). O C4 não mudou.

Board no Miro: https://miro.com/app/board/uXjVECE_gY0=/

## Event Storming v2: fluxo conectado

```mermaid
flowchart LR
  classDef actor fill:#fff9c4,stroke:#cbb333,color:#333
  classDef cmd fill:#a0c4fb,stroke:#6a8bbf,color:#14315e
  classDef agg fill:#ffe86d,stroke:#cbb333,color:#574900
  classDef evt fill:#ffb575,stroke:#ca7933,color:#542700
  classDef pol fill:#b8acfb,stroke:#7d6dd4,color:#231266
  classDef read fill:#b3e65f,stroke:#84ac43,color:#2f440b
  classDef ext fill:#fd9ae7,stroke:#d04eb3,color:#511341

  subgraph ident [Identidade]
    u1([Usuário]):::actor --> cad[Cadastrar usuário]:::cmd --> ag1[Usuário]:::agg --> ecad[Usuário cadastrado]:::evt
    u2([Usuário]):::actor --> aut[Autenticar]:::cmd --> ag2[Usuário]:::agg --> eaut[Usuário autenticado]:::evt --> jwt[Token de acesso]:::read
  end

  subgraph video [Processamento de Vídeos]
    u3([Usuário autenticado]):::actor --> env[Enviar vídeo]:::cmd --> job[VideoJob]:::agg --> eenv[Vídeo enviado]:::evt
    eenv --> pfila{{Quando enviado, enfileirar}}:::pol --> proc[Processar vídeo]:::cmd --> agp[Processamento de vídeo]:::agg
    ffm[ffmpeg]:::ext --- agp
    agp --> eini[Processamento iniciado]:::evt
    eini -->|sucesso| eok[Vídeo processado]:::evt
    eini -->|erro| efal[Processamento falhou]:::evt
    eok --> pok{{Quando processado, marcar concluído}}:::pol --> lista[Lista de status]:::read
    efal --> pfal{{Quando falhar, marcar erro e avisar}}:::pol --> lista
    lista --> bai[Baixar ZIP]:::cmd --> ebai[ZIP baixado]:::evt
    u4([Usuário autenticado]):::actor --> bai
  end

  subgraph notif [Notificação]
    pfal --> not[Notificar usuário]:::cmd --> agn[Notificação]:::agg --> enot[Notificação enviada]:::evt
    agn --> mail[Servidor de e-mail]:::ext
  end
```

### Pontos em aberto
- Mensagem repetida: como garantir idempotência?
- Vídeo corrompido: retentar ou falhar direto?
- Qual o tamanho máximo do vídeo?
- LGPD: por quanto tempo guardar vídeos e ZIPs?

## Modelo de domínio (DDD)

### Contextos e relações
- **Processamento de Vídeos**: subdomínio núcleo
- **Identidade**: suporte; fornece o id do usuário (cliente e fornecedor)
- **Notificação**: genérico; consome o evento publicado

### Agregados e invariantes
| Agregado | Invariantes | Objetos de valor |
|---|---|---|
| Usuário | E-mail único; senha guardada só como hash | Email, SenhaHash |
| VideoJob (api-service) | Tem um dono; vai de recebido a processando e termina em concluído ou erro; só o dono baixa, e só se concluído | StatusProcessamento, ReferenciaArquivo |
| Processamento de vídeo (worker) | Repetir o mesmo job não duplica o resultado; só conclui com o ZIP salvo | TaxaDeFrames (1 por segundo) |
| Notificação | Um aviso por falha de job | |

### Eventos de integração
| Evento de domínio | Mensagem |
|---|---|
| Vídeo enviado | video.uploaded |
| Processamento iniciado | video.started |
| Vídeo processado | video.processed |
| Processamento falhou | video.failed |
| Pedido de aviso | notification.requested |

### Linguagem ubíqua
- **Vídeo**: arquivo enviado pelo usuário
- **Frame**: imagem extraída do vídeo
- **ZIP**: pacote com os frames
- **Job**: o pedido de processamento de um vídeo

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
