# Plan

Every pull request updates this file. Add a dated line under Status, or adjust the phase that the pull request changes. A pull request that skips this file is incomplete.

Dates below use 2026-12-14, the day these decisions were written.

## Phases

### F0 — Foundation

Docs and templates only: what the factory is, the ticket template, the shared agent prompt, the guide for connecting a project, one public project example, one generic example ticket, this plan, and decision records.

No orchestrator. No dashboard. No application code. No CI required to read the docs.

### F1 — Try the template on real tickets

Use the template on two or three real tickets in a connected project. Prefer different agents (for example Claude Code, Cursor or Codex, and T3 Code) so the prompt is not tuned to one tool. Change the template only where those runs show a gap.

### F2 — Check the tickets mechanically

A small local checker, with no required network calls, that reads frontmatter: unique ids, `deps` that exist, `branch` and pull-request title shape against the project config, and a diff that touches every path in `docs_to_update`. People run it by hand. Turning it on in CI is a separate decision for each project, because editing CI is not part of F0.

### F3 — Optional orchestrator and dashboard

Only if F1 shows that choosing the next ticket by hand is the bottleneck. An orchestrator would read the same ticket files, keep any runtime state out of git, and stop before approve. A dashboard would show status from those files. Neither merges, deploys, or replaces the human gate.

F0 does not build F2 or F3.

## Decisions

- 2026-12-14 — This is a generic public repo. Product rules live in a per-project config. See ADR 0001.
- 2026-12-14 — Approve, merge, and deploy are always human actions.
- 2026-12-14 — One ticket per Markdown file. Status changes through pull requests.
- 2026-12-14 — The workflow is rewritten here. Files from the GPLv3 reference project are not copied.
- 2026-12-14 — License is not chosen yet. See Open questions.

## Status

- 2026-12-14 — F0 opened as a docs-only pull request. Not merged.

## Open questions

1. **License.** MIT, Apache-2.0, or proprietary / all-rights-reserved? There is no `LICENSE` file. The repo is public, so with no license the default is all rights reserved: people can view the files and have no grant to reuse them. Trade-offs are written on the F0 pull request. Do not add a license file until the owner picks one.
2. Are ticket files enough, or should a later phase mirror them to GitHub Issues for notification?
3. After two or three real tickets, is F3 worth building, or is `AGENT.md` plus a human picking the ticket enough?
4. Should the F2 checker live in this repo, or be copied into each project that wants it?
