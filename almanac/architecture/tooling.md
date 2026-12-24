---
title: Tooling
summary: "Documents the tooling stack layered on top of the static HTML page: GitNexus, SonarQube, gitleaks, OpenWiki, and the chrome-devtools-live MCP server."
topics: [architecture, tooling]
sources:
  - id: agents-md
    type: file
    path: AGENTS.md
  - id: sonar-project
    type: file
    path: sonar-project.properties
  - id: pre-commit-config
    type: file
    path: .pre-commit-config.yaml
  - id: gitnexus-meta
    type: file
    path: .gitnexus/gitnexus.json
  - id: gitnexus-run
    type: file
    path: .gitnexus/run.cjs
  - id: openwiki-ignore
    type: file
    path: .openwikiignore
  - id: mcp-json
    type: file
    path: .mcp.json
  - id: opencode-json
    type: file
    path: opencode.json
---

# Tooling

The repository layers several tooling integrations on top of the static HTML page. These tools provide code intelligence, static analysis, secret scanning, and documentation generation without requiring a build step or framework.

## GitNexus

GitNexus provides code intelligence for the repository. It indexes the codebase into a knowledge graph, enabling symbol-level queries, impact analysis, and dependency tracing.

### Index State

The index stores the repository as a knowledge graph of symbols (nodes) and their relationships (edges). Node and edge counts drift as files are added or changed, so they are not pinned here. The index is stored in `.gitnexus/` and refreshed by running `node .gitnexus/run.cjs analyze --index-only` from the repository root[@gitnexus-meta].

### Runner Script

The `.gitnexus/run.cjs` file is a self-contained CJS script that resolves the best available command-line runner at execution time[@gitnexus-run]. It walks a version-gated ladder:

1. A globally installed `gitnexus` on PATH (best — no install step)
2. npm 11+ with `pnpm` on PATH → `pnpm --allow-build=… dlx` (avoids the npx arborist crash and the pnpm 10+ ignored-build-script failure)
3. npm 11+ without `pnpm` but with `bunx` → `bunx`
4. npm < 11 with `npm` on PATH → `npx`
5. `pnpm` only → `pnpm --allow-build=… dlx`
6. a bun-only machine (npm, npx, pnpm all absent) → `bunx`
7. last resort → `npx`

The ladder is version-gated because a Node toolchain is no longer assumed: on a bun-only machine every Node-based rung resolves to `npx`, which cannot run, so the two `bunx` rungs were added. Each `bunx` rung gates on `bunx` actually running, not merely existing on PATH. The `--allow-build` flags must precede the `dlx` token, because pnpm < 10.14 parses flags placed after `dlx` as package specs. PATH detection is spawn-free.

The script is regenerated on every `gitnexus analyze` run and is gitignored via `.git/info/exclude` (local-only, not `.gitignore`), so the ignore does not travel with the repo.

### Integration

AGENTS.md documents the GitNexus integration, specifying when to run impact analysis before edits, how to detect changes before commits, and which MCP resources to query for codebase context[@agents-md].

## SonarQube

Static analysis is configured via `sonar-project.properties`[@sonar-project]:

- **Project key:** `measurecamp_madrid_2025`
- **Project name:** `jrodeiro5/measurecamp_madrid_2025`
- **Source directory:** `.` (current directory)
- **Exclusions:** `**/node_modules/**`, `**/__pycache__/**`, `**/*.pyc`, `**/.venv/**`, `**/venv/**`, `**/dist/**`, `**/build/**`, `**/vendor/**`, `openwiki/**`

The `openwiki/` directory is excluded from analysis. No generated output currently exists; the exclusion is configured for when OpenWiki runs.

## Pre-commit Hook

A gitleaks pre-commit hook scans staged changes for secrets before each commit. It is configured in `.pre-commit-config.yaml` and runs `gitleaks protect --staged --verbose` on the system[@pre-commit-config].

## OpenWiki

OpenWiki is configured for this repository via `.openwikiignore`[@openwiki-ignore], which lists the paths to skip. No `openwiki/` directory exists — the generated documentation was never produced or was removed — so there is no generated output to cite. If OpenWiki runs, its generated pages should be treated as untrusted until verified against the code.

No scheduled CI workflow exists in this repository. The `.github/workflows/` directory is empty.

## MCP Server

The repository enables a single MCP server, `chrome-devtools-live`, in both `.mcp.json`[@mcp-json] and `opencode.json`[@opencode-json]: `pnpm dlx chrome-devtools-mcp@1.9.0 --autoConnect`. It attaches to the running Google Chrome with its real profile and cookies rather than spawning a headless instance, so it is a browser-automation convenience for frontend work, not a build dependency. `.mcp.json` is gitignored and local-only.

## Related Pages

- For understanding the HTML page these tools operate on, see [Page Structure](../architecture/page-structure).
- For the decision to ship that page as a single static HTML file, see [Static HTML Choice](../decisions/static-html-choice).
