---
titulo: "Torneio de Fighting Games"
dominio: "Projetos"
tags:
  - concluído
  - hobby
  - organização
  - proj-web
status: "🟢 Completo"
criado: "2024-10-19"
modificado: "2026-05-17"
---

# 🎮 Torneio de Fighting Games

## Visão Geral

Sistema de gestão de torneios de fighting games (Street Fighter 6, Tekken 8) desenvolvido para organizar eventos competitivos com chaveamentos automáticos, registro de resultados em tempo real e sistema de ranking. O projeto nasceu da frustração com planilhas manuais e ferramentas genéricas como Challonge, que não se integram com Discord nem permitem customização do overlay de transmissão.

O sistema tem três componentes principais: (1) o backend Node.js com [[TypeScript]] que gerencia o estado dos torneios, processa inscrições, calcula resultados e atualiza o ranking ELO; (2) o frontend web com interface para árbitros registrarem resultados e para espectadores acompanharem o bracket em tempo real via [[WebSockets]]; e (3) um bot [[Discord Bot Verificação | Discord]] que anuncia partidas próximas, resultados e a situação atual do bracket nos canais do servidor. O banco de dados é [[PostgreSQL]] com schema para jogadores, torneios, partidas, resultados e histórico de ELO.

O sistema de chaveamento suporta eliminação simples (single elimination) e dupla (double elimination), com seeding automático baseado no ranking atual. O overlay de transmissão é uma página HTML+CSS com layout de dois personagens (nomes dos jogadores, placar, round) que o OBS captura via browser source — atualizado em tempo real pelos [[WebSockets]]. O ranking ELO é calculado após cada torneio com os parâmetros K=32 para iniciantes e K=16 para jogadores estabelecidos (mais de 30 torneios), com proteção contra stagnation por inatividade.

## Por Que Importa

Torneios de fighting games bem organizados elevam o nível competitivo e a experiência dos participantes. Um sistema que funciona de forma confiável — onde ninguém questiona os resultados, onde o bracket está sempre visível e atualizado, onde o ranking reflete genuinamente a evolução dos jogadores — cria o ambiente para uma cena local saudável. Tecnicamente, o projeto demonstra [[WebSockets]] para comunicação bidirecional em tempo real e [[Event-Driven Architecture]] para processamento de eventos de torneio.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Chaveamento Automático | Single e double elimination gerados automaticamente; seeding por ranking; rematch prevention na fase de grupos |
| Tempo Real via WebSockets | Quando árbitro registra resultado, todos os clientes conectados (juízes, espectadores, overlay do OBS) recebem atualização instantânea |
| Sistema ELO | Fórmula Elo clássica com coeficientes K variáveis por experiência; histórico completo de ganhos/perdas por partida; gráfico de evolução |
| Overlay OBS | Página HTML capturada como Browser Source no OBS; atualiza automaticamente sem recarregar; design customizável por jogo |
| Discord Bot Integrado | Anuncia início de partidas com @menção dos jogadores; posta resultado automático; exibe top 10 do ranking por comando |

## Conexões

```
Torneio de Fighting Games
├── linguagem: [[TypeScript]]
├── banco de dados: [[PostgreSQL]]
├── tempo real: [[WebSockets]]
├── bot: [[Discord Bot Verificação]]
└── padrão: [[Event-Driven Architecture]]
```

## Notas de Estudo

> "Competição justa começa com organização séria."

## Links

← [[Index - Projetos]] | → [[WebSockets]] | → [[Discord Bot Verificação]]

---
*Backlinks automáticos*: TypeScript · PostgreSQL · WebSockets · Discord Bot Verificação · Event-Driven Architecture
