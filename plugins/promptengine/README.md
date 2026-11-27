# PromptEngine

PromptEngine turns the way you actually ask for work ("create an API for this and implement it in the
UI", "improve the CSS of my UI", "based on this doc please build X") into a precise, codebase-grounded
task before the agent starts building. It looks up what it can in your code and docs, asks you only
what it cannot find out (once, with recommended answers), confirms a short spec with a "done when"
checklist, then builds and verifies against it. For new initiatives it turns raw notes into a reviewed
brief and a plan, and for larger changes it can run a team of parallel agents.

Works in Claude Code and Codex.

## Skills

| Skill | What it does |
| --- | --- |
| `refine` | Everyday build requests: classify, ground in the codebase and docs, ask once, spec, build, verify. |
| `profile` | Once per repository: writes a short "Project profile" (stack, commands, layout, API and UI patterns, design tokens) into `CLAUDE.md` or `AGENTS.md`. |
| `intake` | A new initiative or greenfield app: raw notes become a structured brief at `initiatives/<name>/brief.md`, with gap questions. |
| `review` | Clarity check of a brief: score, verdict, vague wording, goals without numbers, contradictions. |
| `plan` | From a brief: project plan, PRD, technical design, task breakdown or readiness review. |
| `team` | Larger changes that split into three or more parallel pieces: a lead writes markdown work files with fixed contracts, worker agents build each piece in its own git worktree, an integrator merges, a tester verifies. |

Agents (used by `team`): `team-worker`, `team-integrator`, `team-tester`.

## Install

In Claude Code:

```
/plugin install promptengine --marketplace CaZ-dev/PromptEngine
```

In Codex:

```
codex plugin marketplace add CaZ-dev/PromptEngine
codex plugin add promptengine@promptengine
```

## Getting started

1. Run `/promptengine:profile` once in your project (in Codex: `$promptengine:profile`).
2. Type requests the way you normally do, or start them with `/promptengine:refine`. Vague ones are
   refined first; clear, small ones are just done.
3. For a new app or initiative, start with `/promptengine:intake`. For a big change with several
   independent parts, use `/promptengine:team`.

Full guide: https://github.com/CaZ-dev/PromptEngine#readme

## What it runs, reads and writes

This plugin contains only Markdown instructions (skills and agents) and an icon. It has no hooks, no
scripts, no MCP servers, sends no data anywhere, makes no network requests of its own, and stores
nothing outside your project. What the agent does while following the skills:

- **Files the skills write in your project:** `CLAUDE.md` / `AGENTS.md` (profile section),
  `initiatives/<name>/` (briefs and plans), `.claude/specs/` (saved task specs), and
  `.promptengine/work/<feature>/` (team work files).
- **Git commands used by `team`:** `git worktree add/remove` under `.promptengine/worktrees/`, local
  branches named `pe/<feature>/<piece>`, local merges into your current branch, `git branch -d` for
  merged piece branches, and a local entry in `.git/info/exclude`. It never pushes, force-pushes or
  rewrites history, and it waits for your approval before starting agents.
- **Other commands:** your project's own test, lint, type-check and build commands, to verify work.

## License

MIT
