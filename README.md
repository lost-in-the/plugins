# lost-in-the/plugins

A coding-agent **marketplace suite** for the `lost-in-the` tools supporting **Claude Code**,
**Codex**, **Antigravity**, and **Grok Build**. It hosts multiple plugins from one place, each
referencing its home repo's skill subtree via a **`git-subdir`** source — so installing a plugin
fetches only the skill files (a sparse partial clone), not the entire tool repo.

| Plugin | What it gives you | Home repo | Min tool version |
|--------|-------------------|-----------|------------------|
| `grove-plugin` | The `grove-worktree-management` skill — command reference, safety rules, and deterministic helper scripts for [grove](https://github.com/lost-in-the/grove), the git worktree manager for tmux or [herdr](https://herdr.dev). | [`lost-in-the/grove`](https://github.com/lost-in-the/grove) → `skills/grove-worktree-management/` | grove **≥ 0.8.0**. herdr support and the `session` JSON field (named `tmux` before) need grove **≥ 0.11.0**; the skill's preflight checks the installed version. |
| `woods-plugin` | Seven guide skills (`woods-setup`, `woods-mcp-config`, `woods-map`, `woods-investigate`, `woods-agent-enable`, `woods-diagnose`, `woods-console-disable`) for [woods](https://github.com/lost-in-the/woods) and [woods-map](https://github.com/lost-in-the/woods-map): install and upgrade, MCP configuration, Woods Map mounting/auth/navigation, codebase investigation, repository agent enablement, diagnosis, and removed-Console cleanup. Optional hooks refresh the index and provide bounded context when the installed gem supports the required helpers. | [`lost-in-the/woods`](https://github.com/lost-in-the/woods) at `plugin/` | Base guide workflows: woods **2.0.0.beta1 or newer**. Woods 2.2 helpers need woods **≥ 2.2.0** and `woods-map` needs **woods-map ≥ 0.1.0**; prereleases must be pinned explicitly. |

## Install

### Claude Code

```bash
/plugin marketplace add lost-in-the/plugins
/plugin install grove-plugin@lost-in-the-plugins
/plugin install woods-plugin@lost-in-the-plugins
```

Update later with `/plugin update grove-plugin@lost-in-the-plugins` (same for `woods-plugin`).

### Codex

```bash
codex plugin marketplace add https://github.com/lost-in-the/plugins.git
```

Or install `woods-plugin` from `.agents/plugins/marketplace.json` in the Codex Plugins Directory.

### Antigravity

Register `woods/plugin` (which ships a native root `plugin.json` beside `.claude-plugin/plugin.json`)
via `agy plugin install` or your workspace/global `plugins.json` (`~/.gemini/config/plugins.json`).
Skills load progressively: only `name` and `description` enter context until a skill activates,
and deep runbooks under `references/` load on demand.

### Grok Build

```bash
grok plugin marketplace add lost-in-the/plugins
grok plugin install woods-plugin --trust
```

Grok Build natively reads `plugin.json`, `.claude-plugin/plugin.json`, and `skills/*/SKILL.md`.
For MCP setup in Codex (`.codex/config.toml`), Antigravity (`.agents/mcp_config.json`), or Grok Build
(`grok mcp add` / `.grok/config.toml`), see `woods-mcp-config`.

## Why a suite (and why it's lean)

Previously grove shipped its own repo-root marketplace (`source: "./"`), so installing cached
the **entire grove repo** (~4 MB — Go sources, tests, TUI fixtures, a demo GIF) into
`~/.claude/plugins/cache`, ~50× more than the ~80 KB of skill files that are actually used.

`git-subdir` fixes this: Claude Code does a sparse, partial clone of just the referenced
subdirectory. The skill files stay in their home repo (single source of truth — no
duplication), and only that subtree is fetched.

## Version compatibility

The skills instruct agents to run `grove` / `woods` commands. A user can have an **older** tool
installed than the plugin assumes, so every skill opens with a **Version Preflight**:

- It captures the installed version (`grove version`; `bundle info woods`) and instructs the
  agent to operate **only** against capabilities that version actually has — never to invoke a
  command, flag, or tool the installed version lacks.
- If a workflow needs something newer, the agent tells the user to update rather than guessing
  at syntax. `grove --check-update` surfaces available grove releases (it runs even under
  agent mode, which otherwise suppresses the passive update notice).

The **Min tool version** column is the floor for the base guide workflows, not a
promise that every optional helper exists in that version. For Woods, check the
installed gem before enabling hooks or running newer executables. Refresh and
context hooks have separate opt-ins; neither is enabled by installing the plugin.
The [Woods hook guide](https://github.com/lost-in-the/woods/blob/v2.2.0/docs/CLIENT_HOOKS.md)
and the skills identify each capability's required gem version. Woods 2.2 removes
the Console MCP server (guided by `woods-console-disable` and
[docs/CONSOLE_REMOVED.md](https://github.com/lost-in-the/woods/blob/v2.2.0/docs/CONSOLE_REMOVED.md)),
adds the companion [Woods Map](https://github.com/lost-in-the/woods-map) browser
explorer (`woods-map` skill, requires `woods-map >= 0.1.0` and `woods >= 2.2.0`),
and requires one full extraction when upgrading an existing 2.1 index. See the
[upgrade guide](https://github.com/lost-in-the/woods/blob/v2.2.0/docs/UPGRADING_TO_2.md).
A plugin update does not update the gem or add these capabilities to an older gem.

For applications still on older lines with Console enabled, the Woods plugin
retains guidance for the
[2.0.1 maintenance patch](https://github.com/lost-in-the/woods/blob/v2.0.1/docs/CONSOLE_MCP_SETUP.md#read-policy-compatibility)
and points applications remaining on 1.6 to the
[1.6.4 guide](https://github.com/lost-in-the/woods/blob/v1.6.4/docs/CONSOLE_MCP_SETUP.md#read-policy-compatibility).
Update the application's gem separately; updating the plugin does not patch its
Console server. These maintenance releases do not provide Woods 2.1/2.2
features or Woods Map support. The base guide floor remains
`2.0.0.beta1`; newer capabilities keep their own installed-version checks.

Raise the floor here when a base workflow requires a newer tool. For optional
capabilities, document their separate requirements and preserve the preflight.
Bump the home repo's plugin `version` whenever skill content changes (see
Maintenance); the marketplace does not duplicate that changing version number.

## Structure

```
lost-in-the/plugins/
├── .claude-plugin/marketplace.json   # Claude Code & Grok Build catalog (git-subdir sources)
├── .agents/plugins/marketplace.json  # Codex / Agent Plugins 1.0 catalog (git-subdir sources)
├── README.md
└── CONTRIBUTING.md                    # marketplace maintenance + the paired-PR rule
```

The plugin *content* lives in the home repos, not here:

- `grove-plugin` → `lost-in-the/grove` at `skills/grove-worktree-management/` (manifest at
  `.../.claude-plugin/plugin.json`; `SKILL.md` at the root loads as a single-skill plugin).
- `woods-plugin` → `lost-in-the/woods` at `plugin/` (manifests at
  `plugin/plugin.json` and `plugin/.claude-plugin/plugin.json`; seven progressive-loading skills
  under `plugin/skills/<name>/SKILL.md` with on-demand `references/*.md`, and opt-in hooks under
  `plugin/hooks/`).

## Maintenance

- **Sources track each home repo's default branch (`main`).** The `git-subdir` entries omit a
  `ref`, so they resolve against `main`. To pin a plugin to a specific release for stability,
  add `"ref": "<tag>"` (and optionally `"sha": "<commit>"`) to that entry's `source`.
- **Updates are driven by the plugin `version`** in each home repo's `plugin.json`. Bump it on
  every skill release; pushing skill changes without bumping `version` is a no-op for users who
  already have that version cached.
- **Changes that touch a home repo's skill** must follow that repo's `CONTRIBUTING.md` Pre-PR
  requirements (docs current + plugin-impact investigated + paired PR). See
  [CONTRIBUTING.md](CONTRIBUTING.md).
- Validate before publishing: `claude plugin validate` against a local checkout of each home
  repo's plugin root.
