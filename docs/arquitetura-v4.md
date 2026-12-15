# Arquitetura (versão 4)

> Segue o mesmo passo a passo que o grupo usou no [projeto da oficina mecânica](https://miro.com/app/board/uXjVGs8Rbt0=/): brainstorm, linha do tempo, aperfeiçoamento, separação em agregados e dicionário de linguagem ubíqua. Substitui o Event Storming e a classificação dos domínios das versões anteriores. O mapa de contexto continua na [versão 3](arquitetura-v3.md); invariantes, eventos de integração e C4, na [versão 2](arquitetura-v2.md).

Board no Miro (seções 10 a 14): https://miro.com/app/board/uXjVECE_gY0=/

## 1. Brainstorm

Eventos levantados sem ordem:

Vídeo processado · Usuário autenticado · ZIP baixado · Vídeo enviado · Processamento falhou · Usuário cadastrado · Usuário notificado · Job concluído · Envio rejeitado · Vídeo enfileirado · Job marcado com erro · Processamento iniciado · Autenticação recusada · Job em processamento

## 2. Linha do tempo

```mermaid
flowchart LR
  classDef ev fill:#ffb800,stroke:#1a1a1a,color:#1a1a1a
  classDef pa fill:#ff7077,stroke:#1a1a1a,color:#1a1a1a

  a[Usuário cadastrado]:::ev --> b[Usuário autenticado]:::ev --> c[Vídeo enviado]:::ev --> d[Vídeo enfileirado]:::ev --> e[Processamento iniciado]:::ev --> f[Job em processamento]:::ev --> g[Vídeo processado]:::ev --> h[Job concluído]:::ev --> i[ZIP baixado]:::ev

  b -.-> x0[Autenticação recusada]:::ev
  c -.-> x1[Envio rejeitado]:::ev
  f -.-> x2[Processamento falhou]:::ev -.-> x3[Job marcado com erro]:::ev -.-> x4[Usuário notificado]:::ev

  q1{Qual o tamanho máximo?}:::pa --> x1
  q2{Como o status é alterado?}:::pa --> f
  q3{Quantas tentativas?}:::pa --> x2
```

## 3. Aperfeiçoamento

`AT` ator, `CMD` comando, `EV` evento, `POL` política, `ML` modelo de leitura, `SE` sistema externo.

| # | Quem ou o que dispara | CMD | EV |
|---|---|---|---|
| 1 | AT Visitante | Cadastrar usuário | Usuário cadastrado |
| 2 | AT Usuário | Autenticar | Usuário autenticado |
| 3 | AT Usuário | Enviar vídeo | Vídeo enviado |
| 4 | POL Enfileirar o vídeo enviado | Enfileirar processamento | Vídeo enfileirado |
| 5 | POL Processar quando houver worker livre | Processar vídeo | Processamento iniciado |
| 6 | POL Atualizar o status ao iniciar | Atualizar status | Job em processamento |
| 7 | SE ffmpeg | Extrair frames e gerar ZIP | Vídeo processado |
| 8 | POL Concluir o job processado | Concluir job | Job concluído |
| 9 | ML Lista de status, AT Usuário | Baixar ZIP | ZIP baixado |

Exceção:

| Quem ou o que dispara | CMD | EV |
|---|---|---|
| | | Processamento falhou |
| POL Registrar erro ao esgotar tentativas | Registrar erro | Job marcado com erro |
| POL Avisar o usuário do erro | Enviar e-mail (SE Servidor de e-mail) | Usuário notificado |

## 4. Separando em agregados

| Domínio | Contexto | Agregado | Comandos | Eventos |
|---|---|---|---|---|
| **Core** | Processamento de vídeos | VideoJob | Enviar vídeo, Enfileirar processamento, Atualizar status, Concluir job, Registrar erro, Baixar ZIP | Vídeo enviado, Envio rejeitado, Vídeo enfileirado, Job em processamento, Job concluído, Job marcado com erro, ZIP baixado |
| **Core** | Processamento de vídeos | Processamento | Processar vídeo, Extrair frames e gerar ZIP | Processamento iniciado, Vídeo processado, Processamento falhou |
| **Generic** | Gestão de cadastros | Usuário | Cadastrar usuário, Autenticar | Usuário cadastrado, Usuário autenticado, Autenticação recusada |
| **Generic** | Notificações | Notificação | Enviar e-mail | Usuário notificado |

- **Core Domain:** é o que o sistema entrega de valor, transformar o vídeo em frames sem perder pedidos.
- **Generic Domain:** cadastro e notificação são problemas comuns, resolvidos com soluções prontas. Nas versões anteriores a Identidade aparecia como "suporte".

## 5. Dicionário de linguagem ubíqua

| Termo | Descrição |
|---|---|
| Visitante | Pessoa que ainda não tem cadastro |
| Usuário | Pessoa cadastrada que envia vídeos e baixa os resultados |
| Vídeo | Arquivo enviado pelo usuário |
| Job | Pedido de processamento de um vídeo |
| Status do job | Recebido, processando, concluído ou erro |
| Frame | Imagem extraída do vídeo, uma por segundo |
| ZIP | Pacote com os frames de um vídeo |
| Processamento | Extração dos frames e geração do ZIP |
| Fila | Onde o job espera um worker livre |
| Tentativa | Cada execução do processamento de um job |
| Notificação | Aviso de erro enviado por e-mail ao usuário |
