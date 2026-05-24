---
titulo: "Angular"
dominio: "Tecnologia"
tags:
  - tecnologia
  - frontend
  - typescript
status: "🟢 Completo"
criado: "2024-02-20"
modificado: "2026-05-17"
---

# ⚙️ Angular

## Visão Geral

Angular é um framework de desenvolvimento de **Single Page Applications (SPAs)** mantido pelo Google, construído inteiramente em TypeScript. Diferente de bibliotecas como React (que resolvem apenas a camada de view), Angular é um framework opinado e completo que cobre roteamento, formulários, comunicação HTTP, injeção de dependência, testes e animações — tudo integrado e versionado conjuntamente. Essa completude reduz decisões de arquitetura e garante consistência em times grandes.

A **arquitetura em componentes** é o paradigma central: cada componente encapsula um template HTML, lógica TypeScript e estilos CSS/SCSS. O encapsulamento de estilos (`ViewEncapsulation.Emulated` por padrão) evita vazamentos de CSS entre componentes. O Angular 14 introduziu **Standalone Components** — componentes que não precisam ser declarados em NgModules, simplificando a estrutura e sendo hoje a abordagem recomendada. Os **Serviços** são classes injetáveis (`@Injectable`) que encapsulam lógica de negócio e comunicação HTTP; a **injeção de dependência hierárquica** do Angular é um dos sistemas de DI mais sofisticados em frameworks frontend.

O **Roteamento** com `RouterModule` gerencia a navegação SPA, com suporte a lazy loading de módulos/componentes (reduz o bundle inicial), guards de rotas (`CanActivate`, `CanDeactivate`) e resolvers para pré-carregar dados. Os **Formulários** têm duas abordagens: Template-driven (simples, baseado em `NgModel`, bom para formulários simples) e Reactive Forms (baseado em `FormControl`/`FormGroup`/`FormBuilder`, preferido para formulários complexos por ser mais testável e previsível). O **HttpClient** com interceptors permite adicionar headers de autenticação, logging e tratamento de erros de forma centralizada.

## Por Que Importa

O sistema de **Change Detection** do Angular, baseado em Zone.js, detecta automaticamente qualquer mudança assíncrona (setTimeout, Promise, evento DOM) e atualiza a view. O Angular 17+ introduziu **Signals** como primitivo reativo mais granular e performático que Zone.js — permite `OnPush` change detection de forma automática sem boilerplate. O **Angular CLI** (`ng new`, `ng generate`, `ng build`, `ng test`) padroniza a geração de código, build com bundling otimizado (esbuild no Angular 17+) e execução de testes. A integração com **RxJS** é profunda — Observables são o modelo de dados assíncronos em todo o framework.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Standalone Components | Componentes sem NgModule (Angular 14+); abordagem recomendada atualmente |
| Reactive Forms | FormControl/FormGroup; tipado, testável, ideal para formulários complexos com validação |
| Signals (Angular 17+) | Primitivo reativo alternativo ao Zone.js; change detection granular e performática |
| Lazy Loading | Carrega módulos/componentes sob demanda; reduz bundle inicial e melhora TTI |

## Conexões

```
Angular
├── relacionado com: [[RxJS]]
├── fundamento de: [[Escravos de Maria - Frontend]]
└── pressupõe: [[TypeScript]]
```

## Notas de Estudo

> "Angular não é apenas um framework — é uma plataforma. A diferença é que uma plataforma define não só o que você pode fazer, mas como você deve pensar sobre o problema."
> — Igor Minar, co-criador do AngularJS

## Links

← [[Index - Tecnologia]] | → [[TypeScript]] | → [[RxJS]]

---
*Backlinks automáticos*: TypeScript · RxJS · SCSS e Design Tokens · Escravos de Maria - Frontend · StockSentry - Sistema de Estoque
