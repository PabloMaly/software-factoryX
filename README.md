# software-factoryX

A docs-and-templates workflow so any coding agent can take one ticket at a time on any project.

software-factoryX is not tied to one product or one vendor's agent. Claude Code, Cursor, Codex, T3 Code, a cloud agent, or any other tool that can read a git repo and open a pull request can run the same loop. The loop is files: a ticket, a shared prompt, and a small per-project config. An orchestrator or a dashboard can be added later. They are not required to ship one ticket.

## Flow

1. **Intake.** A person, or an agent editing docs only, writes one ticket from `tickets/_template.md`. The ticket stays `draft` until the scope fits in a single pull request and open product questions are resolved. A human accepts the ticket before it becomes `ready` when the risk is high or the design is not approved.
2. **Spec.** The ticket file is the spec. If it is ambiguous, clarify it in a docs pull request. Do not invent missing decisions during implementation.
3. **Build.** An agent reads `AGENT.md`, takes that one ticket, works on the branch named in the ticket, and opens a pull request. It follows the connected project's config.
4. **Gate.** The project's check commands run (format, lint, types, tests, build, or whatever that project lists). A failure goes back to Build. The agent does not edit the checks to make them pass.
5. **Review.** Continuous integration and any extra reviewers leave comments. Review does not merge.
6. **Approve.** A human reads the evidence and decides what happens next.

**Approve, merge, and deploy are always done by a human.** An agent never merges, never deploys, and never treats a green check as permission to ship.

## Layout

| Path | What it is |
| --- | --- |
| `AGENT.md` | The prompt an agent follows for exactly one ticket |
| `tickets/_template.md` | Blank ticket |
| `tickets/EX-001-health-endpoint.md` | A filled example for a sample app, not for a real product |
| `docs/connect-a-project.md` | How to attach a project's rules and checks |
| `projects/integramate.example.yml` | One real project's rules, with nothing secret |
| `docs/plan.md` | Phases, decisions, and open questions |
| `docs/decisions/` | Decision records |
| `LICENSE` | MIT license |

Every pull request updates `docs/plan.md`.

## License

MIT. See [LICENSE](LICENSE) and [ADR 0002](docs/decisions/0002-license-mit.md).

## What is intentionally missing

There is no orchestrator, no dashboard, and no bot. Later phases are sketched in `docs/plan.md`.

The stage names are a common way to split agent work. This repo is a fresh description of that idea for any project. It does not contain files from the GPLv3 project `zazencodes/software-factory-claude-code-v2`. See [ADR 0001](docs/decisions/0001-founding-decisions.md).
