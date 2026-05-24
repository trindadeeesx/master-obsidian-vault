---
titulo: "Escravos de Maria - Backend"
dominio: "Projetos"
tags:
  - em-andamento
  - spring-boot
  - api
  - proj-web
status: "🟡 Em Andamento"
criado: "2025-05-13"
modificado: "2026-05-17"
---

# ⚙️ Escravos de Maria - Backend

## Visão Geral

API REST para a Associação de Escravos de Maria — associação católica de espiritualidade mariana que necessita de sistema para gerenciar seus membros, intenções de oração partilhadas, retiros espirituais e eventos da associação. O projeto surgiu da necessidade real de digitalizar processos que eram feitos por planilhas e grupos de WhatsApp, com perda de informação e dificuldade de gestão.

A arquitetura segue o modelo clássico de camadas do [[Spring Boot]]: Controllers recebem as requisições HTTP e delegam ao [[Padrão Service]]; Services contém a lógica de negócio e orquestram chamadas ao [[Padrão Repository]]; Repositories abstraem o acesso ao [[PostgreSQL]]. As migrações de banco de dados são gerenciadas pelo [[Flyway Migrations]], garantindo rastreabilidade e reversibilidade de alterações no schema. A autenticação é feita via [[JWT Authentication]] com refresh tokens; a autorização distingue três perfis: MEMBRO, COORDENADOR e ADMIN.

Os recursos principais da API incluem: cadastro e gestão de membros (com estado de associação, data de entrada, nível de consagração), sistema de intenções de oração (criação, listagem, intercessão por outros membros), gestão de eventos e retiros (com controle de vagas e inscrições), e sistema de notificações por email (via JavaMailSender com templates Thymeleaf). A validação de entrada usa [[Validação com Bean Validation]]; os dados de transferência usam [[DTOs]] para desacoplar a API da estrutura interna do banco. O deploy é feito em [[Docker]] Compose com os serviços da API, PostgreSQL e um proxy Nginx.

## Por Que Importa

Este projeto é o exemplo prático mais completo de aplicação Spring Boot seguindo boas práticas: separação de camadas, validação robusta, autenticação JWT, migrações de banco versionadas, DTOs para controle de dados expostos. Serve como referência de arquitetura para projetos Java empresariais de escopo médio. Além do valor técnico, atende uma necessidade real de uma comunidade que organiza sua vida espiritual em torno da devoção mariana.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Arquitetura em Camadas | Controller → Service → Repository; cada camada com responsabilidade única; facilita teste unitário por camada |
| JWT com Refresh Token | Access token de curta duração (15min) + refresh token de longa duração (7 dias); rotação automática de tokens no refresh |
| Flyway Migrations | Todo DDL versionado em arquivos SQL numerados; reproducibilidade do banco em qualquer ambiente; histórico auditável |
| DTOs de Entrada e Saída | RequestDTO valida e recebe dados da API; ResponseDTO controla o que é exposto; entidades JPA nunca expostas diretamente |
| Bean Validation | Anotações @NotNull, @Email, @Size nos DTOs; validação automática pelo Spring antes de chegar ao Service |

## Conexões

```
Escravos de Maria - Backend
├── framework: [[Spring Boot]]
├── banco de dados: [[PostgreSQL]]
├── migrações: [[Flyway Migrations]]
├── autenticação: [[JWT Authentication]]
├── padrões: [[Padrão Repository]] · [[Padrão Service]]
├── validação: [[Validação com Bean Validation]]
└── consome: [[Escravos de Maria - Frontend]]
```

## Notas de Estudo

> "Código limpo é código que se lê como prosa bem escrita." — Robert C. Martin, *Clean Code*

## Links

← [[Index - Projetos]] | → [[Spring Boot]] | → [[Escravos de Maria - Frontend]]

---
*Backlinks automáticos*: Spring Boot · REST API · JWT Authentication · PostgreSQL · DTOs · Flyway Migrations · Padrão Repository · Escravos de Maria - Frontend
