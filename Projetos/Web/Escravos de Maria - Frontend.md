---
titulo: "Escravos de Maria - Frontend"
dominio: "Projetos"
tags:
  - em-andamento
  - angular
  - frontend
  - proj-web
status: "🟡 Em Andamento"
criado: "2024-11-05"
modificado: "2026-05-17"
---

# 🎨 Escravos de Maria - Frontend

## Visão Geral

Interface web para a Associação de Escravos de Maria, desenvolvida em [[Angular]] 17 para consumir a API REST do [[Escravos de Maria - Backend]]. O frontend é uma SPA (Single Page Application) responsiva que serve dois públicos distintos: membros comuns (área pessoal, intenções de oração, eventos) e coordenadores/admins (gestão de membros, aprovações, relatórios). O design prioriza simplicidade e acessibilidade — parte dos usuários tem pouca familiaridade com tecnologia.

A arquitetura Angular segue o modelo modular com lazy loading por feature: o módulo de autenticação, o módulo de membros, o módulo de eventos e o módulo administrativo são carregados sob demanda para reduzir o bundle inicial. O gerenciamento de estado usa serviços [[RxJS]] com BehaviorSubjects para estado local dos componentes e chamadas HTTP via HttpClient com interceptors para injeção automática do JWT nos headers. A estilização usa [[SCSS e Design Tokens]] com um sistema de tokens para cores, tipografia e espaçamento, garantindo consistência visual sem dependência de frameworks CSS externos.

Os principais componentes incluem: formulário de inscrição de novos membros (com stepper multi-etapas), painel de intenções de oração (lista com paginação e filtros), calendário de eventos (integrado com fullcalendar), dashboard administrativo com gráficos (via Chart.js) e tabela de membros com pesquisa e filtros avançados. O fluxo de autenticação usa [[OAuth2]] para login social (Google) além do login local, com o backend gerenciando a integração OAuth.

## Por Que Importa

Este projeto é a aplicação prática mais completa do ecossistema Angular moderno: standalone components do Angular 17, signals para reatividade, lazy loading, interceptors HTTP, formulários reativos com validação complexa e SCSS com design tokens. Serve como referência de como estruturar um frontend Angular de médio porte com boa organização de código, performance e manutenibilidade. A integração com o backend via JWT demonstra o ciclo completo full-stack Java + Angular.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Standalone Components | Angular 17 sem NgModules obrigatórios; componentes auto-contidos com suas dependências declaradas explicitamente |
| Lazy Loading por Feature | Cada módulo de feature é um chunk separado; carregado só quando o usuário navega para aquela rota; reduz bundle inicial |
| JWT Interceptor | HttpInterceptor que adiciona o Authorization header em todas as requisições autenticadas; refresh automático do token se expirado |
| Design Tokens SCSS | Variáveis CSS customizadas para cores, fontes e espaçamentos; um único ponto de mudança para todo o design system |
| Formulários Reativos | ReactiveFormsModule com FormGroup, FormControl e Validators customizados; validação síncrona e assíncrona (verifica email único via API) |

## Conexões

```
Escravos de Maria - Frontend
├── framework: [[Angular]]
├── linguagem: [[TypeScript]]
├── reatividade: [[RxJS]]
├── estilo: [[SCSS e Design Tokens]]
├── autenticação: [[OAuth2]]
└── consome: [[Escravos de Maria - Backend]]
```

## Notas de Estudo

> "UX não é sobre como as coisas parecem — é sobre como as coisas funcionam." — Steve Jobs (paráfrase)

## Links

← [[Index - Projetos]] | → [[Angular]] | → [[Escravos de Maria - Backend]]

---
*Backlinks automáticos*: Angular · TypeScript · RxJS · SCSS e Design Tokens · OAuth2 · Escravos de Maria - Backend
