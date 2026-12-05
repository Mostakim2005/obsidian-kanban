# Architectural Decisions, Waivers & Landmines (`DECISIONS_AND_TRAPS.md`)
Records fork architecture decisions and performance/compatibility traps for `obsidian-kanban`. *(1-line trap pointers live in root `AGENTS.md`; implementation anchors live in `docs/ARCHITECTURE.md`.)*

## 1. Architectural Decisions

### Lazy Chunk Splitting & Deferred `MarkdownEditor`
* **Decision Maker:** Human
* **Rejected / Waived:** Eagerly bundling all Preact board UI, all locale packs, and settings panels into a single monolithic `main.js` and resolving `MarkdownEditor` during `onload`, plus unused `dataview`/`moment` runtime coupling.
* **Chosen:** Split runtime bundles into `kanban-board.chunk.js`, `kanban-settings.chunk.js`, and `kanban-locales.chunk.js` loaded asynchronously via `loadPluginChunkAsync`, and mount the Preact root + `MarkdownEditor` only when a board view opens.
* **Code Anchors:** `src/main.ts :: BOARD_CHUNK`, `src/core/chunk-loader.ts :: loadPluginChunkAsync`, `src/core/chunk-loader.ts :: clearLoadedChunks`

### Preserve Upstream MIT License & Build Compatibility
* **Decision Maker:** Human
* **Chosen:** Keep upstream MIT license (`LICENSE.md`) and `esbuild` + Less (`src/styles.less`) build pipeline intact for fork maintainability.

## 2. Engineering Traps

### Keep Heavy Chunks Out of `src/main.ts` Static Graph
* **Strict Rule:** Never introduce static imports from `src/chunks/*` or heavy board components into `src/main.ts` (use `import type` only); always load via `loadPluginChunkAsync` and call `clearLoadedChunks` on unload.
* **Code Anchors:** `src/main.ts :: SETTINGS_CHUNK`, `src/core/chunk-loader.ts :: clearLoadedChunks`

### Preserve `kanban-plugin` Frontmatter & Lossless Markdown Round-Trips
* **Strict Rule:** Never alter `frontmatterKey` or bypass `StateManager` when reading/writing board Markdown files.
* **Code Anchors:** `src/StateManager.ts :: StateManager`, `src/parsers/constants.ts :: frontmatterKey`
