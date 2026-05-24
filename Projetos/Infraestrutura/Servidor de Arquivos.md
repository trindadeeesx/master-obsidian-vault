---
titulo: "Servidor de Arquivos"
dominio: "Projetos"
tags:
  - concluído
  - homelab
  - infraestrutura
status: "🟢 Completo"
criado: "2025-05-07"
modificado: "2026-05-17"
---

# 🗄️ Servidor de Arquivos

## Visão Geral

Servidor NAS (Network-Attached Storage) pessoal construído no homelab para centralizar armazenamento, backup e serviços de mídia. O projeto nasceu da insatisfação com serviços de nuvem de terceiros: custos mensais crescentes, privacidade questionável, dependência de conectividade externa e impossibilidade de customização. A solução foi construir infraestrutura própria com hardware dedicado rodando sobre [[Proxmox]].

A stack de software é centrada no TrueNAS SCALE — distribuição Linux dedicada a NAS, baseada no ZFS, rodando como VM no Proxmox. O armazenamento principal é um pool RAID-Z2 com quatro discos (tolerância a falha de 2 discos simultaneamente), complementado por SSDs em cache (SLOG e L2ARC) para melhorar performance de escrita e leitura. Os compartilhamentos são expostos por SMB (para Windows/macOS) e NFS (para Linux e containers [[Docker]]). O backup é automatizado via rsync para um HD externo dedicado rotacionado semanalmente, com log de verificação por email.

Os serviços hospedados no NAS incluem: Nextcloud (sincronização de arquivos e calendário, substituto do Google Drive/Calendar), Jellyfin (servidor de mídia para filmes e séries, substituto do streaming pago), Immich (biblioteca de fotos com reconhecimento facial e busca semântica, substituto do Google Fotos) e Vaultwarden (gerenciador de senhas compatível com Bitwarden, substituto do LastPass). Todos rodam em containers Docker com volumes mapeados para o pool ZFS. O monitoramento é feito via Grafana + Prometheus com dashboards de uso de disco, temperatura dos HDs, throughput de rede e status dos serviços.

## Por Que Importa

Soberania sobre os próprios dados não é paranoia — é higiene digital. Fotos, documentos pessoais e senhas são dados que não devem depender da sobrevivência comercial de uma empresa nem de sua política de privacidade. O servidor de arquivos próprio elimina custo recorrente de nuvem, garante que os dados permanecem locais (com backup físico controlado) e permite customização impossível em soluções SaaS. O aprendizado sobre ZFS, TrueNAS e gerenciamento de armazenamento é bônus de valor permanente.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| ZFS RAID-Z2 | Sistema de arquivos com paridade dupla; tolerância a falha de 2 discos; checksums automáticos para detecção e correção silenciosa de corrupção |
| Virtualização no Proxmox | TrueNAS roda como VM dedicada com passthrough de controladora de disco (HBA) para acesso direto aos HDs sem overhead de hipervisor |
| Serviços em Docker | Nextcloud, Jellyfin, Immich, Vaultwarden em containers; volumes no pool ZFS; isolamento e facilidade de atualização |
| Backup 3-2-1 | 3 cópias dos dados; 2 mídias diferentes (NAS + HD externo); 1 cópia offsite (pendente: implementar backup em storage remoto amigo) |
| Monitoramento Grafana | Dashboards de temperatura de disco, uso de espaço, throughput de rede; alertas por email se disco superar 45°C ou espaço livre cair abaixo de 20% |

## Conexões

```
Servidor de Arquivos
├── roda em: [[Proxmox]]
├── serviços via: [[Docker]]
├── integra com: [[Homelab Setup]]
└── relacionado a: [[Nexus - IA Doméstica]]
```

## Notas de Estudo

> "Seus dados importam demais para depender de nuvem de terceiros."

## Links

← [[Index - Projetos]] | → [[Proxmox]] | → [[Homelab Setup]]

---
*Backlinks automáticos*: Proxmox · Homelab Setup · Docker · Nexus - IA Doméstica
