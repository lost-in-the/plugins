# Contributing to lost-in-the/plugins

This repo is a Claude Code **marketplace** — it lists plugins; it does not host their skill
content. The skills live in their home repos (`lost-in-the/grove`, `lost-in-the/woods`) and are
referenced here via `git-subdir` sources. Keep that separation in mind: most changes to what a
plugin *does* belong in its home repo, not here.

## Scope and prior approval

Read this guide and `README.md`, and search existing issues before starting.
For nontrivial features, behavior changes, or architectural work, open an
issue first and wait for maintainer agreement on scope before implementing.
Small typo, wording, or documentation fixes can go directly to a focused PR.

Keep **one problem per PR**. Do not mix unrelated cleanup, drive-by refactors,
or formatting changes into a functional change. Required paired PRs remain
focused on that same problem; this does not relax the paired-PR rule below.

Never report suspected vulnerabilities in public issues, PRs, or discussions.
Use [private vulnerability reporting](https://github.com/lost-in-the/plugins/security/advisories/new).
Redact secrets, tokens, and personal data from reports and verification output.

## What lives here

- `.claude-plugin/marketplace.json` — Claude Code & Grok Build catalog (`git-subdir` sources).
- `.agents/plugins/marketplace.json` — Codex / Agent Plugins 1.0 catalog (`git-subdir` sources).
- `README.md` — multi-harness install UX (Claude Code, Codex, Antigravity, Grok Build) and the min-tool-version matrix.

## The paired-PR rule (applies across all three repos)

Because a plugin's behavior is defined by a skill in another repo, changes must stay coordinated.
Before opening any PR — here or in a home repo:

1. **Documentation must be current.** Any doc affected by the change is updated in the *same*
   PR. A behavior change without its doc update is incomplete.
2. **Investigate plugin-functionality impact.** If a home-repo change touches anything a
   distributed skill relies on — a `grove` command/flag/`--json` field, a `woods` rake
   task/MCP tool/executable/config key, or setup steps — investigate whether the skill needs to
   change.
3. **Pair the PR.** If the skill must change, update it in its home repo in the same change set,
   and if the *marketplace entry* must change (new plugin, `ref`/`sha` pin, metadata), open a
   paired PR here and cross-link the two.

Each home repo's `CONTRIBUTING.md` carries the matching "Claude Code plugin changes" section.

## Changing the marketplace

- **Add a plugin:** append an entry to `plugins[]` in `marketplace.json` with a `git-subdir`
  source (`url`, `path`, optional `ref`/`sha`). The `path` must point at a valid plugin root —
  a directory whose `SKILL.md` (single-skill) or `skills/<name>/SKILL.md` (multi-skill) load,
  optionally with `.claude-plugin/plugin.json` for metadata and versioning.
- **Pin for stability:** add `"ref": "<tag>"` to a source to freeze it to a release instead of
  tracking `main`.
- **Version bumps** that users receive come from the plugin's `version` in its home-repo
  `plugin.json`, not from this repo. Don't expect a marketplace edit alone to push an update.

## Validate

```bash
# Against a local checkout of the home repo's plugin root:
claude plugin validate /path/to/grove/skills/grove-worktree-management
claude plugin validate /path/to/woods/plugin
```

Also confirm `marketplace.json` is valid JSON and each `path` resolves in the referenced repo
on the branch/ref the entry targets.

## Pull request evidence

Every PR must include the **exact verification commands**, **observed results**,
**environment** (OS, architecture, runtime/tool versions), and **limitations or
untested areas**. State explicitly which checks were not run; parsing a catalog
as JSON does not verify installation or the referenced plugin's behavior.

Issue and PR templates support human-driven triage and review; they do not
imply automated processing or automatic approval. Maintainer capacity varies;
opening a PR does not promise acceptance or a response timeline.
