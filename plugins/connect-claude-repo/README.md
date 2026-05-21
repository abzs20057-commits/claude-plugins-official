# connect-claude-repo

Connect Claude Code to the official Anthropic plugins repository and explore
the full Claude Code plugin marketplace.

## Overview

This plugin gives you a direct connection to the
[`claude-plugins-official`](https://github.com/anthropics/claude-plugins-official)
marketplace — 200+ plugins for Claude Code covering development tools,
productivity integrations, security scanners, design assistants, and more.

## Commands

### `/connect-claude-repo [category|search-term]`

Explore the official Claude Code plugin marketplace from within Claude Code.

- **No arguments** — shows a marketplace overview: plugin count, categories,
  and how to install
- **Category** — lists all plugins in that category (`development`,
  `productivity`, `security`, `design`, `data`)
- **Name or keyword** — searches plugin names and descriptions for matches

**Examples:**

```
/connect-claude-repo
/connect-claude-repo development
/connect-claude-repo security
/connect-claude-repo github
/connect-claude-repo typescript
```

## Skills

### Plugin Explorer

Claude will proactively help you find and install plugins when you ask about
the marketplace, mention wanting a plugin for a specific task, or ask "what
plugins are available". The skill knows the most popular plugins by category
and can guide you through installation.

## Installation

```
/plugin install connect-claude-repo@claude-plugins-official
```

## Installing Other Plugins

Once connected to the repository, install any plugin with:

```
/plugin install {plugin-name}@claude-plugins-official
```

Or browse interactively:

```
/plugin > Discover
```

## Contributing

To submit a plugin to the marketplace, use the
[plugin directory submission form](https://clau.de/plugin-directory-submission).

For plugin development guidance, install the `plugin-dev` plugin:

```
/plugin install plugin-dev@claude-plugins-official
```

## Author

Anthropic (support@anthropic.com)

## License

See `LICENSE`.
