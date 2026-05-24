---
titulo: "PostgreSQL"
dominio: "Tecnologia"
tags:
  - tecnologia
  - banco-de-dados
  - sql
  - backend
status: "🟢 Completo"
criado: "2024-01-15"
modificado: "2026-05-16"
---

# ⚙️ PostgreSQL

## Visão Geral

PostgreSQL é o sistema de gerenciamento de banco de dados relacional open-source mais avançado disponível. Originado no projeto POSTGRES da Universidade da Califórnia em Berkeley (1986) e renomeado para PostgreSQL em 1996, hoje está na versão 16+ com lançamentos anuais. Diferencia-se por ser **ACID compliant**, suportar tipos de dados avançados (arrays, hstore, JSONB, ranges, UUID), extensibilidade (operadores, funções e tipos customizados) e conformidade rigorosa com o padrão SQL.

A arquitetura do PostgreSQL baseia-se em um modelo processo-por-conexão: cada conexão cria um novo processo no sistema operacional, gerenciado pelo **postmaster**. O subsistema de **WAL (Write-Ahead Logging)** garante durabilidade — todas as modificações são registradas no log antes de serem aplicadas aos dados, viabilizando recovery, replicação streaming e Point-in-Time Recovery (PITR). A **replicação** pode ser física (streaming replication, WAL shipping) ou lógica (logical replication com slots), permitindo réplicas de leitura e migração de dados.

O suporte nativo a **JSONB** (Binary JSON, indexável) torna o PostgreSQL competitivo com bancos NoSQL para workloads semiestruturados, sem abrir mão das garantias ACID. As **Window Functions** (`ROW_NUMBER()`, `RANK()`, `LAG()`, `LEAD()`, `SUM() OVER(PARTITION BY ...)`) permitem análises complexas sem subconsultas. As **CTEs** (Common Table Expressions, `WITH`) melhoram legibilidade de queries complexas e permitem CTEs recursivas para grafos e hierarquias. Extensões notáveis: **PostGIS** (dados geoespaciais), **pg_trgm** (similaridade de texto), **pgcrypto** (criptografia), **pg_stat_statements** (análise de queries).

## Por Que Importa

PostgreSQL resolve o problema de escolher entre consistência relacional e flexibilidade NoSQL: oferece ambos. Para sistemas financeiros, e-commerce ou qualquer aplicação que exija integridade referencial, transações complexas e queries analíticas, PostgreSQL é frequentemente a melhor escolha — e gratuito. A integração com [[JPA e Hibernate]] via Spring Boot é trivial com o driver JDBC e o dialect `PostgreSQLDialect`.

O principal desafio é **tuning de performance**: configurações padrão são conservadoras. `shared_buffers` (idealmente 25% da RAM), `work_mem`, `effective_cache_size` e `max_connections` (considerar PgBouncer para pooling) devem ser ajustados para produção. O `EXPLAIN ANALYZE` é indispensável para identificar sequential scans desnecessários e oportunidades de indexação.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Índice B-tree | Padrão; ideal para comparações de igualdade e range queries em dados ordenáveis |
| Índice GIN | Generalizado; ideal para arrays, JSONB e full-text search — suporta operadores `@>`, `&&`, `@@` |
| Índice BRIN | Block Range; extremamente compacto para dados naturalmente ordenados (timestamps, IDs sequenciais) |
| Partial Index | `CREATE INDEX ON orders(status) WHERE status = 'pending'` — índice apenas no subconjunto relevante |
| MVCC | Multi-Version Concurrency Control — readers nunca bloqueiam writers; cada transação vê snapshot consistente |
| VACUUM/AUTOVACUUM | Remove dead tuples gerados pelo MVCC; essencial para evitar table bloat e manter performance |

## Conexões

```
PostgreSQL
├── relacionado com: [[JPA e Hibernate]]
├── relacionado com: [[Flyway Migrations]]
├── relacionado com: [[Padrão Repository]]
├── relacionado com: [[Caching com Redis]]
├── fundamento de: [[Escravos de Maria - Backend]]
└── fundamento de: [[StockSentry - Sistema de Estoque]]
```

## Notas de Estudo

> "PostgreSQL: The World's Most Advanced Open Source Relational Database."
> — Tagline oficial do PostgreSQL

## Links

← [[Index - Tecnologia]] | → [[JPA e Hibernate]] | → [[Flyway Migrations]]

---
*Backlinks automáticos*: JPA e Hibernate · Flyway Migrations · Padrão Repository · Caching com Redis · Escravos de Maria - Backend
