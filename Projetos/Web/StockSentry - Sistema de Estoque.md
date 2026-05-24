---
titulo: "StockSentry - Sistema de Estoque"
dominio: "Projetos"
tags:
  - concluído
  - spring-boot
  - gestão
  - proj-web
status: "🟢 Completo"
criado: "2024-09-13"
modificado: "2026-05-17"
---

# 📦 StockSentry - Sistema de Estoque

## Visão Geral

StockSentry é um sistema de controle de estoque com alertas inteligentes, desenvolvido como projeto completo de backend Java com interface web server-side. O problema que resolve é clássico em pequenos negócios: estoque desatualizado, falta de alertas quando produtos chegam ao mínimo, ausência de relatórios e movimentações não registradas. O sistema foi construído com foco em simplicidade operacional — não requer treinamento extensivo — e confiabilidade.

O backend é construído em Java com [[Spring Boot]] e arquitetura MVC tradicional com views server-side renderizadas por Thymeleaf (sem SPA separada). O banco de dados é [[PostgreSQL]] com migrações gerenciadas pelo [[Flyway Migrations]]. A camada de domínio segue o [[Padrão Repository]] com Spring Data JPA; validação de entradas via [[Validação com Bean Validation]]; transferência de dados entre camadas via [[DTOs]]. O deploy é feito com Docker Compose (aplicação + banco + Nginx reverso), com pipeline básico de CI que executa os testes antes de qualquer deploy.

As funcionalidades implementadas incluem: cadastro de produtos com unidade de medida, preço de custo e estoque mínimo; registro de movimentações de entrada (compras/recebimentos) e saída (vendas/consumo/ajustes); alertas automáticos por email quando o estoque de qualquer produto cai abaixo do mínimo configurado (via Spring Mail com templates HTML); relatório de movimentações em PDF (via JasperReports) por período; e dashboard com gráficos de produtos com estoque crítico, movimentações recentes e produtos mais movimentados.

## Por Que Importa

StockSentry é o projeto que demonstra domínio do ciclo completo de desenvolvimento Java empresarial: modelagem de domínio, camadas bem definidas, validação robusta, migrações de banco versionadas, relatórios, notificações e deploy containerizado. O processo de construí-lo consolidou padrões que se repetem em qualquer sistema de gestão — CRUD com validação, auditoria de operações, alertas baseados em regras e geração de relatórios. É o "CRUD que ensina tudo" executado com qualidade de produção.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Alertas Inteligentes | Verificação automática (scheduled task via @Scheduled) a cada hora; email disparado ao stakeholder relevante quando estoque mínimo é atingido |
| Thymeleaf Server-Side | Sem SPA separada: o Spring MVC renderiza HTML no servidor com Thymeleaf; simplicidade de deploy e menos complexidade de autenticação |
| Auditoria de Movimentações | Toda movimentação registra usuário, timestamp, tipo (entrada/saída), quantidade e motivo; rastreabilidade completa do estoque |
| Relatórios em PDF | JasperReports gera relatórios de movimentações por período, produto ou usuário; exportação em PDF diretamente do browser |
| Docker Compose | Três serviços orquestrados: postgres, app (Spring Boot), nginx (proxy reverso); arquivo compose.yml versionado no git |

## Conexões

```
StockSentry - Sistema de Estoque
├── framework: [[Spring Boot]]
├── banco de dados: [[PostgreSQL]]
├── migrações: [[Flyway Migrations]]
├── padrões: [[Padrão Repository]] · [[DTOs]]
└── validação: [[Validação com Bean Validation]]
```

## Notas de Estudo

> "Software que resolve um problema real vale mais que qualquer arquitetura elegante sem propósito."

## Links

← [[Index - Projetos]] | → [[Spring Boot]] | → [[PostgreSQL]]

---
*Backlinks automáticos*: Spring Boot · PostgreSQL · Flyway Migrations · Padrão Repository · DTOs · Validação com Bean Validation
