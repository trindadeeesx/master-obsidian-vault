---
titulo: "WebSockets"
dominio: "Tecnologia"
tags:
  - tecnologia
  - backend
  - tempo-real
  - arquitetura-sw
status: "🟢 Completo"
criado: "2024-09-25"
modificado: "2026-05-17"
---

# ⚙️ WebSockets

## Visão Geral

WebSocket (RFC 6455) é um protocolo de comunicação **full-duplex bidirecional** sobre uma única conexão TCP persistente. Diferente do modelo tradicional HTTP request-response, onde o servidor só pode responder quando o cliente pergunta, o WebSocket permite que tanto o cliente quanto o servidor enviem mensagens a qualquer momento, sem overhead adicional. A conexão é estabelecida via um **handshake HTTP Upgrade**: o cliente envia um header `Upgrade: websocket` em uma requisição HTTP/1.1; se o servidor aceitar, a conexão TCP permanece aberta e o protocolo troca de HTTP para WebSocket — a partir daí, a comunicação ocorre em frames binários leves, sem os cabeçalhos repetidos de cada requisição HTTP.

Os **casos de uso** são todos aqueles que exigem comunicação em tempo real ou com baixa latência: chat e mensageria instantânea, notificações push do servidor para o cliente, dashboards ao vivo com dados financeiros ou métricas de sistema, jogos multiplayer com estado compartilhado, ferramentas de colaboração em tempo real (edição simultânea como Google Docs), sistemas de trading com cotações em tempo real e feeds de IoT. O HTTP polling (cliente pergunta repetidamente) e o long polling (conexão mantida aberta aguardando resposta) são abordagens legadas com overhead muito superior.

No **Spring Boot**, o suporte a WebSocket usa o protocolo **STOMP** (Simple Text Oriented Messaging Protocol) como subcamada sobre WebSocket: define a semântica de mensagens (SEND, SUBSCRIBE, DISCONNECT), tópicos (broadcast `/topic/`) e filas pessoais (`/queue/`). O `SimpMessagingTemplate` permite que o servidor envie mensagens proativamente a todos os assinantes de um tópico ou a um usuário específico. O **SockJS** provê fallback automático para ambientes sem suporte nativo a WebSocket (proxies corporativos, navegadores legados) usando XHR-streaming ou iframe.

## Por Que Importa

A **escalabilidade** de WebSockets em múltiplas instâncias exige um message broker externo compartilhado. Se dois usuários conectados a instâncias diferentes precisam trocar mensagens, as instâncias precisam de um canal de comunicação comum — o Redis Pub/Sub ou o RabbitMQ cumprem esse papel, atuando como broker STOMP externo no Spring. As **alternativas** merecem avaliação por caso de uso: **Server-Sent Events (SSE)** são unidirecionais (apenas servidor → cliente), mais simples de implementar, com reconexão automática nativa e melhor compatibilidade com proxies HTTP — ideais para notificações e feeds onde o cliente não precisa enviar mensagens.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| WebSocket vs. HTTP | Full-duplex persistente vs. request-response; menor overhead por mensagem após handshake |
| STOMP sobre WebSocket | Protocolo de mensageria com tópicos e filas; facilita broadcast e mensagens direcionadas |
| SockJS | Fallback automático para ambientes sem suporte WS; compatibilidade máxima |
| SSE vs. WebSocket | SSE: unidirecional, mais simples, melhor para notificações; WS: bidirecional, para interação |

## Conexões

```
WebSockets
├── relacionado com: [[RxJS]]
├── fundamento de: [[Lumens - Interface de Voz]]
└── pressupõe: [[Spring Boot]]
```

## Notas de Estudo

> "WebSocket transforma o HTTP de uma conversa de um lado só em um diálogo contínuo. A conexão não é descartada — é cultivada."
> — RFC 6455, The WebSocket Protocol

## Links

← [[Index - Tecnologia]] | → [[Spring Boot]] | → [[Mensageria]]

---
*Backlinks automáticos*: Spring Boot · Mensageria · Caching com Redis · Event-Driven Architecture · Lumens - Interface de Voz
