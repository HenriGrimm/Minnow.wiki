# Minnow manual

Minnow is a full agentic development workspace that runs on your own computer: editor, agents, terminal, git, issues, planning, knowledge, and local model hosting in one app. It talks to models you host yourself — LM Studio, Ollama, `llama-server`, or any OpenAI-compatible endpoint — and it can also talk to cloud APIs if you give it a key. Either way, your chats, notes, files, and credentials stay in a folder on your disk. Nothing is uploaded to Minnow's authors, and there is no telemetry — an arrangement that was once unremarkable and is now, apparently, a feature.

You open a project folder and land in **Code**, with your files and editor beside chat. Existing project conversations stay selected; empty chats show the hub to start building. **Dashboard** brings project goals, issues, agent work, reviews, and merges together. Five surfaces support that work from the app rail — **Source Control**, **Models**, **Brain**, **Issues**, and **Scheduler** — plus **Settings** from the menubar. The same assistant and tool set back all of them, which is the part that matters: an issue the agent files, a branch it makes, and a note it writes all refer to the same project, without you carrying anything between windows.

This manual covers the packaged app you install from GitHub Releases. If you build from source, everything here still applies, plus the developer setup notes in the [GitHub Wiki](https://github.com/HenriGrimm/Minnow/wiki).

## Start here

If you have five minutes, do these three things in order:

1. [Install Minnow](Manual-Get-Started-Install) and let it open.
2. [Connect a model](Manual-Get-Started-Connect-A-Model) — without one, the model picker stays empty and nothing can answer you.
3. [Send your first chat](Manual-Get-Started-First-Chat) and approve your first tool call.

After that, [How Minnow works](Manual-Concepts-How-Minnow-Works) is the page that makes the rest of the product make sense.

## Finding help while you work

The **?** button in the menubar opens this manual inside Minnow. Press **Ctrl+K** / **Cmd+K** while it is open to jump to search. Pages match the version you have installed.

Chat can also read this manual. In **General** mode (and during first-run onboarding) the assistant has three read-only tools — `minnow_docs_search`, `minnow_docs_read`, `minnow_docs_list` — so you can ask "how do I point Minnow at Ollama?" and get an answer with a page citation instead of a guess.

Press **?** anywhere outside a text field for the keyboard shortcut sheet.

**Brain is not this manual.** Brain is your own wiki, and you can edit it. This manual ships with the build and is read-only. See [Wiki and Brain](Manual-Reference-Wiki-And-Brain) if the two get confused.

## Everything in this manual

### Get started

- [Install and first launch](Manual-Get-Started-Install) — installers, SmartScreen, updates, the system tray
- [Connect a model](Manual-Get-Started-Connect-A-Model) — LM Studio, Ollama, local serve, cloud APIs, routing
- [Costs and providers](Manual-Get-Started-Costs-And-Providers) — pricing, subscriptions, free options, and local hardware compared
- [Your first chat](Manual-Get-Started-First-Chat) — workspace picker, Code chat, approving a tool

### Core concepts

- [How Minnow works](Manual-Concepts-How-Minnow-Works) — the shell, the tool server, what is local, what is not
- [Modes](Manual-Concepts-Modes) — what General, Build, Plan and Debug actually change
- [Tools and permissions](Manual-Concepts-Tools-And-Permissions) — the approval strip, Off/Ask/Full, the workspace boundary
- [Context, memory, and rules](Manual-Concepts-Context-And-Memory) — the context ring, Brain memory, standing rules

### Chat

- [Working in chat](Manual-Chat-Chatting) — attachments, dictation, queueing, steering, stopping, undo, branches
- [Agent conversations](Manual-Chat-Persistent-Agent-Chats) — saved child chats, per-agent models, requests and messages between chats
- [Skills and slash commands](Manual-Chat-Skills-And-Commands) — `/` skills, the Skills Library, `/goal`, `/loop`

### Apps

- [Code](Manual-Apps-Code) — editor, terminal, git, dev servers, preview: the surface you work in
- [Source Control Center](Manual-Apps-Code#source-control-center) — changes, history, branches, stashes, worktrees, pull requests, CI
- [Apps overview](Manual-Apps-Overview) — Code and the surfaces around it, and how each one opens
- [Models](Manual-Apps-Models) — downloads, local serving, providers, routing, sampler, usage
- [Issues](Manual-Apps-Issues) — list, board, agent triage
- [Brain](Manual-Apps-Brain) — your wiki, memories, ingest, and code index
- [Scheduler](Manual-Apps-Scheduler) — interval and cron jobs
- [Settings](Manual-Apps-Settings) — the full map of every settings section

### Orchestrate

- [Orchestrate boards](Manual-Orchestrate-Boards) — turn a plan into a kanban board that agents work through
- [Agents, sub-agents, and packs](Manual-Orchestrate-Agents) — work agents, delegation, autopilot, watchdog

### Extend Minnow

- [Plugins](Manual-Plugins) — create, install and manage tools, connections, panels and skills

- [Integrations](Manual-Extend-Integrations) — MCP servers, language servers, browser automation, webhooks, search
- [Connect other agents to Minnow](Manual-Extend-Mcp-Hub) — use Issues, Brain, and the manual through MCP
- [Voice](Manual-Extend-Voice) — dictation and spoken replies
- [Use Minnow on your phone](Manual-Extend-Companion) — connect a phone or tablet, at home or anywhere

### Reference

- [Keyboard shortcuts](Manual-Reference-Keyboard-Shortcuts)
- [Where your data lives](Manual-Reference-Configuration) — Minnow home, its layout, `MINNOW_HOME`
- [Backup and restore](Manual-Reference-Backup-And-Restore) — one-file backups, scheduled snapshots, moving to a new computer
- [Privacy and security](Manual-Reference-Privacy-And-Security) — what leaves your machine, and what stops it
- [Troubleshooting](Manual-Reference-Troubleshooting)
- [Glossary](Manual-Reference-Glossary)
- [Wiki and Brain](Manual-Reference-Wiki-And-Brain)
- [Roadmap](Manual-Reference-Roadmap)
