---
titulo: "Microserviços"
dominio: "Tecnologia"
tags:
  - tecnologia
  - arquitetura
  - backend
  - distribuído
  - arquitetura-sw
status: "🟢 Completo"
criado: "2024-04-10"
modificado: "2026-05-16"
---

# ⚙️ Microserviços

## Visão Geral

Microserviços é um estilo arquitetural onde uma aplicação é decomposta em um conjunto de serviços pequenos, independentes e deployáveis autonomamente, cada um executando em seu próprio processo e se comunicando via mecanismos leves (REST, gRPC, mensageria). Cada serviço é responsável por um **Bounded Context** bem definido (conceito do Domain-Driven Design) e idealmente possui seu próprio banco de dados — o princípio de **database-per-service** garante desacoplamento real e permite que cada serviço escolha o tipo de storage mais adequado (SQL, NoSQL, time-series).

A comunicação entre serviços pode ser **síncrona** (REST via HTTP ou gRPC para baixa latência) ou **assíncrona** (via [[Mensageria]] com Kafka ou RabbitMQ, preferida para operações que não precisam de resposta imediata). Padrões essenciais em arquiteturas de microserviços incluem: **API Gateway** (ponto de entrada único, autenticação centralizada, rate limiting); **Service Discovery** (Consul, Eureka — serviços se registram e se encontram dinamicamente); **Circuit Breaker** (Resilience4j — evita cascata de falhas); **Distributed Tracing** (Jaeger, Zipkin, OpenTelemetry — rastreia requisições entre serviços).

A **consistência eventual** é um trade-off central: sem uma única transação distribuída abrangendo múltiplos serviços, o sistema precisa aceitar que dados podem estar temporariamente inconsistentes. O padrão **Saga** (coreografia ou orquestração) gerencia transações de longa duração com compensações. O **Event Sourcing** armazena o log de eventos como fonte de verdade em vez do estado atual, habilitando auditoria completa e reconstrução de estado. **CQRS** (Command Query Responsibility Segregation) separa operações de escrita de leitura com modelos otimizados para cada caso.

## Por Que Importa

Microserviços permitem que equipes grandes trabalhem de forma independente em serviços isolados, com ciclos de deployment autônomos — uma equipe pode deployar seu serviço sem coordenar com outras. O **scaling independente** é outra vantagem: apenas os serviços com alta demanda precisam de mais recursos, ao contrário de uma aplicação monolítica que escala toda como um bloco.

Os desafios são substanciais: overhead operacional (cada serviço precisa de CI/CD, monitoramento, logging, deploy), complexidade de rede (latência, falhas parciais, timeouts), debugging distribuído e a dificuldade de garantir consistência de dados. Para times pequenos ou aplicações de baixa complexidade, um **monólito modular** bem estruturado é frequentemente a melhor escolha — microserviços são a solução para problemas de escala organizacional e técnica, não um padrão universal.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Database per Service | Cada serviço gerencia seus dados isoladamente; elimina coupling via banco compartilhado |
| Síncrono vs Assíncrono | REST/gRPC para resposta imediata; mensageria para desacoplamento temporal e resiliência |
| Circuit Breaker | Abre o circuito após N falhas consecutivas; evita que falha em um serviço se propague para todos |
| API Gateway | Ponto de entrada centralizado; lida com autenticação, SSL termination, routing e rate limiting |
| Saga Pattern | Coordena transações distribuídas via eventos compensatórios; substitui 2PC em ambientes distribuídos |
| Bounded Context | Limite explícito dentro do qual um modelo de domínio é válido; mapeia 1:1 com um microserviço ideal |

## Conexões

```
Microserviços
├── relacionado com: [[Event-Driven Architecture]]
├── relacionado com: [[Mensageria]]
├── relacionado com: [[REST API]]
├── fundamento de: [[Kubernetes]]
├── relacionado com: [[Docker]]
└── relacionado com: [[CI-CD Pipelines]]
```

## Notas de Estudo

> "Microservices — yet another new term on the crowded streets of software architecture. Although our natural inclination is to pass such things by with a contemptuous glance, this bit of terminology describes a style of software systems that we are finding more and more appealing."
> — Martin Fowler & James Lewis

## Links

← [[Index - Tecnologia]] | → [[Event-Driven Architecture]] | → [[Mensageria]]

---
*Backlinks automáticos*: Event-Driven Architecture · Mensageria · Kubernetes · REST API · Docker
