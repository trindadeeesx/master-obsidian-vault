---
titulo: "JPA e Hibernate"
dominio: "Tecnologia"
tags:
  - tecnologia
  - backend
  - banco-de-dados
status: "🟢 Completo"
criado: "2024-06-25"
modificado: "2026-05-17"
---

# ⚙️ JPA e Hibernate

## Visão Geral

A **Jakarta Persistence API** (JPA, anteriormente Java Persistence API) é uma especificação Java — um conjunto de interfaces e anotações que define como objetos Java devem ser mapeados para tabelas relacionais. O **Hibernate** é a implementação de referência mais popular desta especificação, adicionando funcionalidades além do que a spec exige. A separação entre especificação e implementação é importante: o código escrito contra a JPA API é portável (teoricamente), embora na prática Hibernate seja quase onipresente no ecossistema Java/Spring.

O mapeamento objeto-relacional começa pelas **entidades**: classes Java anotadas com `@Entity` que correspondem a tabelas; `@Id` marca a chave primária; `@GeneratedValue` define a estratégia de geração (IDENTITY delega ao banco, SEQUENCE usa uma sequência SQL — preferida por permitir batching); `@Column` customiza nome e restrições. Os **relacionamentos** são o aspecto mais complexo: `@ManyToOne` com a FK na tabela da entidade "filha" (ex: Post com FK para User); `@OneToMany(mappedBy = "post")` no lado inverso (sem FK própria); `@ManyToMany` com tabela de junção via `@JoinTable`; `@OneToOne` para relacionamentos 1:1.

O **ciclo de vida** de uma entidade JPA tem quatro estados: **Transient** (instância criada, não associada ao contexto de persistência), **Persistent/Managed** (gerenciada pelo EntityManager — mudanças são rastreadas e sincronizadas automaticamente no flush), **Detached** (foi persistent mas o contexto foi fechado — mudanças não são rastreadas), **Removed** (marcada para deleção). A **JPQL** (Java Persistence Query Language) opera sobre entidades e campos Java, não sobre tabelas e colunas SQL — `SELECT u FROM User u WHERE u.email = :email`. A Criteria API permite construir queries dinâmicas type-safe programaticamente.

## Por Que Importa

O **problema N+1** é o bug de performance mais comum com JPA: uma query principal retorna N entidades, e para cada uma o Hibernate faz uma query separada para carregar associações lazy — resultado: N+1 queries ao banco. A solução é `JOIN FETCH` na JPQL ou `@EntityGraph` para forçar carregamento conjunto. O `@Transactional` deve envolver operações que precisam de consistência — fora de uma transação, acessar uma associação lazy lança `LazyInitializationException`. O **cache L2** (Ehcache, Caffeine, Redis) armazena entidades entre contextos de persistência, reduzindo acessos ao banco para dados estáveis.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Problema N+1 | N queries adicionais para carregar associações lazy; resolver com JOIN FETCH ou @EntityGraph |
| Lazy vs. Eager | @OneToMany é lazy por padrão (carrega sob demanda); @ManyToOne é eager; cuidado fora de transação |
| JPQL vs. SQL nativo | JPQL opera sobre entidades Java; nativeQuery=true para SQL direto quando necessário |
| Cache L2 | Cache entre contextos; reduz round-trips ao banco para entidades lidas frequentemente |

## Conexões

```
JPA e Hibernate
├── relacionado com: [[PostgreSQL]]
├── fundamento de: [[Spring Boot]]
└── pressupõe: [[Padrão Repository]]
```

## Notas de Estudo

> "O Hibernate é poderoso e conveniente, mas a abstração tem um custo: ignorar o SQL gerado é o caminho certo para problemas de performance em produção."
> — Vlad Mihalcea, *High-Performance Java Persistence*

## Links

← [[Index - Tecnologia]] | → [[Padrão Repository]] | → [[PostgreSQL]]

---
*Backlinks automáticos*: Padrão Repository · PostgreSQL · Flyway Migrations · Spring Boot · Escravos de Maria - Backend
