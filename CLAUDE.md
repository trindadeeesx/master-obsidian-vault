# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

An Obsidian knowledge vault with 210 notes across 10 domains, written in Portuguese. It is a personal knowledge base, not a software project — there are no build steps, tests, or linters.

## Vault Structure

```
/                         ← root
├── Home.md               ← landing page with domain stats
├── _MOC/                 ← Map of Content (single navigation file)
│   └── 🗺️ Mapa do Conhecimento.md
├── _Indexes/             ← one index per domain (auto-generated, lists all notes)
│   └── Index - <Domain>.md
├── <Domain>/             ← one folder per domain, contains the actual notes
│   └── <Note>.md
└── .obsidian/            ← Obsidian app config (do not edit)
```

**Domains**: Filosofia, Teologia, Tecnologia, Historia, Ciencias, Literatura, Artes, Saude, Projetos, Pessoas.

## Note Conventions

### Frontmatter (domain notes)
```yaml
---
titulo: "Note Title"
dominio: "DomainName"
tags:
  - tag1
  - tag2
status: "🟢 Completo"   # or "🔵 Revisando"
criado: "YYYY-MM-DD"
modificado: "YYYY-MM-DD"
---
```

### Frontmatter (index files in `_Indexes/`)
```yaml
---
tipo: "index"
dominio: "DomainName"
tags:
  - index
  - <domain-tag>
cor_graph: "#hexcolor"
criado: "YYYY-MM-DD"
---
```

### Note body template
Notes follow this section order:
1. `## Visão Geral` — overview paragraph
2. `## Por Que Importa` — relevance/motivation
3. `## Distinções Fundamentais` — a markdown table with key aspects
4. `## Conexões` — fenced code block with an ASCII tree of `[[wikilinks]]`
5. `## Notas de Estudo` — a blockquote
6. `## Links` — navigation line: `← [[Index - Domain]] | → [[RelatedNote1]] | → [[RelatedNote2]]`
7. Footer line: `*Backlinks automáticos*: [[Note1]] · [[Note2]] · ...`

### Wikilinks
Inter-note links use Obsidian's `[[Note Title]]` syntax (no path prefix, just the note name). Index files in `_Indexes/` are referenced as `[[Index - Domain]]`.

## Graph Colors by Domain

| Domain | Color |
|--------|-------|
| Filosofia | `#e8c547` |
| Tecnologia | `#38bdf8` |

When creating a new Index file, define `cor_graph` to match the domain's color.

## Enabled Obsidian Core Plugins

graph, backlinks, outgoing-link, properties, daily-notes, templates, bookmarks, bases, sync, file-recovery. The `slash-command` plugin is disabled.
