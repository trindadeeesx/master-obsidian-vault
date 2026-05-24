---
titulo: "Cálculo Diferencial"
dominio: "Ciencias"
tags:
  - ciencias
  - matemática
  - análise
  - derivada
  - matematica
status: "🟢 Completo"
criado: "2024-04-20"
modificado: "2026-05-16"
---

# 🔬 Cálculo Diferencial

## Visão Geral

O Cálculo Diferencial é o ramo da matemática que estuda taxas de variação e tangentes a curvas, sendo a ferramenta quantitativa mais poderosa da física e da engenharia. Foi desenvolvido independentemente por [[Isaac Newton]] (método das fluxões, ~1666, publicado em 1693) e por [[Leibniz]] (notação moderna dy/dx, publicado em 1684). A disputa de prioridade entre eles foi uma das mais acirradas da história da matemática, mas hoje reconhece-se a criação independente e simultânea. A notação de Leibniz — infinitamente mais prática — é a que usamos hoje.

O conceito fundamental é o **limite**: a derivada de f(x) no ponto x é definida como **f'(x) = lim_{h→0} [f(x+h) − f(x)] / h**, ou seja, a taxa de variação instantânea da função. Geometricamente, é o coeficiente angular da reta tangente. As regras operacionais permitem calcular derivadas de funções elementares sem o processo limite a cada vez: regra da potência, regra do produto, regra do quociente e regra da cadeia. O **Teorema Fundamental do Cálculo** (Newton-Leibniz) conecta derivação e integração: a integral definida **∫_a^b f(x)dx = F(b) − F(a)**, onde F'= f, reduz a integração ao cálculo de antiderivadas.

O cálculo foi rigorosamente fundamentado por Cauchy e Weierstrass no século XIX, substituindo os "infinitésimos" intuitivos de Newton e Leibniz pela definição épsilon-delta de limite. As **séries de Taylor** (Brook Taylor, 1715) expressam funções analíticas como somas infinitas de potências: **f(x) = Σ f^(n)(a)/n! · (x−a)^n** — uma ferramenta fundamental em física para aproximações locais. As **equações diferenciais ordinárias** (EDOs) — equações envolvendo funções e suas derivadas — descrevem a [[Mecânica Clássica]] (F = ma é uma EDO), o crescimento populacional, circuitos elétricos e praticamente toda a física.

## Por Que Importa

O cálculo é a linguagem universal das ciências exatas. A [[Mecânica Clássica]] de Newton é escrita em equações diferenciais; as equações de Maxwell do [[Eletromagnetismo]] são EDPs (equações diferenciais parciais); a equação de Schrödinger da [[Mecânica Quântica]] é uma EDP; a [[Relatividade Geral]] usa cálculo tensorial. Em economia, otimização de funções de utilidade e custo; em biologia, modelos de crescimento e epidemiologia; em [[Estatística e Probabilidade]], funções de densidade e distribuição. O cálculo também é o ponto de partida filosófico para discussões sobre o contínuo e o infinito, temas centrais em [[Teoria dos Conjuntos]] e em [[Leibniz]].

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Derivada | Taxa de variação instantânea; f'(x) = lim_{h→0}[f(x+h)−f(x)]/h; inclina da reta tangente |
| Integral definida | Área sob a curva; Σ de infinitas fatias infinitesimais; ∫_a^b f dx = F(b)−F(a) |
| Teorema Fundamental | Derivação e integração são operações inversas; conecta os dois ramos do cálculo |
| Regra da cadeia | d/dx[f(g(x))] = f'(g(x))·g'(x); essencial para composição de funções |
| Série de Taylor | Aproximação polinomial local de qualquer função analítica; e^x = Σ x^n/n! |
| EDP (equação diferencial parcial) | Envolve derivadas parciais; descreve fenômenos com múltiplas variáveis independentes (campo, onda, calor) |

## Conexões

```
Cálculo Diferencial
├── relacionado com: [[Álgebra Linear]]
├── relacionado com: [[Lógica Matemática]]
├── fundamento de: [[Mecânica Clássica]]
├── fundamento de: [[Eletromagnetismo]]
└── fundamento de: [[Estatística e Probabilidade]]
```

## Notas de Estudo

> "A natureza não faz saltos."
> — Gottfried Wilhelm [[Leibniz]], *Nouveaux Essais*, 1704 — princípio que motivou o cálculo dos contínuos

## Links

← [[Index - Ciencias]] | → [[Álgebra Linear]] | → [[Mecânica Clássica]]

---
*Backlinks automáticos*: Mecânica Clássica · Eletromagnetismo · Mecânica Quântica · Relatividade Geral · Estatística e Probabilidade
