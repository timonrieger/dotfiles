---
name: issue-description
description: How to write the content of an issue, or rewrite one. Use whenever you open an issue (`gh issue create`), edit an issue body (`gh issue edit --body`), or are asked to draft, file, report, shorten or simplify an issue, bug report or feature request, upstream or in our own repos, even if the user only says "file it upstream" or "open a bug".
---

# Writing an issue

This covers what goes into an issue, not its layout.

## Structure comes from the repo

Look for an issue template first: `.github/ISSUE_TEMPLATE/` (Markdown templates or `.yml` issue forms), `.github/issue_template.md`, `docs/` or the repo root (case-insensitive). Pick the one that matches the kind of issue (bug, feature, question). Fill in its sections in order, keep its headings and checkboxes, and write "n/a" in a section that doesn't apply rather than deleting it. For an issue form, use each field's label as a `### heading`. Follow the title convention the template gives, such as `[BUG][PYTHON] …`. The maintainers chose that template, so don't restructure it.

Tick a checklist box only for what you actually did. If the template asks whether you tested on the latest version or master, test there or leave the box unticked.

Without a template, pick whatever form is shortest: a sentence on what's wrong, a repro, and expected vs actual.

## Content

- **Say what's wrong and why it matters.** The reader is a maintainer who has never seen your setup and is deciding whether this is real and worth fixing. Lead with the problem in plain language, then the impact.
- **Make it reproducible.** An issue has no diff, so the repro is where detail belongs: the smallest input that triggers it (spec, code, config), the exact command, the version you tested, and the actual output next to the expected one. Cut the repro down to what triggers the bug; if part of it isn't needed to reproduce, drop it.
- **Keep the rest short.** If a sentence doesn't help the maintainer reproduce, judge or fix the problem, drop it. Don't narrate how you found it.
- **Separate what you verified from what you suspect.** State observed behaviour as fact; put a cause or fix you haven't confirmed under "Suggest a fix" or mark it as a guess.
- **Link related issues and PRs** after searching for duplicates, with one line each on how they relate. Don't open a new issue for something already reported; add to the existing one instead.
- **Name a real-world case** when there is one, in one line, so maintainers see it isn't hypothetical.
- **No private details** from your project or environment beyond what the repro needs, and no attribution to Claude or Claude Code, so no "Generated with Claude Code" line or anything like it.
