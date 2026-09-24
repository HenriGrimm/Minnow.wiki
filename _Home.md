> This wiki is generated from the Minnow repository. Use the in-app **?** button for help that matches your installed version.

# Minnow documentation

Everything written down about Minnow — the free and open source, full agentic development workspace — in one index.

## Using Minnow

In-app help: menubar **?** → `#/wiki` ( **`documentation/manual/`** plus roadmap). GitHub Wiki: full tree including **contributor/**, **context.md**, and maintainer runbooks.

| Doc | What's in it |
|-----|--------------|
| [Minnow manual](User-Manual) | Install, Code, chat, shortcuts, data, troubleshooting (canonical for users, describes what ships today). |
| [Roadmap](Roadmap) | Active direction and what is still being built (also in-app). |
| [Guides index](Guides) | Redirect stubs for stable GitHub links → manual or contributor. |

## Building & contributing

| Doc | What's in it |
|-----|--------------|
| [Contributor index](Contributor) | Setup from source, commands, architecture, board testing, a11y, LAN. |
| [Setup from source](Contributor-Setup-From-Source) | Clone, install, providers, `npm start`, dev variants. |
| [Commands](Contributor-Commands) | Every npm script, headless CLI, test suites, environment variables. |
| [Architecture](Contributor-Architecture) | The three processes, SPA, tool server, agent layer. |
| [context.md](Developer-Reference) | Complete technical reference: every subsystem, API, and store. |
| [Plugin authoring](Manual-Plugins) | Package tools, connections, panels and skills; live installation and lifecycle. |
| [Tool authoring](Plugins-Tool-Authoring) | Local tool plugins for `~/.minnow/tools/`. |
| [Agent packs](Agent-Packs) | Bundle prompts and agents for sharing. |
| [Design system](Design-System) | `--mn-*` tokens, primitives, themes. |
| [DESIGN.md](https://github.com/HenriGrimm/Minnow/blob/main/DESIGN.md) | Palette, typography, elevation, component rules. |
| [PRODUCT.md](https://github.com/HenriGrimm/Minnow/blob/main/PRODUCT.md) | Who it's for, design principles. |
| [AGENTS.md](https://github.com/HenriGrimm/Minnow/blob/main/AGENTS.md) | Orientation for AI coding agents in this repo. |

## Maintaining Minnow

| Doc | What's in it |
|-----|--------------|
| [Maintainer index](https://github.com/HenriGrimm/Minnow/blob/main/documentation/maintainer/) | Release, signing, wiki publishing, settings inventory. |
| [Releasing](Maintainer-Releasing) | Versioning, packaging, auto-update feed. |
| [Release notes](https://github.com/HenriGrimm/Minnow/blob/main/documentation/releases/) | Per-version notes for GitHub (`v0.0.1.md`, `v0.0.2.md`, …). |
| [macOS signing](Maintainer-Macos-Signing) | Notarization and entitlements. |
| [Wiki publishing](Maintainer-Wiki-Publishing) | GitHub Wiki staging from `documentation/`. |
| [Settings reference](Maintainer-Settings-Reference) | Exhaustive settings and env inventory. |
| [Prompt ownership matrix](Maintainer-Prompt-Ownership-Matrix) | Who owns which prompts. |

## Working folders

Inputs to tools and agents — not primary reading:

- [`plans/`](https://github.com/HenriGrimm/Minnow/blob/main/documentation/plans/) — feature plans (Plan mode writes under `documentation/plans/` in your workspace too).
- [`schemas/`](https://github.com/HenriGrimm/Minnow/blob/main/documentation/schemas/), [`templates/`](https://github.com/HenriGrimm/Minnow/blob/main/documentation/templates/), [`specs/`](https://github.com/HenriGrimm/Minnow/blob/main/documentation/specs/) — JSON schemas and scaffolding.
- [`memory/`](https://github.com/HenriGrimm/Minnow/blob/main/documentation/memory/), [`MEMORY.md`](https://github.com/HenriGrimm/Minnow/blob/main/documentation/MEMORY.md) — curated notes for agents on Minnow itself.
- [`archive/`](https://github.com/HenriGrimm/Minnow/blob/main/documentation/archive/) — migration snapshots and shipped one-off plans.
- [`images/`](https://github.com/HenriGrimm/Minnow/blob/main/documentation/images/) — README screenshots.
