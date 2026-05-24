---
titulo: "Docker"
dominio: "Tecnologia"
tags:
  - tecnologia
  - devops
  - container
  - infraestrutura
status: "🟢 Completo"
criado: "2024-02-05"
modificado: "2026-05-16"
---

# ⚙️ Docker

## Visão Geral

Docker é a plataforma de containerização de aplicações mais amplamente adotada no mundo. Lançado em 2013 pela dotCloud (depois renomeada Docker Inc.), revolucionou o desenvolvimento de software ao resolver o clássico problema "funciona na minha máquina" através de containers — unidades leves e portáveis que empacotam aplicação, dependências e configurações de sistema operacional em um único artefato executável. Ao contrário das **Máquinas Virtuais**, containers compartilham o kernel do host e usam namespaces Linux e cgroups para isolamento, sendo ordens de magnitude mais leves (inicialização em milissegundos, overhead mínimo de RAM).

O **Dockerfile** é o blueprint de uma imagem: define a sequência de instruções para construí-la. `FROM` especifica a imagem base (ex: `eclipse-temurin:21-jdk-alpine`); `RUN` executa comandos durante o build; `COPY`/`ADD` copia arquivos; `ENV` define variáveis de ambiente; `EXPOSE` documenta a porta (não publica automaticamente); `CMD`/`ENTRYPOINT` define o comando padrão de execução. **Multi-stage builds** são cruciais para otimizar imagens de produção: um estágio `builder` compila o código (com JDK, Maven, etc.) e o estágio final copia apenas o artefato compilado para uma imagem mínima (ex: `eclipse-temurin:21-jre-alpine`), reduzindo o tamanho final de 800MB para ~150MB.

O **Docker Compose** (`docker-compose.yml`) orquestra múltiplos containers com uma única configuração declarativa, ideal para ambientes de desenvolvimento local: define serviços (app, banco, redis, broker), redes customizadas (isolamento entre serviços) e volumes (persistência de dados entre restarts). O **Docker Hub** e registries privados (ECR, GCR, Artifact Registry) armazenam e distribuem imagens. **Volumes** nomeados persistem dados de banco de dados; **bind mounts** mapeiam diretórios do host (útil para desenvolvimento com hot reload).

## Por Que Importa

Docker é o alicerce do desenvolvimento moderno de software: viabiliza ambientes reproduzíveis de desenvolvimento, testa integrações localmente com docker-compose e forma a base sobre a qual [[Kubernetes]] orquestra containers em produção. Em [[CI-CD Pipelines]], imagens Docker são o artefato imutável que percorre todos os estágios — build uma vez, execute em qualquer lugar.

O principal desafio são as implicações de segurança: containers rodam como root por padrão (usar `USER` no Dockerfile), imagens com vulnerabilidades conhecidas (usar scanners como Trivy ou Snyk) e exposição desnecessária de portas. Em produção, Docker Engine puro raramente é suficiente — [[Kubernetes]] ou Docker Swarm são necessários para HA e escalabilidade.

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Imagem vs Container | Imagem é template read-only (layers empilhadas); container é instância em execução com layer de escrita efêmera |
| Layer Caching | Cada instrução no Dockerfile gera uma layer; Docker reutiliza layers inalteradas — ordenar do menos ao mais mutável |
| Multi-stage Build | Separa ambiente de build do runtime; elimina ferramentas de compilação da imagem final, reduzindo tamanho e superfície de ataque |
| Named Volume vs Bind Mount | Named volume gerenciado pelo Docker (produção); bind mount mapeia path do host (desenvolvimento local) |
| Network Bridge | Rede padrão de containers; serviços no mesmo docker-compose se comunicam pelo nome do serviço como hostname |
| `ENTRYPOINT` vs `CMD` | ENTRYPOINT define o executável fixo; CMD fornece argumentos padrão substituíveis em `docker run` |

## Conexões

```
Docker
├── fundamento de: [[Kubernetes]]
├── relacionado com: [[CI-CD Pipelines]]
├── relacionado com: [[Proxmox]]
├── relacionado com: [[Homelab Setup]]
├── fundamento de: [[E-commerce Hosting]]
└── fundamento de: [[Nexus - IA Doméstica]]
```

## Notas de Estudo

> "Build once, run anywhere. Docker containers wrap software in a complete filesystem that contains everything needed to run: code, runtime, system tools, system libraries."
> — Docker Documentation

## Links

← [[Index - Tecnologia]] | → [[Kubernetes]] | → [[CI-CD Pipelines]]

---
*Backlinks automáticos*: Kubernetes · CI-CD Pipelines · Proxmox · Homelab Setup · E-commerce Hosting
