# ADR-004 Armazenamento de arquivos

**Status:** proposto

## Contexto
Com várias réplicas, o disco local de um container não é visível para os outros.

## Decisão
Object storage compatível com S3: **MinIO** no ambiente local e S3 se houver nuvem.

## Consequências
Arquivos com ID único por job. O download passa pela api-service, que confere o dono do vídeo.
