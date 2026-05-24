---
titulo: "SCSS e Design Tokens"
dominio: "Tecnologia"
tags:
  - tecnologia
  - frontend
  - css
status: "🟢 Completo"
criado: "2024-10-15"
modificado: "2026-05-17"
---

# ⚙️ SCSS e Design Tokens

## Visão Geral

SCSS (Sassy CSS) é o preprocessador CSS mais popular, adicionando ao CSS puro funcionalidades de linguagem de programação que tornam o código de estilos mais maintainable, reutilizável e organizado em larga escala. A sintaxe SCSS é um superset do CSS — todo CSS válido é SCSS válido. As **variáveis SCSS** (`$primary-color: #3498db`) centralizam valores que se repetem; o **nesting** permite expressar a hierarquia visual diretamente na estrutura do código, refletindo o HTML; os **mixins** (`@mixin flex-center { display: flex; justify-content: center; ... }`) são blocos de estilos reutilizáveis com parâmetros, equivalentes a funções; o `@extend` cria herança de seletores; as **funções nativas** `darken()`, `lighten()`, `mix()`, `rgba()` permitem manipulação programática de cores; os **partials** (`_variables.scss`, `_mixins.scss`) com `@use` e `@forward` (SCSS moderno, substituindo o legado `@import`) organizam o código em módulos.

Os **Design Tokens** elevam o conceito de variáveis para um nível arquitetural mais sofisticado. Um token é a menor unidade de uma decisão de design — não apenas um valor, mas um valor com **significado semântico**. A hierarquia padrão tem três camadas: **Global tokens** (valores brutos: `$color-blue-500: #3b82f6`, `$spacing-4: 16px`); **Alias tokens** (significado semântico: `$color-primary: $color-blue-500`, `$space-component-padding: $spacing-4`); **Component tokens** (escopo de componente: `$button-background: $color-primary`, `$button-padding: $space-component-padding`). Essa hierarquia permite trocar um tema inteiro alterando apenas os alias tokens — o componente não precisa mudar.

A implementação com **CSS Custom Properties** (`--color-primary: #3b82f6`, `var(--color-primary)`) é complementar ao SCSS e adiciona uma capacidade única: alteração em **runtime** sem recompilação. Isso possibilita dark mode com uma única classe no `body`, temas por tenant em aplicações multi-tenant e personalização dinâmica. O SCSS compila para CSS com valores fixos (build time); CSS Custom Properties mudam em runtime via JavaScript. Ferramentas como **Style Dictionary** (Amazon) transformam tokens em JSON em SCSS variables, CSS Custom Properties, iOS/Android constants — uma única fonte de verdade para múltiplas plataformas.

## Por Que Importa

No Angular, cada componente recebe seus estilos via `styleUrls` com `ViewEncapsulation.Emulated` (padrão) — o Angular adiciona atributos únicos para escopo, evitando colisão de seletores. Estilos globais ficam em `angular.json` no array `styles`. Um sistema de design robusto com SCSS + Design Tokens elimina inconsistências visuais, acelera o desenvolvimento e torna o theming possível sem duplicação de código.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| SCSS variables vs. CSS Custom Properties | SCSS: compile-time, sem runtime; CSS Custom Properties: runtime, alteráveis via JS |
| Mixins vs. Extend | Mixins são funções com parâmetros (geram código duplicado); Extend compartilha seletores |
| Design Tokens hierarquia | Global → Alias → Component; permite theming ao alterar apenas a camada de Alias |
| Style Dictionary | Transforma tokens JSON em SCSS, CSS vars, iOS e Android; uma fonte de verdade multi-plataforma |

## Conexões

```
SCSS e Design Tokens
├── relacionado com: [[Angular]]
├── fundamento de: [[Escravos de Maria - Frontend]]
└── pressupõe: [[TypeScript]]
```

## Notas de Estudo

> "Design tokens são os átomos de um sistema de design. Com eles, você não gerencia pixels e cores — você gerencia decisões de design como entidades nomeadas e auditáveis."
> — Nathan Curtis, *Tokens in Design Systems*

## Links

← [[Index - Tecnologia]] | → [[Angular]] | → [[TypeScript]]

---
*Backlinks automáticos*: Angular · TypeScript · RxJS · Escravos de Maria - Frontend · StockSentry - Sistema de Estoque
