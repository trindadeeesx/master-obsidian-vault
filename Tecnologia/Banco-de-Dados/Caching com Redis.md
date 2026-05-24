---
titulo: "Caching com Redis"
dominio: "Tecnologia"
tags:
  - tecnologia
  - cache
  - performance
  - banco-de-dados
status: "🟢 Completo"
criado: "2024-09-05"
modificado: "2026-05-17"
---

# ⚙️ Caching com Redis

## Visão Geral

Redis (Remote Dictionary Server) é um banco de dados in-memory open-source, escrito em C, projetado para operações de altíssima velocidade — latências na ordem de microssegundos. Diferente de bancos relacionais ou documentais, o Redis mantém todos os dados na memória RAM, com opções de persistência em disco (RDB snapshots e AOF — Append Only File). É amplamente utilizado como camada de cache, message broker, armazenamento de sessões e contador em tempo real.

O Redis oferece um conjunto rico de **estruturas de dados nativas**: Strings (get/set/incr — contadores, tokens), Hashes (mapeamento de campos, ideal para objetos), Lists (lpush/rpush/lpop — filas FIFO/LIFO), Sets (coleções sem duplicatas, operações sunion/sinter/sdiff), Sorted Sets (com score numérico — ranking, leaderboards, timeseries simples), Streams (log de eventos append-only, similar ao Kafka em escala menor) e HyperLogLog (estimativa de cardinalidade com memória mínima). O **TTL** (Time to Live) permite expiração automática de chaves — essencial para caches.

Os **padrões de caching** definem como a aplicação e o cache interagem. No **cache-aside** (lazy loading), a aplicação gerencia tudo: lê do cache, e em caso de miss consulta o banco e popula o cache — é o padrão mais flexível e comum. No **read-through**, o cache gerencia a leitura do banco transparentemente. No **write-through**, cada escrita passa pelo cache antes de ir ao banco — consistência máxima com latência adicional. No **write-behind** (write-back), o cache persiste no banco de forma assíncrona — maior throughput, risco de perda em falhas.

## Por Que Importa

A **Spring Cache abstraction** permite adicionar caching de forma declarativa: `@Cacheable("users")` armazena o resultado de um método no Redis com a chave especificada; `@CacheEvict` invalida entradas; `@CachePut` atualiza sem remover. O `RedisCacheManager` configura TTL, serialização e políticas. O **Spring Session com Redis** resolve o problema de sessões em arquiteturas multi-instância — todas as instâncias leem do mesmo Redis em vez de manter sessão local. O Redis Pub/Sub (`SUBSCRIBE`/`PUBLISH`) permite mensagens simples entre serviços. Para alta disponibilidade, **Redis Sentinel** monitora e promove automaticamente replicas. Para escala horizontal, **Redis Cluster** fragmenta os dados em múltiplos nós via hash slots.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Cache-aside | App gerencia: lê cache → miss → lê DB → popula cache; mais flexível e comum |
| Write-through | Escrita passa pelo cache e vai ao DB sincronamente; consistência máxima |
| @Cacheable / @CacheEvict | Abstração Spring; adiciona caching declarativo sem lógica manual |
| Redis Sentinel vs. Cluster | Sentinel para HA (failover automático); Cluster para sharding horizontal |

## Conexões

```
Caching com Redis
├── relacionado com: [[Event-Driven Architecture]]
├── fundamento de: [[Microserviços]]
└── pressupõe: [[Spring Boot]]
```

## Notas de Estudo

> "There are only two hard things in Computer Science: cache invalidation and naming things."
> — Phil Karlton

## Links

← [[Index - Tecnologia]] | → [[Spring Boot]] | → [[Microserviços]]

---
*Backlinks automáticos*: Spring Boot · Microserviços · Rate Limiting · WebSockets · Nexus - IA Doméstica
