---
titulo: "Validação com Bean Validation"
dominio: "Tecnologia"
tags:
  - tecnologia
  - backend
  - java
status: "🟢 Completo"
criado: "2024-08-25"
modificado: "2026-05-17"
---

# ⚙️ Validação com Bean Validation

## Visão Geral

Jakarta Bean Validation (JSR-380, anteriormente JSR-349 e JSR-303) é a especificação Java para **validação declarativa de objetos** via anotações. Em vez de escrever blocos de código imperativo cheios de `if (field == null || field.isEmpty())`, o Bean Validation permite expressar restrições diretamente nos campos: `@NotBlank private String name`. O **Hibernate Validator** é a implementação de referência — incluída automaticamente ao adicionar `spring-boot-starter-validation`.

As **anotações built-in** cobrem a maioria dos casos de validação: `@NotNull` (valor não pode ser null — qualquer tipo), `@NotBlank` (String não pode ser null, vazia ou só espaços — a mais útil para Strings), `@NotEmpty` (String/coleção não pode ser null ou vazia, mas aceita espaços), `@Size(min=2, max=50)` (tamanho da String, array ou coleção), `@Email` (formato de email), `@Min(18)` e `@Max(120)` (valores numéricos), `@Positive` e `@PositiveOrZero`, `@Past` e `@Future` (datas), `@Pattern(regexp="^[A-Z]{2}\\d{5}$")` (regex personalizada), `@Digits(integer=3, fraction=2)` (formato numérico). A anotação `@Valid` em objetos aninhados ativa a validação em cascata — sem ela, os campos internos não são validados.

A **integração com Spring Boot** é automática: ao anotar um parâmetro de controller com `@Valid` ou `@Validated`, o Spring intercepta a requisição antes de chegar ao método, executa a validação do objeto e, se houver violações, lança `MethodArgumentNotValidException` — que retorna automaticamente HTTP 400 com os detalhes dos erros. O tratamento com `@ExceptionHandler` ou `@RestControllerAdvice` permite customizar o formato da resposta de erro. Para validação em serviços e repositórios (fora de controllers), usa-se `@Validated` na classe e as violações chegam como `ConstraintViolationException`.

## Por Que Importa

Os **validadores customizados** permitem criar qualquer regra de negócio como anotação reutilizável: define-se a anotação `@CPFValido` com `@Constraint(validatedBy = CPFValidator.class)` e implementa-se `ConstraintValidator<CPFValido, String>` com a lógica de validação no método `isValid()`. Os **grupos de validação** (`@Validated(CriacaoGroup.class)`) permitem ativar diferentes conjuntos de restrições em contextos diferentes — por exemplo, ao criar um usuário o email é obrigatório, ao atualizar parcialmente não. Combinados com **Java Records** como DTOs, o Bean Validation torna a camada de entrada limpa, segura e autodocumentada — a própria assinatura do objeto declara suas restrições.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| @NotNull vs. @NotBlank | @NotNull aceita strings vazias e de espaços; @NotBlank rejeita tudo que não tem conteúdo real |
| @Valid vs. @Validated | @Valid é padrão Jakarta; @Validated é Spring e suporta grupos de validação |
| Validador customizado | @Constraint + ConstraintValidator<A,T>; encapsula regra de negócio como anotação reutilizável |
| Grupos de validação | Diferentes conjuntos de regras por contexto (criar vs. atualizar); ativados com @Validated(Grupo.class) |

## Conexões

```
Validação com Bean Validation
├── relacionado com: [[Padrão Service]]
├── fundamento de: [[REST API]]
└── pressupõe: [[DTOs]]
```

## Notas de Estudo

> "Validação na camada de entrada não é opcional — é a primeira linha de defesa. Um dado inválido que penetra no domínio corrompe o estado do sistema. Valide cedo, valide explicitamente."
> — Hibernate Validator Reference Documentation

## Links

← [[Index - Tecnologia]] | → [[Spring Boot]] | → [[DTOs]]

---
*Backlinks automáticos*: Spring Boot · DTOs · Java Records · Padrão Service · REST API
