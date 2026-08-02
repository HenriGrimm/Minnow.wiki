# Contributing to Minnow

Documentation for cloning the repo, running from source, testing, and understanding the architecture. End-user help lives in [`../manual/`](https://github.com/HenriGrimm/Minnow/blob/main/documentation/manual/) (in-app **?** wiki).

## Start here

| Doc | What it covers |
|-----|----------------|
| [setup-from-source.md](Contributor-Setup-From-Source) | Clone, `npm install`, providers, `npm start`, dev variants, health checks |
| [commands.md](Contributor-Commands) | npm scripts, headless CLI, test suites, environment variables |
| [architecture.md](Contributor-Architecture) | SPA, tool server, Electron shell, agent layer — orientation before `context.md` |
| [apps-and-routes.md](Contributor-Apps-And-Routes) | App registry, hash routes, release gate, per-app internals |

## Deep dives

| Doc | What it covers |
|-----|----------------|
| [orchestrate-board-testing.md](Contributor-Orchestrate-Board-Testing) | `test:board`, fake model, seed board, board-log invariants, harness layout |
| [accessibility-audit.md](Contributor-Accessibility-Audit) | Keyboard-first checklist, focus, screen readers, contrast regression |
| [lan-companion.md](Contributor-Lan-Companion) | LAN pairing, security boundary, companion layout (MIN-393) |

## Related references

| Resource | Role |
|----------|------|
| [`../context.md`](Developer-Reference) | Authoritative technical reference — APIs, stores, every subsystem |
| [`../maintainer/`](https://github.com/HenriGrimm/Minnow/blob/main/documentation/maintainer/) | Releases, signing, settings inventory, wiki publishing |
| [`../design-system/`](https://github.com/HenriGrimm/Minnow/blob/main/documentation/design-system/) | `--mn-*` tokens, primitives, themes |
| [`../plugins/tool-authoring.md`](Plugins-Tool-Authoring) | Local tool plugins in `~/.minnow/tools/` |
| [`../agent-packs/README.md`](Agent-Packs) | Portable prompt/agent bundles |
| [`../../AGENTS.md`](https://github.com/HenriGrimm/Minnow/blob/main/AGENTS.md) | Orientation for AI coding agents |
| [`../../DESIGN.md`](https://github.com/HenriGrimm/Minnow/blob/main/DESIGN.md) | Visual design rules |
| [`../../PRODUCT.md`](https://github.com/HenriGrimm/Minnow/blob/main/PRODUCT.md) | Product principles |

Full documentation index: [`../README.md`](_Home).
