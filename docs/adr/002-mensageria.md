# ADR-002 Mensageria

**Status:** proposto

## Contexto
Picos não podem perder requisições e vários vídeos devem ser processados em paralelo.

## Decisão
**RabbitMQ** com filas duráveis, mensagens persistentes, publisher confirms, ack manual, retentativas e DLQ. A api-service usa o padrão outbox para publicar. Alternativa: Kafka, mais complexo para uma fila de tarefas.

## Consequências
Uma mensagem pode ser entregue mais de uma vez, então os consumidores precisam ser idempotentes.
