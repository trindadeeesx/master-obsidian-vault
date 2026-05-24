---
titulo: "Event-Driven Architecture"
dominio: "Tecnologia"
tags:
  - tecnologia
  - arquitetura
  - mensageria
  - backend
  - arquitetura-sw
status: "🟢 Completo"
criado: "2024-04-25"
modificado: "2026-05-16"
---

# ⚙️ Event-Driven Architecture

## Visão Geral

Event-Driven Architecture (EDA) é um paradigma arquitetural onde o fluxo de informação é determinado pela produção, detecção e consumo de **eventos** — representações imutáveis de fatos que ocorreram no sistema (`PedidoCriado`, `PagamentoAprovado`, `EstoqueBaixo`). Os componentes são desacoplados: **producers** publicam eventos sem conhecimento de quem os consumirá; **consumers** assinam eventos de interesse e reagem de forma independente. O **message broker** (Apache Kafka, RabbitMQ, Amazon SNS/SQS) é a infraestrutura que roteia eventos entre producers e consumers.

O **Event Sourcing** é um padrão complementar onde o estado de uma entidade é derivado de uma sequência de eventos armazenados imutavelmente no **event store**. Em vez de salvar `saldo = 1500`, salva-se `DepositoRealizado(500)`, `SaqueRealizado(200)`, `DepositoRealizado(1200)` — o saldo é calculado aplicando os eventos em ordem. Isso fornece auditoria completa, capacidade de reconstruir estado em qualquer ponto do tempo e facilita integrações via event replay. **CQRS** (Command Query Responsibility Segregation) frequentemente acompanha Event Sourcing: comandos modificam estado (e publicam eventos), queries leem de projeções otimizadas para leitura, atualizadas pelos mesmos eventos.

O padrão **Saga** gerencia transações de longa duração distribuídas entre múltiplos serviços. Em **Choreography Saga**, cada serviço reage a eventos e publica os seus próprios sem coordenador central — simples mas difícil de visualizar o fluxo. Em **Orchestration Saga**, um orquestrador central (ex: Camunda, Temporal) coordena os passos e lida com compensações em caso de falha. A **idempotência** é crítica: consumers devem processar o mesmo evento múltiplas vezes sem efeitos colaterais — fundamental porque brokers geralmente garantem entrega at-least-once.

## Por Que Importa

EDA resolve o acoplamento temporal e estrutural entre serviços: um producer não precisa que o consumer esteja disponível no momento da publicação (desacoplamento temporal), e não precisa conhecer sua interface (desacoplamento estrutural). Isso viabiliza sistemas altamente resilientes e escaláveis — adicionar um novo consumer a um evento existente não requer mudanças no producer. É o padrão natural para [[Microserviços]] e sistemas que precisam de alta disponibilidade.

Os desafios principais são: garantir **ordering** de eventos (Kafka garante ordering dentro de uma partition); gerenciar **exactly-once semantics** (difícil; at-least-once com idempotência é o pragmatismo usual); e o debugging de fluxos distribuídos requer distributed tracing (OpenTelemetry) para correlacionar eventos entre serviços.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Event vs Command vs Query | Event: fato passado (notificação); Command: intenção de ação (pode ser rejeitado); Query: solicitação de dado |
| Event Sourcing | Estado = sequência de eventos; imutável, auditável, reprojetável — complexidade operacional alta |
| CQRS | Separa modelos de escrita e leitura; não requer Event Sourcing, mas os dois combinam bem |
| Choreography | Serviços reagem a eventos autonomamente; simples mas cria dependências implícitas de fluxo |
| Orchestration | Orquestrador central controla o fluxo; visibilidade total, ponto único de falha |
| Dead Letter Queue | Mensagens que falharam após N tentativas são movidas para DLQ; permite análise e reprocessamento manual |

## Conexões

```
Event-Driven Architecture
├── relacionado com: [[Mensageria]]
├── relacionado com: [[Microserviços]]
├── pressupõe: [[REST API]]
├── relacionado com: [[Spring Boot]]
└── fundamento de: [[Escravos de Maria - Backend]]
```

## Notas de Estudo

> "In an event-driven architecture, you invert the dependency. Instead of saying 'I need data from service X', you say 'I react to events from the world around me'. This is a fundamental shift in how systems are composed."
> — Martin Fowler

## Links

← [[Index - Tecnologia]] | → [[Mensageria]] | → [[Microserviços]]

---
*Backlinks automáticos*: Mensageria · Microserviços · Spring Boot · Escravos de Maria - Backend · Kubernetes
