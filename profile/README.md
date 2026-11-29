<h1 align="center">Runelay Ecosystem</h1>

<p align="center">
  Open-source, self-hosted tools for people who work with AI agents.
</p>

<p align="center">
  Runelay is a small ecosystem of projects that share one idea: your agents should run on your infrastructure, with your accounts, your context and your rules. Each piece works on its own, and together they connect the tools, memory and skills your agents need, all under your control.
</p>

<p align="center">
  <img src="./assets/ecosystem.webp" alt="A quick tour of the Runelay ecosystem: connect your accounts once, share memory and skills across agents and the runelay dashboard" width="100%" />
</p>

<p align="center">
  <a href="https://runelay.com">Website</a> ·
  <a href="https://docs.runelay.com">Docs</a> ·
  <a href="https://github.com/runelay/runelay">GitHub</a> ·
  <a href="https://scrunny.runelay.com">Scrunny</a> ·
  <a href="https://x.com/userunelay">X</a>
</p>

## [runelay](https://github.com/runelay/runelay)

A self-hosted MCP gateway: one endpoint for every account, skill and memory your agents use.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/runelay-dark.webp" />
    <img src="./assets/runelay-light.webp" alt="runelay dashboard: connected accounts, tool calls per agent and recent activity" width="100%" />
  </picture>
</p>

Connect Linear, GitHub, Notion, Supabase and the rest once, on your own server. Claude Code, Codex, Cursor, Antigravity and Grok all see the same tools and the same context. runelay runs no model: your agent thinks, runelay is where it finds tools and context.

- **Connect once**: curated MCP servers with one-click OAuth, plus any remote MCP, local MCP or OpenAPI spec.
- **Shared memory**: linked, versioned notes. What one agent learns, all of them know.
- **Skills that travel**: your `SKILL.md` folders, searchable and served on demand.
- **Migrate in one command**: `runelay migrate` brings MCP servers, memories, skills and instructions from Claude Code, Codex, Cursor, Grok, Gemini and OpenCode.
- **One key per agent**, every call audited, revoke one without touching the others.
- **Yours**: one Docker container or the desktop app for Mac, Windows and Linux. SQLite, web dashboard, MIT.

```sh
curl -fsSL runelay.com/install | sh
```

## [scrunny](https://github.com/runelay/scrunny)

Native macOS screenshots for you and your agents.

<p align="center">
  <img src="./assets/scrunny.webp" alt="The Scrunny library: a folder per app on top, the list of captures below" width="100%" />
</p>

Press ⌘⇧4 and the screenshot is already on your clipboard, framed on a background, with no window to open. Through MCP, your agents take, find, name and organize screenshots in the same library.

- **One shortcut**: select, paste. A thumbnail confirms the copy without taking focus.
- **Editor when you want it**: arrows, shapes, pen, text, pixelate, backgrounds and layouts for posts on X.
- **A library that sorts itself**: a folder per app in `~/Pictures/Scrunny`, search by name or by the text inside the image.
- **Agents over MCP**: Claude Code, Codex and Cursor take screenshots of a window, a region or the screen, and search, rename, move and clean up.
- **Light**: a tiny native Swift binary in the menu bar, on-device, no account, MIT.

```sh
curl -fsSL scrunny.runelay.com/install | sh
```
