# Glossary

What each word means in this project. An entry defines a word; rules and limits live in the code or the docs it points to.

## Skills and shipping
| Term | Meaning here | Where it lives |
| --- | --- | --- |
| Skill | One folder of instructions an agent loads by name. The folder, its `name:` and its manifest entry share that name | `skills/` |
| Plugin | A named set of skills installed together. There are two: `superpowers-issues` and `repo-kit` | `.claude-plugin/marketplace.json` |
| Marketplace | The list both plugins install from, called `ismail9k` | `.claude-plugin/marketplace.json` |
| Asset | A template a skill copies or fills in. It is the source, not the text in `SKILL.md` | `assets/` inside a skill |
| Target repository | The repository a skill is used in, not this one | Not a file |

## Issues and planning
| Term | Meaning here | Where it lives |
| --- | --- | --- |
| Intent issue | An issue that records a problem and the outcome wanted. It is not a spec or a task | `skills/to-issues/assets/intent-issue.md` |
| Constraints | The issue section that holds hard limits and the decisions the user already made. Whoever builds the issue treats it as binding | `skills/to-issues/SKILL.md` |
| Build now, track first | The two ways a brainstorm ends: continue to a spec or design, or file intent issues and stop | `skills/superpowers-issue-bridge/SKILL.md` |
| Bridge | Short for `superpowers-issue-bridge`, which connects an intent issue to Superpowers | `skills/superpowers-issue-bridge/SKILL.md` |
| `Intent-Issue:` line | The line in a spec and its plan that names the issue they came from | `skills/superpowers-issue-bridge/SKILL.md` |
| Tracker config | The file that says where a repository's issues live, how to read them, and how a pull request links to one | `docs/agents/issue-tracker.md` |
| Finishing and partial reference | What a pull request writes to close an issue, or to mention it without closing it. On GitHub: `Closes #42` and `Relates to #42` | `docs/agents/issue-tracker.md` |

## Building with agents
| Term | Meaning here | Where it lives |
| --- | --- | --- |
| Dispatcher | The user's own session while it runs `implement-issues`. It starts the agents, checks their work and pushes the branches | `skills/implement-issues/SKILL.md` |
| Planner | The agent that writes one issue's spec and plan | `skills/implement-issues/assets/planner-brief.md` |
| Build lead | The agent that builds the plan and later answers the review. Not the same agent as the planner | `skills/implement-issues/assets/build-brief.md` |
| Implementers, Task reviewers | The agents Superpowers starts inside the build, to write code and to review it | `skills/implement-issues/SKILL.md` |
| Review agent | The new agent that runs `review-prs` on the pull request | `skills/implement-issues/SKILL.md` |
| Seat | One job that needs a model. An agent covers one or more seats | `skills/implement-issues/assets/delivery.md` |
| Tier | `cheap`, `standard` or `strong`: a word the settings file maps to a real model | `skills/implement-issues/assets/delivery.md` |
| Preset | `budget`, `balanced` or `max`: one word that sets a tier for every agent | `skills/implement-issues/SKILL.md` |
| Effort | `low`, `medium` or `high`: how an issue is built and how often it retries. It doesn't choose models | `skills/implement-issues/SKILL.md` |
| Plan pull request | A draft pull request that holds only a spec and plan, waiting for the `plan-approved` label | `skills/implement-issues/assets/plan-pr-body.md` |
| Report-only mode | `review-prs` returns its review instead of posting it. Used when Codex reviews | `skills/review-prs/SKILL.md` |

## Audit
| Term | Meaning here | Where it lives |
| --- | --- | --- |
| Koshary code | Code whose layers have mixed, so the request handling, the business rule and the query can't be separated | `skills/anti-koshary/SKILL.md` |
| Pass 1, Pass 2 | Report and change nothing, then fix what the user approved | `skills/anti-koshary/SKILL.md` |
