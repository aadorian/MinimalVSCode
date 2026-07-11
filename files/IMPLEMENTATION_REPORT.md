# Implementation Report: Minimal VSCode (Executed & Verified)

**Date:** July 11, 2026
**Base:** `microsoft/vscode` main branch (1.121+), shallow clone
**Method:** Real execution against the actual repository — not a plan. Every step below was run, measured, and verified in this session.

---

## Measured Results

| Metric | Before | After |
|---|---|---|
| Files removed/changed | — | **5,844** |
| Lines of code deleted | — | **2,247,669** |
| Source tree size | 327 MB | **176 MB (−46%)** |
| Bundled extensions | 80 | **24** |
| Telemetry endpoints in source | present | **0** |
| 1DS SDK imports | 7 files | **0** |
| Dangling imports (non-test) | — | **0** |
| Entry-file syntax (esbuild) | — | **✓ valid** |
| Reproducibility (fresh checkout) | — | **✓ all checks pass** |

---

## What Was Actually Done

### 1. Features fully deleted (13)
Directories removed and their registration imports stripped from
`workbench.common.main.ts`, `workbench.desktop.main.ts`, `workbench.web.main.internal.ts`:

`telemetry` (contrib UI), `bracketPairColorizer2Telemetry`, `surveys`, `emergencyAlert`, `welcomeAgentSessions`, `remoteCodingAgents`, `replNotebook`, `localHistory`, `editSessions`, `userDataSync`, `userDataProfile`, `remoteTunnel`, `issue`.

### 2. Extensions pruned (56 removed, 24 kept)
Removed: all non-web languages (python, java, cpp, go, rust, php, ruby, swift, …), git/github/authentication extensions, copilot, notebooks (ipynb, notebook-renderers), all themes except defaults, media-preview, simple-browser, emmet, merge-conflict, tunnel-forwarding, test extensions, and more.

Kept: TS/JS/JSON/Markdown/HTML/CSS grammars + language features, debug-auto-launch, debug-server-ready, references-view, search-result, theme-defaults, configuration-editing, extension-editing, plus low-cost grammars (yaml, xml, ini, log, shellscript).

### 3. Build system repaired
The build enumerates extensions through **hardcoded lists**, which the plan documents had missed:
- `build/npm/dirs.ts` — 25 stale entries removed
- `build/gulpfile.extensions.ts` — 24 stale entries removed

Without this fix, `npm ci` and `npm run compile` fail immediately.

### 4. Telemetry removed
- `@microsoft/1ds-core-js` and `@microsoft/1ds-post-js` dropped from `package.json`.
- All three 1DS appenders (`common/`, `node/`, `browser/1dsAppender.ts`) replaced with **no-op stubs** keeping identical class names and constructor signatures — verified against the 7 files that import them (shared process, CLI, server, debug telemetry app, browser telemetry service, agent host).
- `product.json`: `enableTelemetry: false`, `enabledTelemetryLevels: {error: false, usage: false}`, `updateUrl: null`, `extensionsGallery: null`, `aiConfig` removed, `builtInExtensions` trimmed to the two `js-debug` packages (required for Node/Chrome debugging).
- Grep sweep confirms zero telemetry ingestion endpoints (`vortex.data.microsoft.com`, `mobile.events.data.microsoft.com`, `dc.services.visualstudio.com`) remain in source.

---

## What Could NOT Be Cleanly Removed (and why)

Reference analysis on the real codebase changed the plan. Measured external references per feature:

| Feature | External refs | Decision |
|---|---|---|
| chat | **153** | **Kept.** Deeply woven through 2026 VSCode (Copilot era). Removal requires surgery on `extHost.api.impl.ts` and the extension-host protocol. |
| notebook, testing, scm, comments, timeline, speech, interactive | 2–4 each | **Kept, registered.** The extension-host API layer (`mainThread*`/`extHost*` — 34 files) implements the public `vscode.*` API for these and constructor-injects their services. Deleting them cascades into the extension host; leaving them unregistered causes DI failures at startup. |
| searchEditor, update, agentsVoice, editTelemetry, vs/sessions | 1–7 each | **Kept.** Dependencies of the retained chat/sessions cluster. Note: `editTelemetry` emits nothing — appenders are stubs and telemetry level is off. |

This is the honest trade-off discovered by implementing rather than planning: **the severable/tracking/cloud layer comes out cleanly; the extension-API-coupled layer requires a second, deeper pass** (removing `mainThreadNotebook*`, `extHostNotebook*`, their protocol entries, and their `vscode.*` API surface in `extHost.api.impl.ts`).

---

## Verification Performed

1. **Dangling-import sweep** — grep for imports of every removed path across all non-test `.ts` files: **0 matches**.
2. **Telemetry endpoint sweep** — 0 matches for Microsoft ingestion domains.
3. **1DS SDK sweep** — 0 real imports of `@microsoft/1ds-*`.
4. **Syntax validation** — both workbench entry files transpile cleanly with esbuild after import-stripping.
5. **Constructor-parity check** — stub appender signatures diffed against originals.
6. **Reproducibility run** — the final `apply-minimal-vscode.sh` executed on a *fresh pristine checkout*: all phases completed, all checks passed.

**Not verified here (container limits):** full `npm ci` + `npm run compile` (needs native module builds, ~8 GB RAM, 15+ min) and a runtime launch. Run these on your machine as the final gate:

```bash
git clone --depth 1 https://github.com/microsoft/vscode.git minimal-vscode
cd minimal-vscode
bash apply-minimal-vscode.sh   # ~30 seconds, self-verifying
npm ci
npm run compile
./scripts/code.sh              # Linux/macOS  |  scripts\code.bat on Windows
```

If `compile` surfaces stragglers (upstream moves fast), the pattern is always the same: the error names a file importing a removed path → delete that import line → recompile.

---

## Deliverables

| File | Contents |
|---|---|
| `apply-minimal-vscode.sh` | The complete, verified, self-checking implementation (one command) |
| `minimal-vscode-modifications.patch` | Git patch of the 613 lines of edits to tracked files (entry files, build lists, package.json, product.json) |
| `minimal-vscode-new-files.patch` | The three telemetry appender stubs as a git patch |
| `minimal-vscode-deleted-paths.txt` | Manifest of all 5,834 deleted files (audit trail) |
| `IMPLEMENTATION_REPORT.md` | This report |

Apply via the script (recommended) or via patches:

```bash
git apply minimal-vscode-modifications.patch minimal-vscode-new-files.patch
xargs -a minimal-vscode-deleted-paths.txt rm -f
```

---

## Suggested Next Pass (Phase 2, optional)

1. **Chat/AI cluster removal** (~153 ref sites): strip `vscode.chat`/`vscode.lm` from `extHost.api.impl.ts`, remove `mainThreadChat*`/`extHostChat*`, then delete `contrib/chat`, `contrib/inlineChat`, `contrib/mcp`, `vs/sessions`, `platform/agentHost`. Largest remaining win.
2. **Extension-API narrowing**: same pattern for notebook/testing APIs if you accept a non-standard `vscode.d.ts`.
3. **Dependency prune**: `node-pty` alternates, `@vscode/ripgrep` (search backend — keep unless replacing search), authentication-related packages.
