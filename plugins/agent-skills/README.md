# agent-skills

A curated copy of [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills).
It gives Claude Code a set of engineering skills for the full development
cycle: specify, plan, build, test, review, and ship.

Read [ATTRIBUTION.md](./ATTRIBUTION.md) for the upstream commit, the licence,
and every difference from upstream. We removed two optional hooks, pinned a model
to each agent, and added three agents. The licence is MIT.

## Commands

Claude Code puts every plugin command behind the plugin name. Use the long
form. The short form `/spec` does not reach this plugin.

| Command | Purpose |
| --- | --- |
| `/agent-skills:spec` | Write a structured specification before you write code. |
| `/agent-skills:plan` | Break the work into small tasks with acceptance criteria. |
| `/agent-skills:build [auto]` | Implement the next task. Add `auto` to run every task in one pass. |
| `/agent-skills:test` | Run the test-driven loop. Write a failing test first. |
| `/agent-skills:review` | Review across correctness, readability, architecture, security, performance. |
| `/agent-skills:ship` | Run the pre-launch checklist. Return a go or no-go decision. |
| `/agent-skills:constraints` | Write this project's quality bar to `CONSTRAINTS.md`. |
| `/agent-skills:code-simplify` | Reduce complexity without changing behaviour. |
| `/agent-skills:webperf` | Audit web performance and Core Web Vitals. |
| `/agent-skills:a11y` | Audit accessibility against WCAG 2.2 AA. |

## Skills

The plugin also carries 26 model-invoked skills. Claude selects them by task,
without a command. Examples: `agent-skills:test-driven-development`,
`agent-skills:security-and-hardening`, `agent-skills:debugging-and-error-recovery`.

Run `claude plugin details agent-skills@r6digital-plugins` for the full list and
the token cost of each one.

## Agents

Eight subagents ship with the plugin. Address them by their scoped names:

- `agent-skills:code-reviewer`
- `agent-skills:security-auditor`
- `agent-skills:test-engineer`
- `agent-skills:web-performance-auditor`
- `agent-skills:accessibility-auditor`
- `agent-skills:chore` (ours)
- `agent-skills:implementer` (ours)
- `agent-skills:architect` (ours)

Each agent pins a model. [docs/agents.md](./docs/agents.md) and the model
routing table in [references/orchestration-patterns.md](./references/orchestration-patterns.md)
give the model and trigger for each one.

## Session hook

The plugin registers no hooks. Upstream stopped wiring
`hooks/session-start.sh` in 0.6.18: Claude Code already picks skills from their
descriptions, and the hook ran a second router on top. The script and its test
stay in `hooks/`, unwired, as upstream ships them.

Upstream ships two more optional hooks, `simplify-ignore` and `sdd-cache`. We
removed both. [ATTRIBUTION.md](./ATTRIBUTION.md) gives the reason for each one.
Do not copy them back from upstream: `scripts/check-removals.mjs` fails the
build if they return.

## Token cost

The plugin adds the descriptions of 26 skills, 10 commands and 8 agents to every
session. Each skill costs more only when it fires. Run
`claude plugin details agent-skills@r6digital-plugins` for the current figure.
