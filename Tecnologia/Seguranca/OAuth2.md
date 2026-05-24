---
titulo: "OAuth2"
dominio: "Tecnologia"
tags:
  - tecnologia
  - segurança
  - autorização
  - seguranca
status: "🟢 Completo"
criado: "2024-06-05"
modificado: "2026-05-17"
---

# ⚙️ OAuth2

## Visão Geral

OAuth 2.0 (RFC 6749) é um framework de **autorização delegada** que permite que uma aplicação acesse recursos protegidos em nome de um usuário, sem que este precise revelar suas credenciais à aplicação. É o padrão universal que possibilita o familiar fluxo "Entrar com Google/GitHub/Facebook" — o usuário autoriza a aplicação a acessar dados específicos de sua conta sem entregar usuário e senha.

O framework define quatro **papéis fundamentais**: o **Resource Owner** (o usuário dono dos dados), o **Client** (a aplicação que quer acessar os dados), o **Authorization Server** (servidor que autentica o usuário e emite tokens — Google, GitHub, Keycloak) e o **Resource Server** (a API que protege e serve os recursos). Os **grant types** determinam o fluxo de obtenção do token conforme o tipo de cliente: o **Authorization Code** é o fluxo para web apps com server-side — usa um código de autorização temporário trocado por token com client_secret; o **Authorization Code + PKCE** (Proof Key for Code Exchange) é a versão segura para SPAs e mobile, onde não há client_secret seguro — o PKCE usa um code_verifier e code_challenge criptográficos; o **Client Credentials** é para machine-to-machine sem usuário; o **Refresh Token** permite renovar access tokens expirados sem nova autenticação do usuário.

Os **scopes** definem a granularidade da autorização: `read:profile`, `write:posts`, `openid`, `email` — o usuário consente explicitamente com quais permissões a aplicação terá. O Authorization Server emite um **access token** (vida curta, 15-60 minutos) e opcionalmente um **refresh token** (vida longa, 7-30 dias, rotacionado a cada uso para detecção de roubo). É fundamental entender: **OAuth2 é um protocolo de AUTORIZAÇÃO** — define o que a aplicação pode fazer. Para saber *quem* é o usuário (autenticação), é necessário usar OpenID Connect (OIDC), que adiciona uma camada de identidade sobre o OAuth2.

## Por Que Importa

Implementar OAuth2 corretamente protege usuários e aplicações de ataques sofisticados. O fluxo sem PKCE em SPAs vaza o código de autorização; o armazenamento de refresh tokens em localStorage os expõe a XSS; a ausência de validação do parâmetro `state` permite CSRF. Providers como **Keycloak** (self-hosted, completo), **Auth0** e **Okta** (SaaS) eliminam a complexidade de implementar um Authorization Server próprio. O **Spring Authorization Server** é a solução oficial para implementações Java que precisam ser o Authorization Server.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Authorization Code + PKCE | Fluxo recomendado para SPAs e mobile; sem client_secret; seguro contra interceptação |
| Client Credentials | Para serviços M2M sem usuário; access token direto com client_id + client_secret |
| OAuth2 vs. OIDC | OAuth2 = autorização (o que pode); OIDC = autenticação + identidade (quem é) |
| Scopes | Granularidade de permissão; usuário consente explicitamente o que a app pode acessar |

## Conexões

```
OAuth2
├── relacionado com: [[JWT Authentication]]
├── fundamento de: [[Escravos de Maria - Backend]]
└── pressupõe: [[OpenID Connect]]
```

## Notas de Estudo

> "OAuth2 não autentica ninguém. É um framework de delegação de autorização. Confundir os dois é a fonte da maioria dos erros de segurança em sistemas modernos."
> — Aaron Parecki, *OAuth 2.0 Simplified*

## Links

← [[Index - Tecnologia]] | → [[OpenID Connect]] | → [[JWT Authentication]]

---
*Backlinks automáticos*: OpenID Connect · JWT Authentication · Spring Boot · REST API · StockSentry - Sistema de Estoque
