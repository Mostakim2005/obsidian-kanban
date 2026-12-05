# Project Operating Instructions (`AGENTS.md`)
> **Scope:** Repo-specific facts only (inherits universal workflow from global `AGENTS.md` — never duplicate it here).

## 1. Run & Recover (Quickstart for Humans & Low-Quota Models)
* **Build Plugin & Chunks:** `npm run build` *(`node esbuild.config.mjs production`, emits `main.js`, `styles.css`, and `kanban-{board,locales,settings}.chunk.js`)*
* **Type Check & Lint:** `npm run typecheck` (`tsc --noEmit`) | `npm run lint` (`eslint ./src/**/*.{ts,tsx}`)
* **Watch / Dev Mode:** `npm run dev`
* **If Broken:** Run `npm run typecheck`, `npm run lint`, `npm run build`, and `python scripts/validate-repo.py`; check Section 5 traps and `docs/DECISIONS_AND_TRAPS.md` before changing code.

## 2. Repository Identity & Stack
* **Project Name:** Obsidian Kanban (`obsidian-kanban`)
* **Verification Mode:** `[GitHub-First (Remote Configured)]` — `https://github.com/Mostakim2005/obsidian-kanban` (forked from upstream `mgmeyers/obsidian-kanban`, MIT License), authoritative runner `.github/workflows/ci.yml`
* **Runtime / Language:** Node.js 22+, TypeScript 5.3, Preact 10 (`@preact/compat`), Less (`esbuild-plugin-less`), `esbuild`
* **Framework / Host:** Obsidian Plugin API (`obsidian`), custom `TextFileView` (`KanbanView`) backed by Markdown notes with `kanban-plugin` frontmatter
* **Target OS / Build Output:** Cross-platform Obsidian plugin (`main.js`, `manifest.json`, `styles.css`, and lazy `kanban-*.chunk.js` files)
* **Shared Libraries & Local Ports:** None (in-process Obsidian plugin)
* **Integrates With:** Obsidian Markdown notes (`kanban-plugin: board` frontmatter), `obsidian-daily-notes-interface`, and Obsidian workspace leaves

## 3. Verification & Build Commands
* **Format & Lint:** `npm run lint` (`eslint ./src/**/*.{ts,tsx}`)
* **Static Type Check:** `npm run typecheck` (`tsc --noEmit`)
* **Build & Smoke Test:** `npm run build` (`node esbuild.config.mjs production`)
* **Structure & Hygiene:** `python scripts/validate-repo.py`

## 4. Repository Layout
* `src/main.ts` — Plugin lifecycle, `monkey-around` leaf/view hooks, lazy chunk orchestration (`BOARD_CHUNK`, `SETTINGS_CHUNK`, `LOCALES_CHUNK`), and `LazyKanbanSettingsTab`
* `src/KanbanView.tsx` & `src/StateManager.ts` — `KanbanView` (`TextFileView`), board state management, and Markdown AST synchronization (`src/parsers/parseMarkdown.ts`)
* `src/chunks/` & `src/core/chunk-loader.ts` — Lazy-loaded CJS runtime chunks (`board.ts`, `settings.ts`, `locales.ts`)
* `src/components/`, `src/dnd/`, `src/settings/`, `src/helpers/` — Preact UI components, drag-and-drop (`DragDropApp.tsx`), settings schemas, and date/tag helpers
* `scripts/` — `validate-repo.py` and `report-ci-failure.py` (shared Agents Framework CI helpers)
* `docs/` — `PRODUCT.md` (Intent), `DECISIONS_AND_TRAPS.md` (Choices & Traps), `ARCHITECTURE.md` (Execution)

## 5. Critical Trap Warnings (1-Line Pointers)
*(Full rationale and `file :: symbol` anchors live in `docs/DECISIONS_AND_TRAPS.md`.)*
* **Lazy Chunk Lifecycle:** Never statically import heavy board, settings, or locale chunks into `src/main.ts`; always load via `loadPluginChunkAsync` and release via `clearLoadedChunks` on unload.
* **Markdown-Backed Board Integrity:** Preserve `kanban-plugin` frontmatter key (`frontmatterKey`) and lossless Markdown AST round-tripping in `StateManager`.
* **Deferred `MarkdownEditor` Resolution:** Never resolve `MarkdownEditor` eagerly at plugin `onload`; resolve lazily when a board view opens.
