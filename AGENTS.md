# AGENTS.md

Project overview, product thesis, architecture, and repo conventions live in
[`CLAUDE.md`](CLAUDE.md), [`README.md`](README.md), and
[`CONTRIBUTING.md`](CONTRIBUTING.md). Read those first. Standard scripts live in
the root [`package.json`](package.json) and each workspace's `package.json`.

## Cursor Cloud specific instructions

The update script (run on VM startup) only installs dependencies with
`pnpm install`. Everything below is what you still need to know to build, run,
and test after that.

### Build `@mindbase/core` before anything else

`@mindbase/core`'s `package.json` `main` points at `./dist/index.js`, so every
dependent (`apps/server`, `apps/mcp`, `apps/web`, `apps/cli`) resolves it from
its **built output**, not source. A fresh checkout has no `dist/`, so the
server/MCP/web will fail to run or typecheck until you build core:

```bash
pnpm --filter @mindbase/core build   # tsc -> packages/core/dist
```

`dist/` is gitignored and is not guaranteed to persist between sessions, so
re-run this after a fresh boot (and after editing `packages/core` types) before
typechecking or running dependents. Build order is core → (mcp | web | server).

### Run the app (web UI + API, port 4321)

`apps/server` (Express) serves the API **and** the pre-built `apps/web` bundle
at http://localhost:4321. So building the web bundle once is required for the
served UI:

```bash
pnpm --filter @mindbase/web build              # apps/web/dist (served by the server)
pnpm --filter @mindbase/server dev             # tsx watch, http://localhost:4321
```

For frontend hot-reload development instead, run the Vite dev server
(`pnpm --filter @mindbase/web dev`, port 5173) alongside the API server — Vite
proxies `/api` to `http://localhost:4321`, so both must be running.

Data lives under `~/mindbase-data` (override with `MINDBASE_DATA_DIR`). On first
boot the server auto-scaffolds a legacy **v1** `default` project.

### Gotcha: create projects via the MCP tool, not the web `POST /api/projects`

The web UI's `POST /api/projects` (and the auto-scaffolded `default` project)
produce a **legacy v1 layout** (`wiki/notes`, `wiki/sources`). The tree and ops
routes reject v1 with `V1_LAYOUT_UNSUPPORTED`, so those projects look broken in
the UI. To get a working **v2** project (README.md, context.md,
`sources/contributors/`, `logs/`), scaffold it with the MCP `mindbase_init_project`
tool (or the Claude Code plugin `/mb:init`), then switch to it
(`POST /api/projects/switch`). `detectLayoutVersion` treats a project as v2 only
if a root `README.md` exists.

The MCP server is the primary product surface. Drive it over stdio JSON-RPC
against `apps/mcp/dist/cli.js --data-dir <dir>` (build it first with
`pnpm --filter mindbase-mcp build`). The core loop is
`mindbase_init_project` → `mindbase_contribute` → `mindbase_status`.

Minor UI note: after adding a note via the web quick-capture (Ctrl+I / Cmd+I),
the currently open contributor file does not live-refresh — reload to see the
new entry. It is persisted regardless.

### Lint / test / build commands

There is no ESLint config; "lint" is TypeScript strict typechecking.

| Task | Command | Notes |
|---|---|---|
| Typecheck (lint) | `pnpm -r typecheck` | Build core first |
| Test core | `pnpm --filter @mindbase/core test` | vitest, ~600 tests |
| Test server | `pnpm --filter @mindbase/server test` | vitest + supertest |
| Test MCP | `pnpm test:mcp` | stdio JSON-RPC smoke tests; needs `mindbase-mcp` built |
| Build web | `pnpm --filter @mindbase/web build` | tsc -b && vite build |
| Build MCP | `pnpm --filter mindbase-mcp build` | tsup |
