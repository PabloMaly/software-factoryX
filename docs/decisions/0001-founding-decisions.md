# 0001 · Founding decisions

- Status: accepted
- Date: 2026-12-14

## Context

We want any coding agent to pick up one ticket on any project and open a pull request, without adopting one vendor's session format. A public project, `zazencodes/software-factory-claude-code-v2`, explores a similar pipeline and is licensed under GPLv3. This repository is public. Copying that project's files would pull that license onto the copies and onto derived files.

## Decision

1. **Generic repo.** software-factoryX holds the shared workflow: ticket shape, agent prompt, and a guide for per-project config. It is not a product codebase, and it does not require a particular agent.
2. **Human-only approve, merge, and deploy.** Agents stop at an open pull request. No stage in this workflow merges or deploys. A project config may add other human-only actions. It may not hand merge or deploy to an agent.
3. **One ticket per file.** Each ticket is a single Markdown file with YAML frontmatter. Status is edited in a pull request, not in a side-channel runtime file during F0.
4. **Reimplement, do not copy.** The stage idea (intake, spec, build, gate, review, approve) is used here in our own words. Do not fetch, copy, or closely paraphrase files from the GPLv3 reference. Later tools, if any, are written from the ticket format in this repo.

## Consequences

- F0 is documentation and templates only.
- An orchestrator or dashboard, if it is ever added, must keep the human gate and must not vendor the reference project's code.
- The license for software-factoryX itself is still open. See `docs/plan.md`.
