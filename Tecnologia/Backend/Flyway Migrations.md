---
titulo: "Flyway Migrations"
dominio: "Tecnologia"
tags:
  - tecnologia
  - banco-de-dados
  - devops
  - backend
status: "🟢 Completo"
criado: "2024-07-05"
modificado: "2026-05-17"
---

# ⚙️ Flyway Migrations

## Visão Geral

O Flyway é uma ferramenta open-source de **versionamento e migração de banco de dados**, mantida pela Redgate. Ele resolve um problema clássico de desenvolvimento de software: como manter o schema do banco de dados sincronizado entre diferentes ambientes (desenvolvimento, staging, produção) e ao longo do tempo, à medida que a aplicação evolui. Sem uma ferramenta de migração, desenvolvedores aplicam mudanças manualmente e de forma inconsistente — resultado inevitável: divergência entre ambientes e bugs difíceis de rastrear.

O Flyway opera com uma **convenção de nomenclatura estrita**: os scripts SQL de migração seguem o padrão `V{versão}__{descrição}.sql`, com dois underscores separando a versão da descrição (ex: `V1__init_schema.sql`, `V2__add_user_table.sql`, `V3__add_email_index.sql`). O Flyway mantém uma tabela interna chamada `flyway_schema_history` no próprio banco de dados, registrando cada migração executada com seu checksum, timestamp e status. A cada startup da aplicação, o Flyway compara as migrações disponíveis com as já executadas e aplica apenas as pendentes — em ordem sequencial.

Os **comandos principais** do Flyway CLI são: `migrate` (aplica todas as migrações pendentes — o mais usado), `info` (lista o status de todas as migrações: pendente, aplicada, falhou), `validate` (verifica se os checksums das migrações aplicadas correspondem aos arquivos atuais — detecta modificações pós-aplicação), `repair` (corrige o histórico em caso de falha), `baseline` (marca o estado atual como ponto de partida para bases legadas) e `clean` (apaga todo o schema — NUNCA usar em produção). A **integração com Spring Boot** é automática: se `spring.flyway.enabled=true` (padrão), as migrações são executadas no startup antes da aplicação aceitar requisições.

## Por Que Importa

As **boas práticas** são críticas para evitar desastres: nunca modificar uma migração já aplicada em produção (o checksum mudará e o Flyway rejeitará o startup); criar sempre uma nova migração para corrigir erros de migrações anteriores; testar o script em ambiente de desenvolvimento antes de aplicar em produção; considerar scripts idempotentes para facilitar rollbacks. O Flyway se integra naturalmente com **CI/CD**: pipelines podem executar `flyway migrate` como etapa antes do deploy, garantindo que o banco esteja atualizado antes do código novo entrar em produção.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Nomenclatura | `V{versão}__{descrição}.sql` — dois underscores obrigatórios; versão numérica sequencial |
| flyway_schema_history | Tabela de controle com checksum, status e timestamp de cada migração executada |
| migrate vs. validate | migrate aplica pendentes; validate verifica integridade — usar validate em CI |
| Flyway vs. Liquibase | Flyway usa SQL puro (simples, direto); Liquibase suporta XML/YAML/JSON (mais flexível para multi-banco) |

## Conexões

```
Flyway Migrations
├── relacionado com: [[CI-CD Pipelines]]
├── fundamento de: [[Spring Boot]]
└── pressupõe: [[PostgreSQL]]
```

## Notas de Estudo

> "Tratar o schema do banco de dados com o mesmo rigor de versionamento do código-fonte não é opcional em sistemas profissionais — é a diferença entre um deploy confiável e uma sexta-feira de terror."
> — Redgate Flyway Documentation

## Links

← [[Index - Tecnologia]] | → [[PostgreSQL]] | → [[Spring Boot]]

---
*Backlinks automáticos*: PostgreSQL · Spring Boot · JPA e Hibernate · CI-CD Pipelines · Escravos de Maria - Backend
