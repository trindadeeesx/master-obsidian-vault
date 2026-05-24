---
titulo: "JWT Authentication"
dominio: "Tecnologia"
tags:
  - tecnologia
  - segurança
  - backend
  - seguranca
status: "🟢 Completo"
criado: "2024-05-25"
modificado: "2026-05-17"
---

# ⚙️ JWT Authentication

## Visão Geral

JSON Web Token (JWT, RFC 7519) é um padrão aberto para transmissão segura de informações como objeto JSON compacto e autocontido. É amplamente utilizado para **autenticação stateless** e **autorização** em APIs REST. A estrutura de um JWT consiste em três partes codificadas em Base64url, separadas por pontos: o **Header** contém o tipo (`JWT`) e o algoritmo de assinatura (`HS256` para HMAC com segredo compartilhado, ou `RS256` para RSA com par de chaves pública/privada); o **Payload** contém os claims (declarações sobre o usuário e metadados); a **Signature** é gerada assinando header + payload com a chave secreta, garantindo que o token não foi alterado.

Os **claims padrão** (registered claims) têm semântica definida pelo RFC: `sub` (subject — identificador do usuário), `iss` (issuer — quem emitiu), `exp` (expiration — timestamp de expiração, **sempre validar**), `iat` (issued at — quando foi emitido), `jti` (JWT ID — identificador único para blacklisting). Claims customizados (`roles`, `email`, `tenant_id`) podem ser adicionados livremente no payload. O **fluxo de autenticação**: usuário envia credenciais → servidor valida → gera JWT assinado → cliente armazena e envia no header `Authorization: Bearer <token>` em cada requisição → servidor valida assinatura, verifica expiração e extrai claims sem consultar banco de dados — isso é o que torna o JWT **stateless**.

A arquitetura de tokens recomendada usa dois tokens complementares: o **access token** tem vida curta (15-60 minutos) e é enviado em toda requisição — se roubado, expira rápido; o **refresh token** tem vida longa (7-30 dias), é armazenado com mais segurança e é usado apenas para obter novos access tokens — deve ser rotacionado a cada uso (detecção de roubo por refresh token rotation). O **armazenamento seguro** é crítico: `HttpOnly Cookie` (inacessível por JavaScript — resistente a XSS) é a opção mais segura para web; `localStorage` é vulnerável a XSS e deve ser evitado para tokens sensíveis.

## Por Que Importa

As **vulnerabilidades** do JWT são bem documentadas: o ataque do algoritmo `none` (nunca confiar no alg do header — sempre validar explicitamente), segredo fraco em HS256 (suscetível a brute force), ausência de validação do `exp` (tokens nunca expiram), e ausência de blacklisting (tokens roubados permanecem válidos até expirar). No **Spring Security**, a implementação usa um `OncePerRequestFilter` que intercepta requisições, extrai o token do header Authorization, valida a assinatura e claims, e popula o `SecurityContext` com a autenticação do usuário.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| HS256 vs. RS256 | HS256: segredo compartilhado (simples, monolito); RS256: chave privada/pública (microserviços) |
| Access token vs. Refresh token | Access: curta duração para API; Refresh: longa duração para renovação, deve ser rotacionado |
| HttpOnly Cookie vs. localStorage | Cookie: resistente a XSS; localStorage: exposto a XSS — evitar para tokens de autenticação |
| Stateless vs. opaque tokens | JWT: stateless, claims no token; opaque: referência opaca validada via introspection no AS |

## Conexões

```
JWT Authentication
├── relacionado com: [[Rate Limiting]]
├── fundamento de: [[Escravos de Maria - Backend]]
└── pressupõe: [[OAuth2]]
```

## Notas de Estudo

> "Um JWT não é uma sessão segura — é um envelope assinado. Qualquer pessoa com o token pode usá-lo. A expiração curta e o armazenamento seguro são as únicas defesas reais."
> — OWASP JWT Security Cheat Sheet

## Links

← [[Index - Tecnologia]] | → [[OAuth2]] | → [[Spring Boot]]

---
*Backlinks automáticos*: OAuth2 · OpenID Connect · Spring Boot · REST API · Escravos de Maria - Backend
