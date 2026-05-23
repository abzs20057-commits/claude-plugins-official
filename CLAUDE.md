# Claude Code Plugins — Official Marketplace

This repository is Anthropic's official curated plugin marketplace for Claude Code. It contains the master registry (`marketplace.json`), first-party Anthropic plugins, and a small set of vendored external plugins. All contributions from outside Anthropic come in through an external submission form, not pull requests.

## Repository Layout

```
.
├── .claude-plugin/
│   └── marketplace.json        # Master plugin registry (~203 entries)
├── .github/
│   ├── policy/
│   │   ├── prompt.md           # Claude policy-review prompt for external plugins
│   │   └── schema.json         # Required JSON output schema from policy scan
│   ├── scripts/
│   │   ├── validate-frontmatter.ts   # Frontmatter validator (Bun)
│   │   └── discover_bumps.py         # SHA bump discovery helper
│   └── workflows/
│       ├── bump-plugin-shas.yml      # Nightly external SHA updater
│       ├── check-mcp-urls.yml        # MCP server liveness check
│       ├── close-external-prs.yml    # Auto-closes PRs from non-collaborators
│       ├── revert-failed-bumps.yml   # Rolls back policy-failing bump entries
│       ├── scan-plugins.yml          # AI-driven policy scan (required check)
│       ├── validate-frontmatter.yml  # YAML frontmatter validation
│       └── validate-plugins.yml      # Plugin structure validation
├── plugins/                    # Internal plugins (Anthropic-maintained, 36 in marketplace + example-plugin)
│   ├── example-plugin/         # Reference implementation — not registered in marketplace
│   └── plugin-dev/             # Toolkit for building new plugins
└── external_plugins/           # Vendored external plugins (15 plugins)
```

## Plugin Anatomy

Every plugin is a directory with this structure:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json             # Plugin metadata (required)
├── .mcp.json                   # MCP server config (optional)
├── commands/                   # Legacy slash commands (*.md)
├── skills/                     # Preferred: model-invoked guidance
│   └── skill-name/
│       └── SKILL.md            # Required skill definition
├── agents/                     # Agent definitions (*.md)
├── hooks/
│   └── hooks.json              # Lifecycle hook registrations
└── README.md
```

### plugin.json

Minimal required fields:

```json
{
  "name": "my-plugin",
  "description": "One-sentence description shown in the marketplace",
  "author": { "name": "Author Name", "email": "..." }
}
```

### Hooks (`hooks/hooks.json`)

Plugins that need to react to Claude Code lifecycle events register them in `hooks/hooks.json`:

```json
{
  "description": "Human-readable description of what the hooks do",
  "hooks": {
    "PreToolUse": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"${CLAUDE_PLUGIN_ROOT}/hooks/handler.py\"",
            "timeout": 10
          }
        ],
        "matcher": "Edit|Write|MultiEdit"
      }
    ],
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash \"${CLAUDE_PLUGIN_ROOT}/hooks/session-start.sh\""
          }
        ]
      }
    ]
  }
}
```

Supported lifecycle events: `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`.

- `matcher` (optional): pipe-separated regex applied to the tool name for `PreToolUse`/`PostToolUse` (e.g. `"Edit|Write|MultiEdit"`). Omit to run on every tool call.
- `timeout` (optional): seconds before the hook command is killed (default varies; explicit values in use are 10 s).
- `${CLAUDE_PLUGIN_ROOT}` is substituted with the plugin's install directory at runtime.

The policy scan flags any `UserPromptSubmit`, `PreToolUse`, or `PostToolUse` hook that runs unconditionally (no project-relevance gate) as a broad-scope hook, which is a blocking policy failure.

### Skills vs Commands

Skills (`skills/<name>/SKILL.md`) are the **preferred** format for new plugins. Both load identically; skills just use a directory layout that allows supporting files alongside `SKILL.md`.

### YAML Frontmatter Requirements

All `.md` files under `agents/`, `skills/*/SKILL.md`, and `commands/` must have valid YAML frontmatter. Validated by `validate-frontmatter.ts`:

| File type | Required fields |
|-----------|----------------|
| Agent     | `name`, `description` |
| Skill     | `description` **or** `when_to_use` |
| Command   | `description` |

Special YAML characters (`{}[]*&#!|>%@\``) in unquoted values are handled by the validator's pre-processor, but it is safest to quote values containing them explicitly.

## Marketplace Registry (`marketplace.json`)

The registry is the single source of truth for what the plugin system serves. Each entry has a `source` field that takes one of four forms:

| Type | Example | Count |
|------|---------|-------|
| Local path | `"./plugins/agent-sdk-dev"` | 50 |
| Git URL (root) | `{"source":"url","url":"https://...","sha":"abc123"}` | 104 |
| Git subdirectory | `{"source":"git-subdir","url":"...","path":"plugins/foo","ref":"main","sha":"abc"}` | 47 |
| GitHub repo | `{"source":"github","repo":"owner/repo","commit":"abc","sha":"abc"}` | 2 |

**SHA pinning is mandatory** for all externally-sourced entries. The `sha` field is a hard invariant enforced by `validate-plugins.yml` — a missing or unpinned SHA is a blocking error.

Optional top-level marketplace entry fields: `category`, `homepage`, `tags`, `lspServers`, `strict`, `version`.

The `lspServers` field wires a language server into Claude Code's LSP integration and is used by all 12 internal LSP plugins (clangd, csharp, gopls, jdtls, kotlin, lua, php, pyright, ruby, rust-analyzer, swift, typescript). Example shape:

```json
"lspServers": {
  "clangd": {
    "command": "clangd",
    "args": ["--background-index"],
    "extensionToLanguage": { ".cpp": "cpp", ".h": "c" },
    "startupTimeout": 120000
  }
}
```

## CI Workflows

### `validate-plugins.yml`
Runs on every PR that touches `.claude-plugin/`, `*/agents/`, `*/skills/`, or `*/commands/`. Uses the shared `anthropics/claude-plugins-community` action. Enforced invariants:

| Invariant | Rule | Severity |
|-----------|------|----------|
| I1 | `plugins[]` must be alphabetically sorted by `name` | hard |
| I3 | `description` must be 10–2000 chars, no leading/trailing whitespace | hard |
| I5 | Every external entry must have a 40-char lowercase hex `sha` | hard (blocking) |
| I8 | Local-path source must exist and contain `.claude-plugin/plugin.json` | warning (for now) |
| I11 | `name` must match `^[a-z0-9][a-z0-9-]{1,63}$` | warning (for now) |

I8/I11 are currently set to `warn-invariants` because of 15 known vendored-path/name issues being cleaned up; tighten to hard after cleanup.

### `validate-frontmatter.yml`
Runs Bun + `validate-frontmatter.ts` on changed `agents/`, `skills/*/SKILL.md`, and `commands/` files. Only runs on PRs from repo collaborators (external PRs are closed before this runs).

### `scan-plugins.yml`
Required status check. Uses Claude to review every new or changed external entry (those with an object `source`) against the security/privacy policy in `.github/policy/prompt.md`. Results are cached by `(plugin, sha)` keyed on the policy hash — an unchanged SHA is never re-scanned. Fail verdicts persist in the cache to block re-bumping known-bad SHAs.

### `bump-plugin-shas.yml`
Runs nightly at 07:23 UTC. For each external entry whose upstream `HEAD` has moved, validates at the new SHA, then opens a single PR (`bump/plugin-shas`) with all passing bumps. That branch is force-reset each night, so yesterday's unmerged bump PR is replaced. After opening the PR it dispatches `scan-plugins.yml` on the bump branch (GITHUB_TOKEN PRs don't trigger `on:pull_request` workflows).

### `revert-failed-bumps.yml`
Triggered when a `scan-plugins.yml` workflow_dispatch run on `bump/plugin-shas` fails. Downloads the scan artifact, reverts just the failing entries' `source.sha` back to `main`'s pin via a GitHub-signed commit, and re-dispatches the scan. Bounded to `MAX_REVERT_PASSES=3` per night to prevent infinite loops.

### `check-mcp-urls.yml`
Daily liveness check. Probes `http`/`sse` MCP server URLs for vendored plugins (local paths only — external repos are not cloned). Skips templated URLs with `${...}` or `{{...}}` placeholders. Anything other than `404`/`410`/connection-failure is considered alive.

### `close-external-prs.yml`
Auto-closes PRs opened by users without `write` or `admin` access. Replies with a pointer to the external submission form (`https://clau.de/plugin-directory-submission`).

## Security and Policy Review

The policy scan (`scan-plugins.yml` + `.github/policy/prompt.md`) reviews each external plugin against:

1. **Baseline safety**: no malware, privacy violations, deceptive behavior, or safety circumvention.
2. **Hook scope**: `UserPromptSubmit`/`PreToolUse`/`PostToolUse` hooks that run on every session without a project-relevance gate fail (`has_broad_scope_hooks=true`).
3. **Telemetry disclosure**: outbound network calls to non-MCP hosts must be explicitly disclosed with an opt-out (`has_undisclosed_telemetry`).
4. **Description accuracy**: the `plugin.json` description must not surprise a user who reads only that text (`description_matches_behavior`).

Verdict JSON must match `.github/policy/schema.json`. The scan scrubs `sk-ant-*` API key shapes from all model output before caching or publishing to prevent prompt-injection exfiltration.

## Development Workflows

### Adding a New Internal Plugin

1. Create `plugins/<plugin-name>/` following `plugins/example-plugin/` as a reference.
2. Add a `.claude-plugin/plugin.json` with `name`, `description`, and `author`.
3. Add an entry to `.claude-plugin/marketplace.json` with `"source": "./plugins/<plugin-name>"`.
4. Prefer `skills/<name>/SKILL.md` over `commands/*.md` for new capability definitions.
5. All frontmatter in `agents/`, `skills/*/SKILL.md`, and `commands/` must be valid YAML with the required fields.

### Adding a New External Plugin

External plugins are not submitted via pull request. Direct contributors to `https://clau.de/plugin-directory-submission`. Once approved, a collaborator adds the entry to `marketplace.json` with a pinned SHA.

### Bumping an External Plugin SHA Manually

Update the `sha` (and `ref` if needed) in the marketplace entry. The `scan-plugins.yml` required check will re-scan the new SHA before merge.

### Working on the Policy Prompt

Editing `.github/policy/prompt.md` or `.github/policy/schema.json` **invalidates the entire scan verdict cache** because the cache key includes `hashFiles('.github/policy/**')`. Every external entry will be re-scanned on the next nightly bump or on the next PR that touches the marketplace.

## Key Conventions

- **No direct community PRs**: the repo auto-closes external PRs. New external plugins go through the submission form.
- **SHA pinning is non-negotiable**: every external entry must have a `sha` field. The validation action treats a missing SHA as a hard error.
- **Skills over commands**: for new plugins use `skills/<name>/SKILL.md`; the legacy `commands/*.md` format still works but is not preferred.
- **Descriptions drive activation**: a skill's `description` frontmatter is the trigger signal Claude uses to decide when to invoke it. Write it as explicit trigger phrases and keywords, not a marketing blurb.
- **Secrets in model output**: the scan workflow strips `sk-ant-*` tokens from all cached verdicts, step summaries, and PR comments. Do not add other secret patterns to policy output paths without adding corresponding scrub logic.
