---
titulo: "Nexus - IA Doméstica"
dominio: "Projetos"
tags:
  - em-andamento
  - ia
  - automação
  - proj-ia
status: "🟡 Em Andamento"
criado: "2024-03-22"
modificado: "2026-05-17"
---

# 🤖 Nexus - IA Doméstica

## Visão Geral

Nexus é um sistema de inteligência artificial doméstica pessoal cujo objetivo é integrar capacidades de LLMs (modelos de linguagem de grande escala) com o ambiente digital e físico do homelab. O projeto nasceu da necessidade de ter um assistente que conhece o contexto pessoal — projetos em andamento, notas do vault Obsidian, agenda, infraestrutura — e pode atuar sobre ele com inteligência, em vez de ser um chatbot genérico sem memória ou contexto.

A arquitetura central consiste em um backend Python com FastAPI que gerencia sessões de conversa com contexto persistente, expõe ferramentas (tools) para que o LLM possa agir (buscar notas, executar comandos no homelab, consultar calendário, criar tarefas), e mantém um banco de dados [[PostgreSQL]] para memória de longo prazo. O componente de RAG (Retrieval-Augmented Generation) sobre as notas do vault Obsidian permite que o assistente responda perguntas baseadas no conhecimento acumulado, referenciando notas com precisão. Toda a infraestrutura roda em [[Docker]] no [[Homelab Setup]].

As interfaces de acesso são múltiplas: um bot Telegram para interação por chat (principal interface mobile), uma interface web leve em HTML+JS para interações mais complexas, e uma API REST para integração com outros sistemas. O projeto usa a API da Anthropic (Claude) como LLM principal, com fallback para modelos locais via Ollama quando a latência ou privacidade são críticas. O estado atual inclui RAG funcional sobre o vault, memória de sessão persistente e integração básica com o Homelab.

## Por Que Importa

A inteligência artificial doméstica não é sobre automação de tarefas triviais — é sobre criar um sistema que amplifica a capacidade de atenção e julgamento humano. Ter acesso instantâneo ao conhecimento acumulado no vault, com capacidade de síntese e conexão entre notas, transforma a forma como se estuda e decide. A integração com o homelab cria um loop de feedback entre conhecimento e ação que um assistente genérico na nuvem não pode oferecer.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| RAG sobre Vault | Indexação semântica de todas as notas do Obsidian; busca por similaridade; o LLM responde citando as notas relevantes |
| Memória Persistente | Contexto de conversas anteriores salvo no PostgreSQL; o assistente lembra projetos em andamento, preferências e decisões passadas |
| Tool Use | O LLM pode executar ações: buscar notas, consultar status de serviços no homelab, criar eventos no calendário, adicionar tarefas |
| Modelos Locais | Integração com Ollama para rodar LLMs localmente; zero latência de rede, privacidade total para dados sensíveis |
| Interface Telegram | Acesso mobile por chat; suporte a comandos slash para ações rápidas; notificações proativas de eventos importantes |

## Conexões

```
Nexus - IA Doméstica
├── roda em: [[Homelab Setup]]
├── usa: [[Docker]]
├── persiste dados em: [[PostgreSQL]]
├── expõe: [[REST API]]
├── integra com: [[Microserviços]]
└── armazena arquivos via: [[Servidor de Arquivos]]
```

## Notas de Estudo

> "A inteligência artificial doméstica não é sobre substituir o humano — é sobre amplificar sua capacidade de atenção."

## Links

← [[Index - Projetos]] | → [[Homelab Setup]] | → [[Docker]]

---
*Backlinks automáticos*: Homelab Setup · Docker · PostgreSQL · REST API · Microserviços · Servidor de Arquivos
