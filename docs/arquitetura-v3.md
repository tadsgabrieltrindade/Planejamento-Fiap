# Arquitetura (versão 3)

> Refaz o Event Storming na notação usada pelo grupo, seguindo o passo a passo da Aula 6 e os padrões de mapa de contexto da Aula 4 (Fase 1). Substitui o Event Storming e as relações entre contextos da [versão 2](arquitetura-v2.md). Agregados, eventos de integração, linguagem ubíqua e C4 continuam valendo como estão na versão 2.

Board no Miro (seções 7, 8 e 9): https://miro.com/app/board/uXjVECE_gY0=/

## Legenda

| Sigla | Elemento | Cor |
|---|---|---|
| EV | Evento de domínio (passado) | laranja |
| CMD | Comando (imperativo) | ciano |
| POL | Política (reage a evento e dispara comando) | roxo |
| ML | Modelo de leitura (consultado antes do comando) | verde |
| AT | Ator | amarelo claro, estreito |
| AG | Agregado | amarelo claro, barra alta |
| SE | Sistema externo | rosa |
| PA | Ponto de atenção | losango vermelho |

## 1. Linha do tempo

As barras `║` marcam os eventos pivotais, que indicam a fronteira entre contextos.

```mermaid
flowchart LR
  classDef ev fill:#ffc107,stroke:#1a1a1a,color:#1a1a1a
  classDef pa fill:#ff7a85,stroke:#1a1a1a,color:#1a1a1a
  classDef piv fill:#1a1a1a,stroke:#1a1a1a,color:#ffffff

  a[Usuário cadastrado]:::ev --> b[Usuário autenticado]:::ev --> p1[║]:::piv --> c[Vídeo enviado]:::ev --> d[Vídeo enfileirado]:::ev --> e[Processamento iniciado]:::ev --> f[Vídeo processado]:::ev --> p2[║]:::piv --> g[Job concluído]:::ev --> h[ZIP baixado]:::ev

  a -.-> x1[Autenticação recusada]:::ev
  b -.-> x2[Envio rejeitado]:::ev
  e -.-> x3[Processamento falhou]:::ev -.-> x4[Job marcado com erro]:::ev -.-> x5[Usuário notificado]:::ev

  pa1{Tamanho máximo?}:::pa --> x2
  pa2{Mensagem repetida?}:::pa --> e
  pa3{Quantas tentativas?}:::pa --> x3
  pa4{LGPD: guardar por quanto tempo?}:::pa --> h
```

## 2. Modelo por contexto e agregado

Cada linha se lê como no board: `ML → AT → CMD → AG → EV → POL`.

### Identidade (suporte)

| AT | CMD | AG | EV |
|---|---|---|---|
| Visitante | Cadastrar usuário | Usuário | Usuário cadastrado |
| Usuário | Autenticar | Usuário | Usuário autenticado |

### Processamento de Vídeos (núcleo)

| ML | AT | CMD | AG | EV | POL |
|---|---|---|---|---|---|
| | Usuário | Enviar vídeo | VideoJob | Vídeo enviado | Sempre que enviado, enfileirar |
| | | Enfileirar processamento | VideoJob | Vídeo enfileirado | Havendo worker livre, processar |
| | | Processar vídeo | Processamento | Processamento iniciado | Quando iniciar, atualizar o status |
| | | Atualizar status | VideoJob | Job em processamento | |
| | | Extrair frames e gerar ZIP (SE: ffmpeg) | Processamento | Vídeo processado | Quando processado, concluir o job |
| | | Concluir job | VideoJob | Job concluído | |
| | | | Processamento | Processamento falhou | Esgotadas as tentativas, registrar erro |
| | | Registrar erro | VideoJob | Job marcado com erro | Se houve erro, avisar o usuário |
| Lista de status | Usuário | Baixar ZIP | VideoJob | ZIP baixado | |

### Notificação (genérico)

| CMD | AG | EV | SE |
|---|---|---|---|
| Enviar e-mail | Notificação | Usuário notificado | Servidor de e-mail |

## 3. Mapa de contexto

```mermaid
flowchart RL
  p["Processamento de Vídeos<br/>(D de Identidade, U de Notificação)"] -->|conformista: usa o id do JWT| i["Identidade (U)"]
  n["Notificação (D)"] -->|linguagem publicada: eventos| p
  n -->|conformista: SMTP| s["Servidor de e-mail (U, externo)"]
```

A seta vai de quem depende para quem fornece.
