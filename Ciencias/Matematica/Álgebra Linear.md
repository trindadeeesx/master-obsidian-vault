---
titulo: "Álgebra Linear"
dominio: "Ciencias"
tags:
  - ciencias
  - matemática
  - vetores
  - matrizes
  - matematica
status: "🟢 Completo"
criado: "2024-05-05"
modificado: "2026-05-16"
---

# 🔬 Álgebra Linear

## Visão Geral

A Álgebra Linear é o ramo da matemática que estuda **espaços vetoriais**, **transformações lineares** e sistemas de equações lineares. É, ao lado do [[Cálculo Diferencial]], a ferramenta matemática mais universalmente aplicada nas ciências. Suas raízes históricas incluem os trabalhos de Leibniz sobre determinantes (1693), Gauss sobre eliminação sistemática (séc. XIX), Cayley sobre matrizes (1858) e Peano na axiomatização dos espaços vetoriais (1888). O desenvolvimento moderno da teoria espectral foi impulsionado fortemente pela [[Mecânica Quântica]], que descobriu que observáveis físicos são operadores lineares e estados são vetores em espaços de Hilbert.

O objeto central é o **espaço vetorial**: um conjunto com operações de soma e multiplicação por escalar satisfazendo oito axiomas. Uma **base** é um conjunto mínimo de vetores que gera o espaço — a **dimensão** é o número de vetores da base. A **transformação linear** T preserva a estrutura vetorial: T(αu + βv) = αT(u) + βT(v). Toda transformação linear entre espaços de dimensão finita pode ser representada por uma **matriz**, e a composição de transformações corresponde à multiplicação matricial.

Os **sistemas de equações lineares** Ax = b são resolvidos pela **eliminação gaussiana** (redução escalonada), que determina unicidade, ausência ou infinidade de soluções com base no posto da matriz. Os **autovalores** λ e **autovetores** v satisfazem Av = λv — eles revelam as direções que a transformação não rotaciona, apenas escala. A **decomposição espectral** (A = QΛQ⁻¹ para matrizes simétricas) e a **SVD** (Singular Value Decomposition: A = UΣVᵀ) são as ferramentas mais poderosas da álgebra linear aplicada, fundamentais em compressão de dados, aprendizado de máquina e estatística multivariada.

## Por Que Importa

A álgebra linear é o substrato matemático de áreas absolutamente centrais: redes neurais artificiais são composições de transformações lineares com não-linearidades; a **análise de componentes principais (PCA)** usa autovalores para redução de dimensionalidade; a computação gráfica utiliza matrizes 4×4 para rotações, translações e projeções 3D→2D; a [[Mecânica Quântica]] formula estados como vetores em espaços de Hilbert e observáveis como operadores hermitianos. Em [[Estatística e Probabilidade]], regressão linear múltipla, análise de variância e modelos lineares generalizados são inteiramente construídos sobre álgebra matricial. O banco de dados relacional [[PostgreSQL]] usa álgebra relacional — um parente próximo.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Espaço vetorial | Conjunto com adição e multiplicação escalar satisfazendo 8 axiomas; generaliza ℝⁿ |
| Posto (rank) | Número de colunas (ou linhas) linearmente independentes de uma matriz; determina soluções de Ax = b |
| Autovalor / Autovetor | Av = λv; direções invariantes sob a transformação; λ é o fator de escala |
| Ortogonalidade | Vetores com produto interno zero; bases ortonormais simplificam cálculos enormemente |
| SVD | A = UΣVᵀ; decomposição universal de qualquer matriz; σ_i são os valores singulares |
| Determinante | Escalar det(A) que mede o fator de escala de volume da transformação; det = 0 ↔ não invertível |

## Conexões

```
Álgebra Linear
├── relacionado com: [[Cálculo Diferencial]]
├── relacionado com: [[Estatística e Probabilidade]]
├── fundamento de: [[Mecânica Quântica]]
├── fundamento de: [[Lógica Matemática]]
└── pressupõe: [[Teoria dos Conjuntos]]
```

## Notas de Estudo

> "A álgebra linear é a matemática do século XX, assim como o cálculo foi a do século XIX."
> — Gilbert Strang, *Introduction to Linear Algebra*, MIT OpenCourseWare

## Links

← [[Index - Ciencias]] | → [[Cálculo Diferencial]] | → [[Mecânica Quântica]]

---
*Backlinks automáticos*: Mecânica Quântica · Cálculo Diferencial · Estatística e Probabilidade · Lógica Matemática · Teoria dos Conjuntos
