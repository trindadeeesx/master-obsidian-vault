---
titulo: "Java Records"
dominio: "Tecnologia"
tags:
  - tecnologia
  - java
  - backend
status: "🟢 Completo"
criado: "2024-08-15"
modificado: "2026-05-17"
---

# ⚙️ Java Records

## Visão Geral

Java Records são uma feature introduzida como preview no Java 14 e estabilizada no Java 16 via JEP 395, representando uma das mudanças mais bem-recebidas na linguagem nos últimos anos. O objetivo é resolver um problema histórico do Java: a necessidade de escrever quantidades enormes de código boilerplate para criar classes simples de armazenamento de dados — construtores, getters, `equals()`, `hashCode()` e `toString()` repetidos manualmente em dezenas de classes. A declaração `record Point(int x, int y) {}` gera automaticamente tudo isso em uma única linha.

Um Record declara seus componentes no **cabeçalho** e o compilador gera automaticamente: um **construtor canônico** que inicializa todos os campos; **accessors** (não getters no estilo JavaBeans — são métodos com o mesmo nome do campo: `point.x()` e `point.y()`); `equals()` e `hashCode()` baseados em **todos os componentes**; e `toString()` formatado como `Point[x=1, y=2]`. Todos os campos são implicitamente `final` — Records são **imutáveis por design**, o que os torna naturalmente thread-safe. A classe Record em si é `final` (não pode ser herdada) e implicitamente estende `java.lang.Record`.

Os **construtores compactos** permitem adicionar validação sem repetir a atribuição dos campos: `record Range(int lo, int hi) { Range { if (lo > hi) throw new IllegalArgumentException("lo > hi"); } }` — o corpo do construtor compacto executa antes da atribuição automática, permitindo validação limpa. Records podem ter **métodos adicionais**, implementar **interfaces**, conter **constantes estáticas** e ter **construtores alternativos** (que devem delegar ao canônico). A única limitação significativa: Records não podem ter campos de instância adicionais além dos declarados no cabeçalho, não podem ser abstratos e não podem estender outras classes.

## Por Que Importa

Records são ideais como **DTOs** em APIs REST: `record UserResponse(Long id, String name, String email) {}` é completamente funcional como resposta de endpoint com serialização Jackson automática. Como **Value Objects** no domínio (Money, Email, CPF) são perfeitos — imutabilidade é exatamente o que se quer. Para **dados de configuração** e **respostas de consultas projetadas**, são concisos e expressivos. A limitação para entidades JPA é real: Hibernate requer construtor sem argumentos e mutabilidade dos campos para o ciclo de vida gerenciado — para isso, continuam necessárias as classes tradicionais com `@Entity`.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Construtor compacto | Permite validação sem repetir atribuição; `record Range(int lo, int hi) { Range { ... } }` |
| Accessors vs. getters | Métodos nomeados como o campo (`x()`), não no estilo JavaBeans (`getX()`) |
| Records vs. entidades JPA | Records são ideais para DTOs e Value Objects; entidades precisam de mutabilidade e construtor vazio |
| Interoperabilidade Jackson | Funciona nativamente para serialização JSON; `@JsonIgnoreProperties` para customização |

## Conexões

```
Java Records
├── relacionado com: [[Validação com Bean Validation]]
├── fundamento de: [[DTOs]]
└── pressupõe: [[Spring Boot]]
```

## Notas de Estudo

> "Records não são apenas açúcar sintático — eles comunicam intenção. Quando você declara um Record, está dizendo: este é um agregado transparente de dados, imutável por natureza."
> — Brian Goetz, Java Language Architect, JEP 395

## Links

← [[Index - Tecnologia]] | → [[DTOs]] | → [[Spring Boot]]

---
*Backlinks automáticos*: DTOs · Spring Boot · Padrão Service · Escravos de Maria - Backend · StockSentry - Sistema de Estoque
