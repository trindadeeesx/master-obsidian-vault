---
titulo: "DTOs"
dominio: "Tecnologia"
tags:
  - tecnologia
  - padrão-de-projeto
  - backend
status: "🟢 Completo"
criado: "2024-08-05"
modificado: "2026-05-17"
---

# ⚙️ DTOs

## Visão Geral

Data Transfer Objects (DTOs) são objetos cujo único propósito é transportar dados entre camadas de uma aplicação ou entre sistemas, sem conter lógica de negócio. O conceito foi introduzido por Martin Fowler em *Patterns of Enterprise Application Architecture* como solução para reduzir o número de chamadas remotas ao agrupar dados relacionados em um único objeto de transferência. Em APIs REST modernas, os DTOs cumprem um papel ainda mais crítico: **desacoplar o contrato público da API da estrutura interna do domínio**.

Expor entidades JPA diretamente em endpoints tem riscos concretos: vaza campos sensíveis (senhas, tokens), cria acoplamento rígido entre o schema do banco e o contrato da API (qualquer mudança interna quebra clientes externos), impede formatação diferente por contexto e pode disparar carregamento lazy não intencional. Os DTOs resolvem isso ao criar objetos específicos para cada finalidade: **Request DTOs** recebem e validam os dados da requisição com Bean Validation; **Response DTOs** controlam exatamente o que é enviado ao cliente, sem expor campos internos.

O **mapeamento** entre entidades e DTOs pode ser feito manualmente (verboso mas explícito), com ModelMapper (usa reflection — conveniente mas com overhead de runtime e erros difíceis de debugar) ou com **MapStruct** — a solução recomendada. O MapStruct é um processador de anotações que gera código de mapeamento em compile-time, com zero overhead de runtime, type-safe e fácil de depurar. Os **Java Records** são ideais como DTOs imutáveis e concisos: `record UserResponse(Long id, String name, String email) {}` gera automaticamente construtor, getters, equals e toString. As **projeções JPA** (interface ou class projections) permitem buscar apenas os campos necessários sem hidratar a entidade completa, evitando over-fetching e melhorando performance.

## Por Que Importa

Joshua Bloch em *Effective Java* defende objetos imutáveis como padrão. DTOs imutáveis (Records ou classes com campos final) eliminam bugs de mutação acidental, são thread-safe por natureza e expressam claramente a intenção de transferência sem efeitos colaterais. Em APIs públicas, o DTO não é um antipadrão burocrático — é a fronteira que protege o domínio interno da volatilidade do mundo externo. Mudar a estrutura interna sem afetar clientes só é possível com essa camada de tradução.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Request DTO | Recebe dados da requisição; validado com Bean Validation antes de chegar ao Service |
| Response DTO | Controla o contrato de saída; evita expor entidades JPA e campos sensíveis |
| MapStruct | Geração de mapeamento em compile-time; zero overhead, type-safe, recomendado |
| Java Records como DTO | Sintaxe compacta, imutável por padrão; ideal para respostas e valores de retorno |

## Conexões

```
DTOs
├── relacionado com: [[Padrão Service]]
├── fundamento de: [[REST API]]
└── pressupõe: [[Java Records]]
```

## Notas de Estudo

> "O DTO existe para que seu domínio possa mudar livremente sem quebrar o contrato com o mundo exterior. É a camada de tradução entre o que você é e o que você mostra."
> — Martin Fowler, *Patterns of Enterprise Application Architecture*

## Links

← [[Index - Tecnologia]] | → [[Java Records]] | → [[Padrão Service]]

---
*Backlinks automáticos*: Java Records · Padrão Service · Padrão Repository · Validação com Bean Validation · Spring Boot
