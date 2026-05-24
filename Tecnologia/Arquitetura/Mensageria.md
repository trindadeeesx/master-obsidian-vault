---
titulo: "Mensageria"
dominio: "Tecnologia"
tags:
  - tecnologia
  - backend
  - assíncrono
  - arquitetura
  - arquitetura-sw
status: "🟢 Completo"
criado: "2024-05-05"
modificado: "2026-05-16"
---

# ⚙️ Mensageria

## Visão Geral

Mensageria é o conjunto de tecnologias e padrões para **comunicação assíncrona** entre componentes de software via **message brokers** intermediários. Em vez de chamadas síncronas diretas (REST, gRPC), o producer publica mensagens em um broker e continua sua execução; os consumers processam essas mensagens quando disponíveis, em seu próprio ritmo. Isso desacopla temporalmente os sistemas e aumenta resiliência — se um consumer está fora do ar, mensagens ficam na fila e são processadas quando ele volta.

**RabbitMQ** implementa o protocolo **AMQP** (Advanced Message Queuing Protocol). A arquitetura é baseada em **Exchanges** (roteadores que recebem mensagens de producers), **Queues** (buffers onde mensagens ficam até ser consumidas) e **Bindings** (regras que ligam exchanges a queues). Tipos de exchange: `direct` (roteamento por routing key exata), `topic` (routing key com wildcards `*` e `#`), `fanout` (broadcast para todas as queues vinculadas) e `headers` (roteamento por headers). RabbitMQ é ideal para workloads que precisam de roteamento sofisticado e confirmação de processamento (ACK/NACK).

**Apache Kafka** é uma plataforma de streaming distribuído baseada em um **log distribuído e imutável**. Mensagens são organizadas em **Topics**, divididos em **Partitions** (paralelismo e ordering por partition). Cada mensagem tem um **offset** que identifica sua posição na partition. **Consumer Groups** permitem que múltiplas instâncias de um consumer compartilhem o trabalho — cada partition é consumida por exatamente uma instância do grupo. Kafka retém mensagens por um período configurável (ex: 7 dias), permitindo replay de eventos — característica fundamental para [[Event-Driven Architecture]] com Event Sourcing.

## Por Que Importa

Mensageria resolve o problema de acoplamento direto em [[Microserviços]]: um serviço de pedidos não precisa aguardar o serviço de notificação responder para completar uma transação. A garantia de entrega **at-least-once** (ao menos uma vez) é a mais comum e prática — consumers devem ser idempotentes para lidar com duplicatas. **Exactly-once** é possível no Kafka com transações, mas com custo de complexidade e performance.

**Dead Letter Queues (DLQ)** são filas especiais onde mensagens que falharam após N tentativas são depositadas, permitindo análise e reprocessamento manual sem perda de dados. Em [[Spring Boot]], a integração com RabbitMQ é feita via `spring-boot-starter-amqp` e com Kafka via `spring-kafka`, ambos com auto-configuração completa.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| RabbitMQ vs Kafka | RabbitMQ: roteamento rico, ACK per-message, mensagens deletadas após consumo; Kafka: log imutável, replay, alto throughput |
| At-least-once | Mensagem entregue ao menos uma vez; possível duplicata — consumer deve ser idempotente |
| At-most-once | Mensagem entregue no máximo uma vez; possível perda — adequado para métricas, log não-crítico |
| Exactly-once | Entregue exatamente uma vez; Kafka suporta com transações; alto custo operacional |
| Consumer Group (Kafka) | Múltiplos consumers dividem partitions do topic; escala horizontal de processamento |
| Exchange Fanout (RabbitMQ) | Distribui a mesma mensagem para todas as queues vinculadas — padrão publish/subscribe |

## Conexões

```
Mensageria
├── relacionado com: [[Event-Driven Architecture]]
├── relacionado com: [[Microserviços]]
├── relacionado com: [[Spring Boot]]
├── relacionado com: [[Caching com Redis]]
└── fundamento de: [[Discord Bot Verificação]]
```

## Notas de Estudo

> "A message broker is an intermediary computer program module that translates a message from the formal messaging protocol of the sender to the formal messaging protocol of the receiver."
> — Wikipedia, Message Broker

## Links

← [[Index - Tecnologia]] | → [[Event-Driven Architecture]] | → [[Microserviços]]

---
*Backlinks automáticos*: Event-Driven Architecture · Microserviços · Spring Boot · Caching com Redis · Discord Bot Verificação
