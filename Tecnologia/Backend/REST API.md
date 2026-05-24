---
titulo: "REST API"
dominio: "Tecnologia"
tags:
  - tecnologia
  - backend
  - http
status: "🟢 Completo"
criado: "2024-05-15"
modificado: "2026-05-17"
---

# ⚙️ REST API

## Visão Geral

REST (Representational State Transfer) é um estilo arquitetural para sistemas distribuídos descrito por Roy Fielding em sua dissertação de doutorado na UC Irvine em 2000. Fielding não inventou o HTTP — ele foi um dos autores do RFC 2616 — e o REST foi formulado como a abstração arquitetural que justifica as decisões de design do HTTP. O ponto central é frequentemente mal compreendido: REST não é um protocolo ou um padrão com especificação formal — é um conjunto de **restrições arquiteturais** que, quando seguidas, produzem sistemas com propriedades desejáveis de escalabilidade, visibilidade e independência de evolução.

As **seis restrições REST** são: 1) **Client-Server**: separação clara de responsabilidades — cliente gerencia a interface, servidor gerencia dados e lógica; 2) **Stateless**: cada requisição contém toda a informação necessária para ser processada — o servidor não mantém estado de sessão entre requisições; 3) **Cacheable**: respostas devem declarar se são cacheáveis ou não via headers HTTP; 4) **Uniform Interface**: recursos identificados por URIs, manipulados via representações (JSON/XML), mensagens autodescritivas, e HATEOAS (links para recursos relacionados na resposta); 5) **Layered System**: cliente não sabe se está conectado ao servidor final ou a um intermediário (proxy, load balancer); 6) **Code on Demand** (opcional): servidor pode enviar código executável ao cliente (ex: JavaScript).

Os **métodos HTTP e sua semântica** são fundamentais: `GET` lê recursos (idempotente, cacheable, sem body); `POST` cria recursos ou aciona operações não-idempotentes; `PUT` substitui o recurso completo (idempotente); `PATCH` atualiza parcialmente (parcialmente idempotente em teoria); `DELETE` remove (idempotente). Os **status codes** comunicam o resultado: `200 OK`, `201 Created`, `204 No Content`; `400 Bad Request`, `401 Unauthorized` (não autenticado), `403 Forbidden` (autenticado mas sem permissão), `404 Not Found`, `409 Conflict`, `422 Unprocessable Entity` (validação falhou); `500 Internal Server Error`.

## Por Que Importa

A **documentação contratual** com **OpenAPI 3.0** (anteriormente Swagger) permite descrever formalmente cada endpoint, parâmetros, schemas de request/response e códigos de status. Ferramentas como SpringDoc geram a especificação automaticamente a partir das anotações Spring. O **versionamento de API** é essencial para evolução sem quebrar clientes: por URI (`/api/v1/users`) é o mais explícito e comum; por header (`Accept-Version: 2`) é mais RESTful mas menos visível. O HATEOAS, embora frequentemente omitido na prática, completa o "nível 3 do Richardson Maturity Model" e permite que clientes naveguem a API como hipermídia.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Stateless | Nenhum estado de sessão no servidor; cada requisição é autossuficiente com todas as informações |
| Idempotência | GET, PUT, DELETE: resultado igual independente do número de execuções; POST não é idempotente |
| 401 vs. 403 | 401 Unauthorized = não identificado (falta autenticação); 403 Forbidden = identificado mas sem permissão |
| Richardson Maturity Model | Nível 0: um endpoint; Nível 1: recursos; Nível 2: verbos HTTP corretos; Nível 3: HATEOAS |

## Conexões

```
REST API
├── relacionado com: [[JWT Authentication]]
├── fundamento de: [[Microserviços]]
└── pressupõe: [[Spring Boot]]
```

## Notas de Estudo

> "REST é um conjunto de restrições arquiteturais, não um padrão. A maioria das APIs que se chamam REST viola pelo menos três das seis restrições. Isso não as invalida — apenas as torna RPC sobre HTTP."
> — Roy Fielding, dissertação de doutorado, UC Irvine, 2000

## Links

← [[Index - Tecnologia]] | → [[Spring Boot]] | → [[JWT Authentication]]

---
*Backlinks automáticos*: Spring Boot · JWT Authentication · Microserviços · WebSockets · Escravos de Maria - Backend
