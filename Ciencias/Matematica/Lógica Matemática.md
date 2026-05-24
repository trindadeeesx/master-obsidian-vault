---
titulo: "Lógica Matemática"
dominio: "Ciencias"
tags:
  - ciencias
  - matemática
  - lógica
  - fundamentos
  - matematica
status: "🟢 Completo"
criado: "2024-06-05"
modificado: "2026-05-16"
---

# 🔬 Lógica Matemática

## Visão Geral

A Lógica Matemática é o estudo rigoroso das estruturas formais do raciocínio correto, dos limites do que pode ser provado e computado. Suas raízes estão em [[Aristóteles]] (silogística, ~350 a.C.), mas a matematização começou com Leibniz (sonho de uma *characteristica universalis*, ~1680) e avançou decisivamente com George Boole (*The Laws of Thought*, 1854), que algebrizou a lógica proposicional. Gottlob Frege (*Begriffsschrift*, 1879) criou a lógica de predicados de primeira ordem — quantificadores ∀ (para todo) e ∃ (existe) — permitindo formalizar a matemática. Bertrand Russell e Alfred North Whitehead tentaram em *Principia Mathematica* (1910–1913) deduzir toda a matemática a partir de axiomas lógicos.

O golpe definitivo veio de Kurt Gödel em 1931: os **teoremas da incompletude**. O **Primeiro Teorema** afirma que em qualquer sistema formal consistente capaz de expressar a aritmética elementar existe uma sentença G que é verdadeira mas não demonstrável dentro do sistema. O **Segundo Teorema** afirma que tal sistema não pode demonstrar sua própria consistência. Isso destruiu o programa de Hilbert de fundamentar toda a matemática em um conjunto completo e consistente de axiomas. Em paralelo, Alfred Tarski (1933) distinguiu objeto-linguagem de metalinguagem e demonstrou que a noção de verdade não pode ser definida dentro da linguagem de um sistema suficientemente expressivo — o **teorema da indefinibilidade da verdade**.

A computabilidade foi formalizada por Alan Turing (1936) com as **máquinas de Turing** e pela lambda-calculus de Church: o **problema da parada** (halting problem) é indecidível — nenhum algoritmo pode determinar, para todo programa arbitrário, se ele termina ou não. Isso liga lógica, computação e os limites do que pode ser calculado mecanicamente. A teoria dos modelos e a teoria das provas completam os quatro pilares da lógica matemática contemporânea.

## Por Que Importa

A lógica matemática é a espinha dorsal da ciência da computação: linguagens de programação, compiladores, verificação formal de software, banco de dados ([[PostgreSQL]] usa álgebra relacional e lógica de predicados) e inteligência artificial (prolog, SAT solvers) têm fundamentos em lógica formal. Filosoficamente, os teoremas de Gödel têm enorme ressonância: alguns (como Penrose) argumentam que a incompletude prova que a mente humana é não-algorítmica; outros contestam essa inferência. A conexão com o [[Princípio de Não-Contradição]] de [[Aristóteles]] é direta: a consistência (ausência de contradição) é pressuposto de todo sistema formal.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Lógica proposicional | Proposições atômicas conectadas por ∧, ∨, ¬, →, ↔; decidível (tabelas-verdade) |
| Lógica de predicados (1ª ordem) | Quantificadores ∀, ∃ sobre domínio; teorema de completude de Gödel (1930): todo válido é demonstrável |
| Completude vs. decidibilidade | Completude: todo verdadeiro é demonstrável; decidibilidade: algoritmo decide verdade de qualquer fórmula |
| 1º Teorema de Gödel | Todo sistema formal consistente capaz de expressar aritmética é incompleto |
| 2º Teorema de Gödel | Sistema consistente não pode demonstrar sua própria consistência internamente |
| Problema da parada (Turing) | Não existe algoritmo que decida, para todo par (programa, entrada), se o programa para |

## Conexões

```
Lógica Matemática
├── relacionado com: [[Teoria dos Conjuntos]]
├── relacionado com: [[Álgebra Linear]]
├── fundamento de: [[Mecânica Clássica]]
├── fundamento de: [[Cálculo Diferencial]]
└── pressupõe: [[Princípio de Não-Contradição]]
```

## Notas de Estudo

> "Nas matemáticas, não existem ignorabimus."
> — David Hilbert, discurso de Königsberg, 1930 — irônico: Gödel apresentou sua incompletude no mesmo congresso

## Links

← [[Index - Ciencias]] | → [[Teoria dos Conjuntos]] | → [[Álgebra Linear]]

---
*Backlinks automáticos*: Teoria dos Conjuntos · Álgebra Linear · Cálculo Diferencial · Estatística e Probabilidade · Mecânica Clássica
