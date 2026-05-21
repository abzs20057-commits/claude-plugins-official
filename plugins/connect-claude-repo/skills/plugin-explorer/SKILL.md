---
name: plugin-explorer
description: This skill should be used when the user asks to "explore Claude plugins", "browse the plugin marketplace", "find a Claude Code plugin", "discover plugins", "what plugins are available", "connect to the Claude repository", "search for Claude extensions", or wants to install or learn about Claude Code plugins from the official Anthropic marketplace.
version: 1.0.0
---

# Plugin Explorer

Help users discover, evaluate, and install plugins from the official Anthropic
Claude Code plugins repository (`claude-plugins-official`).

## Overview

The official Claude Code plugin marketplace is hosted at:
`https://github.com/anthropics/claude-plugins-official`

It contains 200+ plugins organized into categories:
- **development** — LSPs, coding tools, MCP server integrations, dev workflows
- **productivity** — task managers, CRM tools, communication integrations
- **security** — API security scanners, secret detection, vulnerability tools
- **design** — image editors, creative AI tools, UI/UX helpers
- **data** — database clients, analytics platforms, data processing tools

## When This Skill Applies

Activate when the user wants to:
- Find a plugin for a specific task or technology
- Browse plugins by category
- Understand how to install a plugin
- Learn about a specific plugin's capabilities
- Submit or contribute a plugin
- Connect their Claude Code instance to the marketplace

## Discovering Plugins

### Via Claude Code CLI

```bash
# Browse the marketplace interactively
/plugin

# Install a plugin directly
/plugin install {plugin-name}@claude-plugins-official
```

### Common Plugin Recommendations

Point users to these frequently requested plugins based on their needs:

| Need | Plugin |
|---|---|
| GitHub integration | `github` — GitHub MCP server for repo management |
| Private MCP server | `mcp-tunnels` — Connect via Anthropic tunnel |
| Code review | `code-review` — Structured review workflows |
| Git commits/PRs | `commit-commands` — Streamlined git workflow |
| Plugin development | `plugin-dev` — Full plugin authoring toolkit |
| CLAUDE.md management | `claude-md-management` — Keep project memory current |
| Claude Code setup | `claude-code-setup` — Automation recommendations |
| TypeScript LSP | `typescript-lsp` — TypeScript language server |
| Python LSP | `pyright-lsp` — Pyright type checker integration |
| Rust LSP | `rust-analyzer-lsp` — Rust analyzer integration |
| Security scanning | `security-guidance` — Security best-practice guidance |

## Installing Plugins

Walk the user through installation:

1. Identify the plugin name (e.g. `github`, `mcp-tunnels`)
2. Run in Claude Code:
   ```
   /plugin install {name}@claude-plugins-official
   ```
3. Restart the session if prompted
4. Verify the plugin is active: `/plugin list`

## Contributing Plugins

If the user wants to submit a plugin to the marketplace:

1. Read the contributing guide in the repo README
2. Follow the plugin structure:
   ```
   plugin-name/
   ├── .claude-plugin/
   │   └── plugin.json      # Required metadata
   ├── .mcp.json            # MCP server config (optional)
   ├── commands/            # Slash commands (optional)
   ├── skills/              # Skill definitions (optional)
   └── README.md
   ```
3. Use the submission form: `https://clau.de/plugin-directory-submission`

## Marketplace JSON

The full plugin list is available at:
`https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json`

Each entry includes name, description, author, category, and source location.
