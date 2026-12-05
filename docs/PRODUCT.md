# Product Intent & Feature Map (`PRODUCT.md`)
Permanent source of truth for `Obsidian Kanban` (`Mostakim2005/obsidian-kanban`, forked from `mgmeyers/obsidian-kanban`), a Markdown-backed Kanban board view for Obsidian optimized for fast startup via lazy chunk splitting. *(Implementation code anchors live in `docs/ARCHITECTURE.md`.)*

## 1. Core Vision & User Experience Intent
* **What This App Does:** Turns any Obsidian Markdown note marked with `kanban-plugin` frontmatter into an interactive drag-and-drop Kanban board with lanes, cards, dates, tags, search/filtering, and board-level settings—while keeping the underlying file plain, readable Markdown.
* **How It Must Feel to Use:** Instant Obsidian vault startup (thin `main.js` shell without eagerly loading Preact boards, locales, or `MarkdownEditor`), responsive drag-and-drop across lanes, and lossless Markdown persistence.

## 2. Active Features (Do Not Break)

### Markdown-Backed Kanban Board & Drag-and-Drop
* **User Intention:** Every board lane and card maps directly to Markdown headings and list items inside the host `.md` note so data stays portable and editable outside the board view.
* **Behavior:** `KanbanView` (`TextFileView`) mounts the Preact board lazily when opened and synchronizes edits through `StateManager`.
* **Code Anchors:** `src/KanbanView.tsx :: KanbanView`, `src/StateManager.ts :: StateManager`, `src/DragDropApp.tsx`

### Lazy Startup & Split Runtime Chunks
* **User Intention:** Opening an Obsidian vault with Kanban installed must not slow down app startup or load unused locales/settings code until needed.
* **Behavior:** Splits heavy runtime code into `kanban-board.chunk.js`, `kanban-settings.chunk.js`, and `kanban-locales.chunk.js`, resolves `MarkdownEditor` lazily on first board view, and loads settings/locales on demand.
* **Code Anchors:** `src/main.ts :: LazyKanbanSettingsTab`, `src/core/chunk-loader.ts :: loadPluginChunkAsync`

### Board & Global Settings, Date Pickers & Tag Colors
* **User Intention:** Customize date formats, tag colors, tag sorting, and metadata display per board or globally without breaking existing board frontmatter.
* **Code Anchors:** `src/Settings.ts`, `src/SettingsSchema.ts`, `src/settings/TagColorSettings.tsx`, `src/settings/DateColorSettings.tsx`
