---
titulo: "RxJS"
dominio: "Tecnologia"
tags:
  - tecnologia
  - frontend
  - reativo
status: "🟢 Completo"
criado: "2024-10-05"
modificado: "2026-05-17"
---

# ⚙️ RxJS

## Visão Geral

RxJS (Reactive Extensions for JavaScript) é uma biblioteca de **programação reativa** para JavaScript e TypeScript baseada no padrão Observer (Gang of Four) e no conceito de programação funcional reativa (FRP). O paradigma central é tratar fluxos de dados assíncronos — sejam eventos DOM, requisições HTTP, timers ou mensagens WebSocket — como **sequências de valores ao longo do tempo**, que podem ser transformadas, combinadas e filtradas de forma declarativa.

O **Observable** é a unidade fundamental: um produtor lazy de uma sequência de zero ou mais valores ao longo do tempo. "Lazy" significa que nada acontece até que haja um assinante — diferente de Promises que executam imediatamente. O **Observer** é o consumidor, com três callbacks: `next(value)` para valores normais, `error(err)` para erros terminais e `complete()` para sinalizar fim da sequência. A **Subscription** é o resultado de chamar `subscribe()` — deve ser descartada com `unsubscribe()` para evitar memory leaks.

Os **Subjects** são a ponte entre o mundo imperativo e o reativo: são simultaneamente Observable e Observer. O `BehaviorSubject` armazena o último valor emitido e o emite imediatamente para novos assinantes — ideal para estado; o `ReplaySubject(n)` reenvia os últimos N valores; o `AsyncSubject` emite apenas o último valor ao completar. Os **operadores** são funções puras que retornam novos Observables e são compostos via `pipe()`: operadores de **transformação** como `map` (transforma cada valor), `switchMap` (cancela o Observable anterior quando um novo valor chega — ideal para requisições canceláveis como autocomplete), `mergeMap` (processa em paralelo — sem cancelamento), `concatMap` (processa em sequência — mantém ordem), `exhaustMap` (ignora novos valores enquanto o atual processa — previne múltiplos submits); operadores de **filtragem** como `filter`, `take(n)`, `debounceTime(300)` (aguarda 300ms de silêncio — busca ao digitar), `distinctUntilChanged` (ignora emissões iguais consecutivas), `throttleTime`.

## Por Que Importa

A distinção entre **cold e hot Observables** é fundamental: Observables cold criam um novo produtor para cada assinante (como Promises — cada subscribe faz uma nova requisição HTTP); Observables hot compartilham o mesmo produtor entre todos os assinantes (eventos DOM, Subjects, `fromEvent`). O operador `share()` converte cold em hot. No Angular, o **AsyncPipe** (`| async` no template) subscreve automaticamente ao Observable e cancela a subscrição quando o componente é destruído — elimina a necessidade de gerenciar Subscriptions manualmente e evita memory leaks. Para gerenciar Subscriptions em componentes, o padrão `takeUntil(this.destroy$)` é o mais limpo.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| switchMap vs. mergeMap | switchMap cancela o anterior (cancelável — autocomplete, busca); mergeMap processa em paralelo |
| concatMap vs. exhaustMap | concatMap sequencia requisições; exhaustMap ignora novas enquanto processa (submit único) |
| BehaviorSubject | Guarda e emite o último valor; ideal para estado compartilhado entre componentes |
| AsyncPipe | Subscreve e cancela automaticamente no template Angular; elimina risco de memory leak |

## Conexões

```
RxJS
├── relacionado com: [[Angular]]
├── fundamento de: [[Escravos de Maria - Frontend]]
└── pressupõe: [[TypeScript]]
```

## Notas de Estudo

> "RxJS é como trabalhar com Arrays, mas ao longo do tempo e de forma assíncrona. Se você entende map, filter e reduce em Arrays, você já entende metade do RxJS."
> — André Staltz, criador do Cycle.js

## Links

← [[Index - Tecnologia]] | → [[Angular]] | → [[TypeScript]]

---
*Backlinks automáticos*: Angular · TypeScript · WebSockets · Escravos de Maria - Frontend · StockSentry - Sistema de Estoque
