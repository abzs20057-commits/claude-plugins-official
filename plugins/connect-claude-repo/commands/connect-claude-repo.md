---
description: Connect Claude Code to the official Anthropic plugins repository and explore available plugins
argument-hint: "[category|plugin-name] (optional: filter by category or search by name)"
allowed-tools: [Read, Bash, WebFetch]
---

# Connect to Claude Repository

Connect Claude Code to the official Anthropic plugins repository
(`claude-plugins-official`) and explore what's available.

## Arguments

The user invoked this command with: $ARGUMENTS

## Instructions

When this command is invoked:

### 1. Parse the arguments

- If `$ARGUMENTS` is empty, show a summary of the marketplace and prompt the
  user to browse by category or search by name.
- If `$ARGUMENTS` looks like a category (e.g. `development`, `productivity`,
  `security`, `design`), list plugins in that category.
- If `$ARGUMENTS` looks like a plugin name or search term, search for matching
  plugins by name and description.

### 2. Fetch the marketplace index

Read the marketplace manifest from the official repository:

```
https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json
```

If that URL is unavailable (network restricted environment), tell the user
they can browse the marketplace at:
`https://github.com/anthropics/claude-plugins-official`

### 3. Display results

**No arguments — overview:**

Show:
- Total number of plugins in the marketplace
- Breakdown by category (count per category)
- How to install: `/plugin install {plugin-name}@claude-plugins-official`
- How to browse: `/plugin > Discover`
- Prompt: "Which category or plugin would you like to explore?"

**Category filter:**

List plugins in the requested category. For each plugin show:
- Name
- Short description
- Author
- Install command: `/plugin install {name}@claude-plugins-official`

**Name/keyword search:**

Search plugin names and descriptions for the given term. Show matching
plugins in the same format as the category list. If no matches found,
suggest nearby category names or popular plugins.

### 4. Offer next steps

After displaying results, ask the user:
- "Would you like details about a specific plugin?"
- "Ready to install? Run `/plugin install {name}@claude-plugins-official`"
- "Want to contribute a plugin? See the submission form at https://clau.de/plugin-directory-submission"

## Categories

Known categories in the marketplace:
- `development` — coding tools, LSPs, MCP servers, dev workflows
- `productivity` — task management, communication, project tools
- `security` — vulnerability scanning, API security, secret detection
- `design` — UI/UX, image editing, creative tools
- `data` — databases, analytics, data processing

## Examples

```
/connect-claude-repo
/connect-claude-repo development
/connect-claude-repo security
/connect-claude-repo github
```
