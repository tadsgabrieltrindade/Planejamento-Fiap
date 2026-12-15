# ADR-006 Organização do repositório

**Status:** proposto

## Contexto
Três serviços, um grupo e 10 dias de prazo.

## Decisão
**Mono-repo** com uma pasta por serviço e um Dockerfile cada.

## Consequências
Um só pipeline e um só link para entregar. O pipeline precisa filtrar o que mudou em cada serviço.
