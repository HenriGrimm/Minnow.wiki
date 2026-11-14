# Workspace shell

Use the workspace sidebar for navigation and thread history. Keep thread-level controls in the header and compose optional work surfaces into the side or bottom panel.

| Change | Start here |
| --- | --- |
| Workspace picker and route transitions | [workspace-gate.ts](https://github.com/HenriGrimm/Minnow/blob/main/src/os/workspace-gate.ts) and [router.ts](https://github.com/HenriGrimm/Minnow/blob/main/src/os/router.ts) |
| Sidebar, workspace actions, and footer | [graphite-workspace.ts](https://github.com/HenriGrimm/Minnow/blob/main/src/os/graphite-workspace.ts) and [graphite-workspace.css](https://github.com/HenriGrimm/Minnow/blob/main/src/styles/graphite-workspace.css) |
| App stage and chrome | [graphite-app-chrome.ts](https://github.com/HenriGrimm/Minnow/blob/main/src/os/graphite-app-chrome.ts) and [graphite-apps.css](https://github.com/HenriGrimm/Minnow/blob/main/src/styles/graphite-apps.css) |
| Side, bottom, and phone surfaces | [Surface registry](https://github.com/HenriGrimm/Minnow/blob/main/src/ui/surfaces/surface-registry.ts) and [panel layout](https://github.com/HenriGrimm/Minnow/blob/main/src/ui/surfaces/surfaces-column.ts) |
| Shared palette and foreground states | [tokens.css](https://github.com/HenriGrimm/Minnow/blob/main/src/styles/tokens.css) and [shell token aliases](https://github.com/HenriGrimm/Minnow/blob/main/src/styles/minnowos-tokens.css) |

When a new menu, dialog, or notification overlaps a native preview, register it as a [preview occluder](https://github.com/HenriGrimm/Minnow/blob/main/src/ui/preview-occlusion.ts). Check keyboard focus after opening, closing, and moving a panel. Check a thread with both panels visible and the narrow layout that presents a single surface as a sheet. See [Apps and routes](Contributor-Apps-And-Routes) for entry points.
