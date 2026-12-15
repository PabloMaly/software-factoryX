# Connect a project

software-factoryX stays generic. Each product keeps its own rules in a config file the agent reads before editing. This repository can store an example of that config (see `projects/`). The working copy for a private product should live in that product's repo, not here, if it would have to contain anything sensitive.

This repository is public. A config committed here must not contain secrets, environment-variable values, server paths, IP addresses, server hostnames, infrastructure layout, or client data. The only email that belongs in a committed example is a commit-author address the owner has already chosen to publish.

## What the agent needs

| Field | Role |
| --- | --- |
| `rules` | Sentences the agent must follow on every ticket |
| `checks` | Commands for format, lint, types, tests, and build (or the subset the project actually has) |
| `git.author_format` | Exact `Name <email>` used as the commit author |
| `git.forbid_trailers` | Trailers that must not appear. Include `Co-authored-by` when the project forbids it |
| `git.branch_format` | Shape of branch names |
| `pull_request.title_prefixes` | Allowed title prefixes |
| `pull_request.must_update` | Files every pull request has to touch, usually `docs/plan.md` |
| `human_only` | Actions the agent must not take unless the owner has explicitly asked, in words, for that action on that ticket |

Check commands are the project's commands. Run each distinct command once. A ticket may add a narrower command for fast iteration; the config's full list still runs before the pull request.

## Ticket fields

Tickets are one Markdown file each, with YAML frontmatter:

| Field | Meaning |
| --- | --- |
| `id` | Stable id, unique in that project |
| `status` | `draft`, `ready`, `in-progress`, `in-review`, `done`, or `blocked` |
| `deps` | Other ticket ids that must already be `done` |
| `risk` | `low`, `medium`, or `high`. Use `high` for money, auth, personal data, or a migration |
| `model_hint` | `cheap`, `mid`, or `strong`. A suggestion for whoever picks a model. Not a lock |
| `branch` | Branch to create. Must match `git.branch_format` |
| `docs_to_update` | Paths the pull request must edit |
| `needs_human` | Flags below. The agent does not perform a flagged action |

`needs_human` flags:

| Flag | When it is set |
| --- | --- |
| `migration` | `true` if a database migration is involved. The agent does not add or run it |
| `env_vars` | Names of environment variables the human must set. Never values |
| `external_account` | `true` if a third-party account or console has to be used by a human |
| `write_permissions` | `true` if the work needs new write access on a system the project does not already grant the agent |
| `design_approval` | `true` if the UI is not approved yet |
| `deploy` | `true` if shipping is a separate human step after the pull request |

Body sections, in this order: Context, Scope in, Scope out, Likely files, Verifiable acceptance criteria, Test commands, Project rules, Risks, How the PR closes the ticket. Each acceptance criterion includes how to verify it.

`AGENT.md` is the prompt. Point the agent at one ticket and at this project's config.

## Add a project

1. Copy `projects/integramate.example.yml` to a new file named for the project, or into the product repo if the contents should not be public.
2. Replace the rules, the author line, the branch format, the title prefixes, and the check commands.
3. Keep approve, merge, and deploy as human actions.
4. Do not commit secrets or environment values. If a rule only makes sense with a hostname or a path on a server, rewrite the rule so the agent knows what not to touch, without naming the machine.

## Example

[projects/integramate.example.yml](../projects/integramate.example.yml) is a real project's rules, reduced to what is safe to publish. It is the pattern, not a special case inside the factory.
