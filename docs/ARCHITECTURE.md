# System Architecture (`ARCHITECTURE.md`)
How `obsidian-kanban` fulfills `docs/PRODUCT.md` intent: a thin Obsidian plugin shell (`src/main.ts`) that lazily loads Preact board, settings, and locale chunks on demand while `StateManager` synchronizes `KanbanView` with plain Markdown notes. *(Verification commands live in root `AGENTS.md`.)*

## 1. High-Level System Overview

```mermaid
flowchart LR
    classDef startNode fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff
    classDef processNode fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef outputNode fill:#15803d,stroke:#14532d,color:#ffffff

    Main["src/main.ts (Thin Shell)"]:::startNode -->|"loadPluginChunkAsync"| Chunks["kanban-{board,settings,locales}.chunk.js"]:::processNode
    Main -->|"TextFileView"| View["KanbanView (Preact + DragDropApp)"]:::processNode
    View <-->|"bidirectional AST sync"| State["StateManager + parseMarkdown"]:::processNode
    State <-->|"read/write Markdown"| Note[("Vault .md Board Note")]:::outputNode
```

## 2. Core Subsystems & Code Anchors

### Thin Shell & Lazy Chunk Loader
* **Overview:** Registers the `kanban` view type, settings tab (`LazyKanbanSettingsTab`), commands, and workspace leaf wrappers (`monkey-around`) while deferring board/settings/locale JS evaluation until actually opened.
* **Code Anchors:**
  * `src/main.ts :: LazyKanbanSettingsTab`
  * `src/core/chunk-loader.ts :: loadPluginChunkAsync`
  * `src/core/chunk-loader.ts :: clearLoadedChunks`

### Board View & Markdown State Engine
* **Overview:** Renders the Preact Kanban board inside Obsidian's `TextFileView` (`KanbanView`) and parses/serializes Markdown headings, list items, dates, and tags via `StateManager`.
* **Code Anchors:**
  * `src/KanbanView.tsx :: KanbanView`
  * `src/StateManager.ts :: StateManager`
  * `src/parsers/constants.ts :: frontmatterKey`
