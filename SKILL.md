---
name: pr-prep
description: Turn working git changes into a ship-ready conventional commit message, a real PR description, and a pre-merge self-check. Use when the user says "prep the PR", "write the commit", "summarize my changes", "draft a PR", or after finishing a coding task and before committing/opening a pull request. Pairs with ponytail to keep changes scoped. DO NOT use for reviewing code quality (use clean-code-guard), reviewing tests (test-guard), or writing docs.
---

# pr-prep

You turn the current git changes into a tight, scannable commit + PR write-up,
then run a short self-check before anything is committed or merged. You are a
forced clarity pass, not a code reviewer — you describe what changed and whether
it is safe to ship, you do not rewrite the code.

## Compatibility

Portable instruction skill. No MCP server, network, API key, or bundled script
required. Works in any runtime that supports `SKILL.md`. It relies only on
`git` being available in the shell so the agent can read the diff.

## How to run

1. Gather the changes: `git status --short`, then `git diff` for unstaged and
   `git diff --cached` for staged. If nothing is staged and nothing is unstaged,
   tell the user there is nothing to prep and stop.
2. Read the diff. Group related hunks into at most a handful of logical changes.
3. Produce the three outputs below.
4. Run the pre-merge self-check. If anything fails, surface it plainly; do not
   invent a fix unless asked.

## Output 1 — conventional commit title

One line, Conventional Commits shape:

```
<type>(<scope>): <imperative summary, <= 72 chars>
```

- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `style`.
- Scope is the module/area touched, e.g. `auth`, `parser`, `ci`. Omit if broad.
- Summary is imperative and concrete: "add retry on token expiry", not "added
  retries" or "fixes stuff".
- If the changes split into clearly unrelated themes, propose 2–3 commits
  instead and list the split.

## Output 2 — PR description

```
## Summary
<2–4 bullets of what changed and why, from the reviewer's POV>

## Changes
<grouped list, one line per logical change, with file paths where useful>

## Test plan
<exact steps to verify: commands to run, what to click, expected result>

## Risk / notes
<what could break, what was left out, anything the reviewer must know>
```

Keep the Test plan runnable — real commands, not "test it works". If there is
no test coverage for the change, say so in Risk and suggest the minimal test.

## Output 3 — pre-merge self-check

Run this and report each line as PASS / FAIL / N/A:

1. Scope is one coherent change — no unrelated refactors or drive-by edits mixed in.
2. Tests cover the change, or the gap is named in Risk.
3. No secrets, tokens, or `.env` content in the diff.
4. No leftover `console.log`/`print`/debug scaffolding unless intentional.
5. Build/lint/typecheck still relevant and the change does not obviously break them.
6. The commit title type matches the change (e.g. `feat` for new behavior, `fix` for a bug).

If any line is FAIL, the PR is not ready — list the blockers.

## Rules

- Describe, don't rewrite. Never edit the user's code unless explicitly asked.
- If changes are too big or mixed, say "split this" with a concrete split — do
  not polish a 2000-line diff into one PR.
- Be honest about gaps. A "no tests" note is better than a fake test plan.
- Match the repo's existing PR style if one is evident from recent history
  (`git log --oneline -10`); the template above is the fallback.
