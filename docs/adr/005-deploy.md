# ADR-005 Execução e deploy

**Status:** proposto

## Contexto
A entrega exige escalabilidade e CI/CD.

## Decisão
**Docker Compose** no desenvolvimento e **Kubernetes** local (kind ou minikube) na entrega, com HPA no worker. Pipeline no GitHub Actions.

## Consequências
Dois conjuntos de configuração para manter. A nuvem fica como opcional.
