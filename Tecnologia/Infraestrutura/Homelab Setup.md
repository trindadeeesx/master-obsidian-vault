---
titulo: "Homelab Setup"
dominio: "Tecnologia"
tags:
  - tecnologia
  - homelab
  - infraestrutura
status: "🟢 Completo"
criado: "2024-11-25"
modificado: "2026-05-17"
---

# ⚙️ Homelab Setup

## Visão Geral

Um homelab é um laboratório doméstico de tecnologia utilizado para aprendizado prático, experimentação com novas tecnologias e hospedagem de serviços pessoais de forma auto-gerenciada (self-hosted). É o ambiente onde conceitos abstratos de redes, virtualização, containers e sistemas operacionais se tornam concretos através da prática real. Diferente de ambientes cloud, o homelab oferece controle total sobre o hardware e os dados, custo previsível e a liberdade de errar e aprender sem cobranças inesperadas.

O **hardware** de um homelab equilibra custo, consumo energético e capacidade. Mini-PCs com processadores Intel N100 ou N305 se destacam pela eficiência energética (10-20W de consumo) e custo acessível — ideais para serviços 24/7. Para cargas mais pesadas, servidores rack usados (Dell PowerEdge, HP ProLiant) oferecem capacidade de expansão e ECC RAM. Um **NAS** (Synology, TrueNAS) centraliza o armazenamento com redundância RAID. Um switch gerenciável (Cisco SG, Mikrotik) permite configuração de VLANs para segmentação de rede. Um UPS (no-break) garante uptime durante quedas de energia curtas e desligamento seguro durante quedas longas.

O **software de hypervisor** é a camada central. O **Proxmox VE** domina o homelab comunitário por ser gratuito, baseado em KVM (para VMs) e LXC (para containers leves), com interface web completa e suporte a clustering. Os **serviços auto-hospedados** mais populares incluem: Pi-hole ou AdGuard Home (DNS com bloqueio de anúncios em toda a rede), Nginx Proxy Manager ou Traefik (reverse proxy com SSL automático via Let's Encrypt), Vaultwarden (Bitwarden self-hosted para senhas), Jellyfin ou Plex (media server), Nextcloud (Google Drive pessoal), Gitea (GitHub pessoal), Portainer (gerenciamento de containers Docker com UI).

## Por Que Importa

A **rede** do homelab merece atenção especial: VLANs separam IoT (dispositivos menos confiáveis) de servidores e clientes, limitando o raio de impacto de um comprometimento. O **WireGuard** oferece VPN moderna, rápida e segura para acesso remoto; o **Tailscale** simplifica ainda mais com mesh VPN zero-config baseado em WireGuard. O **monitoramento** com Grafana + Prometheus + Loki (logs) fornece visibilidade completa. O Uptime Kuma monitora disponibilidade de serviços com alertas. A regra de backup **3-2-1** é mandatória: 3 cópias, 2 mídias diferentes, 1 fora do local.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Proxmox VE | Hypervisor gratuito baseado em KVM+LXC; interface web; suporte a cluster e storage |
| VLANs | Segmentação lógica de rede; isola IoT, servidores e clientes em sub-redes separadas |
| Tailscale vs. WireGuard | Tailscale é mesh VPN zero-config; WireGuard é protocolo base com configuração manual |
| Regra 3-2-1 | 3 cópias dos dados, 2 tipos de mídia diferentes, 1 cópia offsite (nuvem ou externo) |

## Conexões

```
Homelab Setup
├── relacionado com: [[Docker]]
├── fundamento de: [[Homelab Proxmox Setup]]
└── pressupõe: [[Proxmox]]
```

## Notas de Estudo

> "O homelab é a universidade do engenheiro autodidata. Nenhum curso substitui a experiência de quebrar algo real às 2h da manhã e precisar consertar."
> — Comunidade r/homelab

## Links

← [[Index - Tecnologia]] | → [[Proxmox]] | → [[Docker]]

---
*Backlinks automáticos*: Proxmox · Docker · Kubernetes · Homelab Proxmox Setup · Servidor de Arquivos
