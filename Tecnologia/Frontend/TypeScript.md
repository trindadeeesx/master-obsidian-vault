---
titulo: "TypeScript"
dominio: "Tecnologia"
tags:
  - tecnologia
  - linguagem
  - frontend
status: "🟢 Completo"
criado: "2024-01-25"
modificado: "2026-05-17"
---

# ⚙️ TypeScript

## Visão Geral

TypeScript é um superset tipado de JavaScript desenvolvido e mantido pela Microsoft, criado por Anders Hejlsberg (o mesmo arquiteto do C# e do Delphi) e lançado em 2012. A premissa é simples e poderosa: todo JavaScript válido é TypeScript válido, mas TypeScript adiciona um sistema de tipos estáticos opcional que é completamente apagado em compile-time — o resultado final é JavaScript puro, sem overhead de runtime. Isso significa que o TypeScript não substitui o JavaScript; ele é uma camada de segurança e expressividade sobre ele.

O **sistema de tipos** do TypeScript é estrutural (duck typing estático): um objeto satisfaz um tipo se tiver os campos e métodos necessários, independentemente de sua declaração explícita. Os tipos primitivos (`string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`) são a base. **Interfaces** e **type aliases** descrevem a forma de objetos. **Generics** (`Array<T>`, `Promise<T>`) permitem código reutilizável tipado. **Union types** (`string | number`) expressam que um valor pode ser de múltiplos tipos; **Intersection types** (`A & B`) combinam tipos. **Literal types** (`"admin" | "user" | "guest"`) criam enumerações de valores específicos sem enum formal.

O **strict mode** (`"strict": true` no tsconfig.json) é o conjunto de verificações mais rigorosas e deve ser sempre habilitado em projetos novos: `noImplicitAny` (proíbe `any` implícito), `strictNullChecks` (null e undefined são tipos distintos — elimina a classe de bugs mais comum em JS), `strictFunctionTypes`, `strictPropertyInitialization`. Os **utility types** da biblioteca padrão são extremamente úteis: `Partial<T>` (todos os campos opcionais), `Required<T>`, `Readonly<T>`, `Pick<T, K>`, `Omit<T, K>`, `Record<K, V>`, `Exclude<T, U>`, `Extract<T, U>`, `ReturnType<T>`, `Parameters<T>`. O **satisfies operator** (TS 4.9) valida que um valor satisfaz um tipo sem widening — permite manter a inferência mais específica enquanto valida o tipo.

## Por Que Importa

TypeScript é a linguagem padrão de Angular, NestJS, Next.js e Deno. **Discriminated unions** com campos discriminantes permitem type narrowing seguro e exhaustiveness checking em switch — o compilador garante que todos os casos são tratados. Os **decorators** (experimentais, mas estabilizados no TC39 Stage 3) são usados extensivamente pelo Angular e NestJS para metadata e injeção de dependência. O `tsconfig.json` configura o compilador: target ES, módulos (ESM ou CommonJS), paths de import, configurações strict e geração de declaration files.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Tipos estruturais | Duck typing estático; objeto satisfaz tipo se tiver a estrutura — não requer declaração explícita |
| strict mode | Conjunto de verificações rigorosas; elimina any implícito e bugs de null/undefined |
| Utility types | Partial, Pick, Omit, Record, ReturnType etc.; transformações de tipos na biblioteca padrão |
| satisfies operator | Valida tipo sem widening; mantém inferência específica + garante compatibilidade com tipo |

## Conexões

```
TypeScript
├── relacionado com: [[Angular]]
├── fundamento de: [[Discord Bot Verificação]]
└── pressupõe: [[RxJS]]
```

## Notas de Estudo

> "TypeScript é JavaScript com um cinto de segurança. Não impede você de dirigir — apenas garante que, quando houver uma colisão, o impacto seja detectado em compile-time, não em produção."
> — Anders Hejlsberg, criador do TypeScript

## Links

← [[Index - Tecnologia]] | → [[Angular]] | → [[RxJS]]

---
*Backlinks automáticos*: Angular · RxJS · SCSS e Design Tokens · Discord Bot Verificação · Escravos de Maria - Frontend
