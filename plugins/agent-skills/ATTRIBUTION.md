# Attribution

This plugin is a curated copy of a third-party project. We started from an
upstream commit. We then removed some files, pinned models and added agents.
This file records every difference.

| Field | Value |
| --- | --- |
| Upstream project | `addyosmani/agent-skills` |
| Source URL | https://github.com/addyosmani/agent-skills |
| Upstream commit SHA | `e997ac5b9a74eab332d5e9793bb38a38c8cfdd74` |
| Upstream commit date | 2026-11-23 |
| Upstream version | 0.6.18 |
| Our version | 0.6.18+r6.2 |
| Date vendored | 2026-09-08 (first copy, 0.6.9); updated 2026-12-01 |
| Licence | MIT — see [LICENSE](./LICENSE) |

Copyright (c) 2025 Addy Osmani. The MIT licence permits use, copying,
modification, and distribution. The licence text stays in `LICENSE` next to this
file, as the licence requires.

## How we version this copy

The version has two parts. `0.6.18` is the upstream version this copy is based
on. `+r6.2` is our revision of that base. The revision increases when we change
this copy. The base changes only when we take a newer upstream commit, and the
revision then restarts at `+r6.1`.

Both `.claude-plugin/plugin.json` and the repository marketplace file must show
the same version.

## What we copied

| Upstream path | Path here |
| --- | --- |
| `.claude/commands/` | `commands/` |
| `skills/` | `skills/` |
| `agents/` | `agents/` |
| `references/` | `references/` |
| `hooks/` | `hooks/` (see [What we removed](#what-we-removed)) |
| `docs/agents.md` | `docs/agents.md` |
| `LICENSE` | `LICENSE` |

Each copied file is byte-identical to the upstream commit, except the files
listed in [What we changed](#what-we-changed) and [What we added](#what-we-added).

### Why the commands moved

Upstream keeps the Claude Code command files in `.claude/commands/` and points
at them with a `commands` field in `plugin.json`. The Claude Code plugin schema
reads flat command files from `commands/` at the plugin root by default. We put
them at the documented default location, so our `plugin.json` needs no
`commands` field. The file contents are unchanged.

## What we did not copy

| Upstream path | Reason |
| --- | --- |
| `commands/*.toml` | Command files for Codex and Gemini. Claude Code cannot read them. |
| `.agents/`, `.codex-plugin/`, `.gemini/`, `.opencode/` | Manifests for other agent hosts. |
| `.claude-plugin/marketplace.json` | Upstream's own marketplace. Our marketplace replaces it. |
| `plugin.json` (repository root) | Duplicate of the manifest. We write our own. |
| `docs/` (except `agents.md`) | Upstream project documentation. `agents.md` stays because `agents/*.md` link to it. |
| `evals/`, `scripts/` | Upstream test and validation tooling. It has no effect at runtime. |
| `.github/`, `CONTRIBUTING.md`, `AGENTS.md`, `CLAUDE.md`, `README.md` | Upstream repository files, not plugin components. |
| `.claude/rules/` | Upstream contribution rules, not a plugin component. |

No file we copied needs a package manager. The plugin adds no dependencies.

## What we removed

We removed two optional hooks. We use neither. Each one has a defect that makes
it unsafe to wire.

| Path | Reason |
| --- | --- |
| `hooks/sdd-cache-pre.sh` | The cache revalidates the URL and never checks the cached body. |
| `hooks/sdd-cache-post.sh` | The cache revalidates the URL and never checks the cached body. |
| `hooks/sdd-cache-test.sh` | It tests that cache. Upstream added it after 0.6.9. |
| `hooks/SDD-CACHE.md` | It tells the reader to wire that cache. |
| `hooks/simplify-ignore.sh` | The session-end restore overwrites any file named in its cache directory. |
| `hooks/simplify-ignore-test.sh` | It tests that hook. |
| `hooks/SIMPLIFY-IGNORE.md` | It tells the reader to wire that hook. |

**The `simplify-ignore` defect is the more serious of the two.** The restore step
reads a target path from a file in `.claude/.simplify-ignore-cache/`, then
overwrites whatever sits at that path. It checks nothing. The guide tells you to
put that directory in `.gitignore`, so the write is also quiet.

We did not repair either hook. We removed them, because we do not use them.

Upstream 0.6.18 deleted `hooks/hooks.json`, so the plugin wires no hook at all.
`hooks/session-start.sh` and its test stay, unwired, as upstream ships them.
Upstream reworked `simplify-ignore` after 0.6.9. We have not re-reviewed it and
keep it removed.

### The removal is enforced

`scripts/check-removals.mjs` at the repository root fails the build if any
removed path comes back. A bulk re-sync restores deleted files by default. The
check catches that and prints the reason.

If you decide a removed file should return, change the list in that script and
change this section in the same commit.

## What we changed

| Path | Change |
| --- | --- |
| `agents/code-reviewer.md`, `security-auditor.md`, `test-engineer.md`, `web-performance-auditor.md`, `accessibility-auditor.md` | Each adds a `model` line to its frontmatter. A persona without one inherits the main session model, so every review ran on Opus. |
| `docs/agents.md` | The persona table gains a Model column and lists our three agents. |
| `references/orchestration-patterns.md` and its copy `skills/doubt-driven-development/references/shared/orchestration-patterns.md` | A model routing table, and the note that `Explore` inherits the main session model. The two files stay identical, as upstream keeps them. |
| `skills/security-and-hardening/SKILL.md` | SameSite is no longer called the CSRF defense. State-changing requests also need a CSRF token or an `Origin` check. |
| `skills/performance-optimization/references/optimization-patterns.md` | The API Cache-Control example uses `public` only for responses identical for everyone and tied to no login, cookie or session, and `no-store` for the rest. |
| `references/performance-checklist.md` and its three copies under `skills/*/references/shared/`, `agents/web-performance-auditor.md` | The bfcache item keeps `no-store` on authenticated pages with sensitive data. |
| `commands/ship.md` | `/ship` passes `model: "opus"` to `code-reviewer` when the change touches auth, payments, migrations, deletions, or secrets. |

Upstream corrected `hooks/session-start-test.sh` itself in a later release, so
that file is byte-identical to upstream again.

`.claude-plugin/plugin.json` is our own file, not a copy, so the table above
omits it. Its `author` field reads `Addy Osmani (curated by r6digital)`. The
skills are his work. The changes recorded in this file are ours. The field says
both, so nobody reads this copy as his release.

## What we added

| Path | Purpose |
| --- | --- |
| `agents/chore.md` | Haiku helper for mechanical work with one correct result. |
| `agents/implementer.md` | Sonnet engineer for one fully specified task. |
| `agents/architect.md` | Opus, read-only, for hard-to-reverse design decisions. |

## Known upstream defects we did not correct

None known. Upstream fixed the relative script path in
`skills/idea-refine/SKILL.md` in a later release.

## How to diff against upstream

```bash
git clone https://github.com/addyosmani/agent-skills /tmp/agent-skills-upstream
cd /tmp/agent-skills-upstream
git diff e997ac5b9a74eab332d5e9793bb38a38c8cfdd74..HEAD -- \
  .claude/commands skills agents references hooks docs/agents.md LICENSE
```

The diff shows upstream changes only. It does not show ours. Read [What we
removed](#what-we-removed), [What we changed](#what-we-changed) and [What we
added](#what-we-added) first, so you keep our changes.

The last update applied that diff as a three-way patch (`git apply -3`) with the
removed hooks excluded, then resolved conflicts by hand. Upstream now copies
some root `references/` files into `skills/*/references/shared/`. When you edit
a root reference, copy it over each shared copy too.

Then apply the changes you want, update the SHA, the date, and the version in
this file and in `.claude-plugin/plugin.json`, and run
`node scripts/check-removals.mjs` before you commit.
