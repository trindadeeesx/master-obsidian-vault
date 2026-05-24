---
titulo: "Discord Bot Verificação"
dominio: "Projetos"
tags:
  - concluído
  - discord
  - automação
  - proj-web
status: "🟢 Completo"
criado: "2024-10-19"
modificado: "2026-05-17"
---

# ✅ Discord Bot Verificação

## Visão Geral

Bot de verificação de membros para servidor Discord, desenvolvido para automatizar o processo de onboarding e garantir que novos membros leiam e aceitem as regras antes de ter acesso aos canais. O problema que resolve é clássico em servidores grandes: sem verificação, bots e usuários mal-intencionados entram livremente e a moderação torna-se inviável.

O fluxo de verificação funciona em três etapas: (1) novo membro entra no servidor e cai automaticamente num canal de quarentena com visibilidade restrita; (2) o bot envia uma mensagem direta (DM) com as regras do servidor e solicita confirmação via reação com emoji específico; (3) após a reação, o bot atribui o cargo "Verificado" que desbloqueia todos os canais. O sistema registra cada verificação em [[PostgreSQL]] com timestamp, ID do usuário e canal de origem. Membros que não verificam em 24 horas recebem um lembrete; após 48 horas, são removidos automaticamente com log de kick.

O stack técnico é Node.js com [[TypeScript]] e a biblioteca discord.js v14. O deploy é feito via [[Docker]] no [[Homelab Setup]], com restart automático em caso de crash. O dashboard administrativo (endpoint HTTP simples) exibe estatísticas de verificações do dia, semana e total histórico. O bot também suporta comandos slash para administradores: `/verificar @usuario` (verificação manual), `/stats` (estatísticas), `/config` (ajuste de parâmetros como timeout e mensagem de boas-vindas).

## Por Que Importa

Automação de moderação libera os administradores do servidor para se concentrarem em conteúdo e comunidade em vez de gerenciamento de acessos. O modelo de verificação por reação a DM é comprovadamente eficaz para filtrar bots (que raramente processam DMs corretamente) e garantir que membros reais leram as regras. A arquitetura event-driven do discord.js é um caso prático de [[Event-Driven Architecture]]: cada ação do usuário (entrada, reação, saída) dispara eventos que o bot processa assincronamente.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Fluxo de Verificação | Quarentena → DM com regras → Reação → Cargo; cada etapa tem timeout configurável e fallback de retry |
| Event-Driven | O bot reage a eventos do Discord (guildMemberAdd, messageReactionAdd, guildMemberRemove) sem polling; eficiência máxima |
| Persistência de Logs | Toda verificação (sucesso, falha, timeout, kick) é registrada no PostgreSQL com contexto suficiente para auditoria |
| Deploy Docker | Container com healthcheck; restart automático; variáveis de ambiente para tokens e configurações; sem estado local |
| Dashboard de Estatísticas | Endpoint HTTP simples com métricas: verificações por dia, taxa de sucesso, tempo médio de verificação, kicks por timeout |

## Conexões

```
Discord Bot Verificação
├── deploy em: [[Docker]]
├── persiste logs em: [[PostgreSQL]]
├── roda no: [[Homelab Setup]]
├── usa: [[TypeScript]]
├── padrão: [[Event-Driven Architecture]]
└── relacionado a: [[Torneio de Fighting Games]]
```

## Notas de Estudo

> "Automação bem feita é invisível — funciona tão bem que ninguém percebe que existe."

## Links

← [[Index - Projetos]] | → [[Docker]] | → [[TypeScript]]

---
*Backlinks automáticos*: Docker · PostgreSQL · Homelab Setup · TypeScript · Event-Driven Architecture · Torneio de Fighting Games
