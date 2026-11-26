---
name: pr-description
description: How to write the content of a pull request description, or rewrite one. Use whenever you open a PR (`gh pr create`), edit a PR body (`gh pr edit --body`), or are asked to draft, shorten or simplify a PR description, even if the user only says "open a PR" or "write it up".
---

# Writing a PR description

This covers what goes into a description, not its layout.

## Structure comes from the repo

Look for a PR template first: `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/`, `docs/` or the repo root (case-insensitive). If one exists, fill in its sections in order, keep its headings and checkboxes, and write "n/a" in a section that doesn't apply rather than deleting it. The team chose that template, so don't restructure it.

Without a template, pick whatever form is shortest: often a sentence or two, sometimes a few bullets.

## Content

- **Say what changes and why.** The reader is a teammate deciding whether to approve. Lead with the problem or motivation, then the change, in plain language.
- **Keep it short.** If a sentence doesn't help the reader decide, drop it.
- **Leave out what the diff already shows:** exact config keys, schedules, file-by-file changes, commands you ran, validator output. Keep a technical detail only when the reviewer needs it to judge the risk, such as a behaviour change, a migration step or something that must happen after merge.
- **Mention consequences people will notice**, such as a burst of new PRs, a required follow-up or a deploy step, in one line each.
- **No attribution to Claude or Claude Code**, so no "Generated with Claude Code" line or anything like it.
