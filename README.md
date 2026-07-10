# pr-prep

An open-source agent skill that turns your working git changes into a
ship-ready **conventional commit message**, a real **PR description**, and a
**pre-merge self-check** — so every pull request on your repo is clean,
scoped, and reviewable.

It makes your GitHub more valuable by enforcing good commit/PR hygiene
automatically, and pairs with [`ponytail`](https://github.com/anomalyco/opencode)
to keep changes small and scoped.

## What it does

Given the current git diff, `pr-prep` produces:

1. **Conventional commit title** — `<type>(<scope>): <summary>`
2. **PR description** — Summary · Changes · runnable Test plan · Risk/notes
3. **Pre-merge self-check** — scope, tests, secrets, debug scaffolding,
   build/lint, and commit-type correctness, reported as PASS / FAIL / N/A

It describes your change; it does **not** rewrite your code.

## Install

### opencode

Copy the folder into your skills directory:

```powershell
Copy-Item -Recurse pr-prep "$env:USERPROFILE\.agents\skills\pr-prep"
```

### Other agents (Claude Code, etc.)

Drop `pr-prep/` into your agent's skills/commands folder. The `SKILL.md`
format is portable — only the install path differs.

## Usage

After finishing a coding task, ask your agent:

- "prep the PR"
- "write the commit"
- "draft a PR for my changes"
- "summarize my changes"

The agent reads `git status` / `git diff` and returns the three outputs above.
If the change is too big or mixed, it tells you exactly how to split it.

## Why

Most AI-written and human-written PRs ship with vague titles and no test plan.
`pr-prep` forces a clarity pass before anything is committed, which is the
cheapest place to catch scope creep, missing tests, and leaked secrets.

## License

[MIT](LICENSE)
