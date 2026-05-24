---
titulo: "Kubernetes"
dominio: "Tecnologia"
tags:
  - tecnologia
  - devops
  - container
  - orquestração
status: "🟢 Completo"
criado: "2024-03-25"
modificado: "2026-05-16"
---

# ⚙️ Kubernetes

## Visão Geral

Kubernetes (K8s) é o sistema de orquestração de containers open-source mais adotado mundialmente, originalmente desenvolvido pelo Google e doado à CNCF (Cloud Native Computing Foundation) em 2014. Automatiza deployment, scaling, auto-healing e gerenciamento de aplicações containerizadas. A arquitetura é composta por um **Control Plane** (API Server, etcd, Scheduler, Controller Manager) e **Worker Nodes** (kubelet, kube-proxy, container runtime), formando um cluster distribuído.

Os **recursos fundamentais** do K8s: **Pod** é a unidade mínima de deployment — um ou mais containers compartilhando network namespace e volumes; **Deployment** gerencia réplicas de Pods com rolling updates e rollbacks; **Service** expõe Pods com IP estável e balanceamento de carga (ClusterIP para interno, NodePort para externo básico, LoadBalancer para cloud); **Ingress** gerencia tráfego HTTP/HTTPS externo com roteamento baseado em path/host. **Namespaces** fornecem isolamento lógico de recursos dentro do cluster — úteis para separar ambientes (dev, staging, prod) ou equipes.

**ConfigMaps** armazenam configurações não-sensíveis injetadas como variáveis de ambiente ou volumes montados; **Secrets** armazenam dados sensíveis (passwords, tokens, certificados) codificados em Base64 — integração com Vault (HashiCorp) é prática recomendada em produção. O **HPA** (Horizontal Pod Autoscaler) escala o número de réplicas automaticamente baseado em CPU/memória ou métricas customizadas. **Helm** é o package manager do K8s: charts reutilizáveis com templates e values, simplificando deployment de aplicações complexas como Prometheus, Kafka ou a própria aplicação de negócio.

## Por Que Importa

Kubernetes resolve os desafios operacionais de rodar [[Microserviços]] em produção em escala: garante que o número desejado de réplicas esteja sempre rodando (reconciliation loop), distribui carga entre instâncias, executa rolling updates sem downtime e reinicia automaticamente containers com falha. Serviços gerenciados — **EKS** (AWS), **GKE** (Google), **AKS** (Azure) — eliminam a complexidade de operar o Control Plane, entregando clusters prontos para produção com alguns cliques.

O custo de aprendizado é alto: YAML verbose, muitas abstrações interagindo, debugging distribuído, networking complexo (CNI plugins como Calico, Cilium). Para aplicações pequenas ou equipes sem expertise em DevOps, [[Docker]] com docker-compose ou plataformas PaaS (Railway, Render, Fly.io) são alternativas mais pragmáticas.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Pod | Menor unidade deployável; containers no mesmo Pod compartilham rede (localhost) e volumes |
| Deployment | Gerencia ReplicaSets; controla rolling updates (`maxUnavailable`, `maxSurge`) e histórico de rollback |
| StatefulSet | Para aplicações stateful (bancos de dados); garante identidade estável de Pod e ordem de criação/deleção |
| DaemonSet | Roda um Pod em cada nó; usado para agentes de logging (Fluentd), monitoramento (node-exporter) |
| HPA | Escala réplicas horizontalmente; requer metrics-server; suporta métricas customizadas via KEDA |
| `kubectl` | CLI oficial; `get`, `describe`, `logs`, `exec`, `apply`, `delete` — operações básicas diárias |

## Conexões

```
Kubernetes
├── pressupõe: [[Docker]]
├── relacionado com: [[Microserviços]]
├── relacionado com: [[CI-CD Pipelines]]
├── relacionado com: [[Proxmox]]
└── fundamento de: [[E-commerce Hosting]]
```

## Notas de Estudo

> "Kubernetes is a portable, extensible, open-source platform for managing containerized workloads and services, that facilitates both declarative configuration and automation."
> — kubernetes.io

## Links

← [[Index - Tecnologia]] | → [[Docker]] | → [[Microserviços]]

---
*Backlinks automáticos*: Docker · Microserviços · CI-CD Pipelines · E-commerce Hosting · Proxmox
