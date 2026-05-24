---
titulo: "Estatística e Probabilidade"
dominio: "Ciencias"
tags:
  - ciencias
  - matemática
  - probabilidade
  - dados
  - matematica
status: "🟢 Completo"
criado: "2024-05-20"
modificado: "2026-05-16"
---

# 🔬 Estatística e Probabilidade

## Visão Geral

A Estatística e a Probabilidade formam o arcabouço matemático para quantificar e raciocinar sobre a incerteza. A teoria da probabilidade foi formalizada a partir de correspondência entre Pascal e Fermat (1654) sobre jogos de azar, e rigorosamente axiomatizada por Andrei Kolmogorov em 1933: **axiomas de Kolmogorov** definem probabilidade como uma medida P sobre um espaço amostral satisfazendo P(Ω) = 1, P(A) ≥ 0, e aditividade contável. As principais distribuições incluem: **normal** (N(μ,σ²), curva em sino, prevalente pelo Teorema Central do Limite), **binomial** (contagem de sucessos em n tentativas), **Poisson** (eventos raros em intervalos), **exponencial** (tempo entre eventos).

O **Teorema de Bayes** (1763) é o resultado mais fundamental da inferência probabilística: **P(H|E) = P(E|H) · P(H) / P(E)** — a probabilidade posterior da hipótese H dado a evidência E é proporcional à verossimilhança P(E|H) vezes a probabilidade a priori P(H). Esse resultado divide a estatística em duas escolas: a **frequentista** (Neyman, Pearson, Fisher), que trata probabilidade como frequência limite em experimentos repetíveis e não atribui probabilidade a hipóteses, e a **bayesiana** (Jeffreys, de Finetti, Jaynes), que trata probabilidade como grau de crença e atualiza crenças com evidências via Bayes.

A **estatística inferencial** busca tirar conclusões sobre populações a partir de amostras. Os **testes de hipóteses** de Fisher (valor-p) e Neyman-Pearson (erro tipo I e tipo II) tornaram-se o padrão na ciência experimental — embora sejam hoje amplamente criticados (crise de replicabilidade). A **regressão linear** modela relações entre variáveis: y = β₀ + β₁x₁ + ... + ε; a regressão logística estende o modelo para variáveis binárias (0/1), sendo o workhorse da classificação em inteligência artificial.

## Por Que Importa

A estatística é a linguagem da ciência empírica moderna. Ensaios clínicos randomizados (ECRs) usam estatística para determinar a eficácia de medicamentos. A física de partículas exige 5σ (1 em ~3,5 milhões de chance de falso positivo) para declarar uma descoberta — o bóson de Higgs foi anunciado com 5σ em 2012. Na [[Genética]], o teste qui-quadrado de Mendel e a análise de variância (ANOVA) são ferramentas básicas. Em [[Neurociência]], GLMs (modelos lineares generalizados) modelam disparos neuronais. A teoria bayesiana tem conexões filosóficas com questões de evidência e crença racional discutidas em [[Lógica Matemática]] e nas epistemologias de [[Kant]] e [[Descartes]].

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Probabilidade frequentista | Limite da frequência relativa em experimentos repetidos; não se aplica a eventos únicos |
| Probabilidade bayesiana | Grau de crença racional; atualizada via P(H|E) ∝ P(E|H)·P(H) |
| Valor-p | Prob. de obter dados ao menos tão extremos se H₀ for verdadeira; não é prob. de H₀ ser falsa |
| Intervalo de confiança | Procedimento que, repetido 95% das vezes, captura o parâmetro verdadeiro (não é prob. de conter!) |
| Teorema Central do Limite | Soma de n iid variáveis converge para normal quando n→∞; justifica ubiquidade da distribuição normal |
| Correlação vs. causalidade | r de Pearson mede associação linear; causalidade requer delineamento experimental adequado |

## Conexões

```
Estatística e Probabilidade
├── relacionado com: [[Álgebra Linear]]
├── relacionado com: [[Cálculo Diferencial]]
├── relacionado com: [[Lógica Matemática]]
├── fundamento de: [[Genética]]
└── fundamento de: [[Neurociência]]
```

## Notas de Estudo

> "Todos os modelos estão errados, mas alguns são úteis."
> — George Box, *Empirical Model-Building and Response Surfaces*, 1987

## Links

← [[Index - Ciencias]] | → [[Álgebra Linear]] | → [[Lógica Matemática]]

---
*Backlinks automáticos*: Álgebra Linear · Cálculo Diferencial · Lógica Matemática · Genética · Neurociência
