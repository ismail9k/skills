# Architecture

A collection of agent skills: Markdown instructions, templates and one shell script, shipped as two plugins from one repository. Reasons are in [decisions](decisions.md).

## Overview
Nothing here runs as a service, and there is no build step. Each folder in `skills/` is one skill. A coding agent, such as Claude Code or Codex, loads its `SKILL.md` and follows it in the user's own repository. The skills are installed from this repository in one of two ways: as plugins from the `ismail9k` marketplace, or one by one with the Skills CLI.

Skills installed on their own arrive with nothing but their own folder. So no skill reads another skill's files. They refer to each other by name, and share state only through files in the target repository and text on its issues and pull requests.

## Main parts
| Part | What it does | Where it lives |
| --- | --- | --- |
| Pipeline skills | Record the tracker, file intent issues, and carry an issue into Superpowers' spec and plan and the pull request | `skills/setup-issue-tracker`, `skills/to-issues`, `skills/superpowers-issue-bridge` |
| Delivery skills | Save the run settings, build issues into draft pull requests, review them, and answer the reviews | `skills/setup-delivery`, `skills/implement-issues`, `skills/review-prs`, `skills/answer-pr-reviews` |
| Utility skills | One job each, on any repository | `skills/setup-agent-md`, `skills/setup-design-md`, `skills/write-docs`, `skills/fetch-issues`, `skills/apply-insights` |
| Audit skill | Two-pass codebase audit. Depends on no other skill | `skills/anti-koshary` |
| Templates | The source of the files and messages a skill writes | `assets/` inside a skill |
| Dependency audit script | Runs the outdated and vulnerability reports that `anti-koshary` reads | `skills/anti-koshary/scripts/dep_audit.sh` |
| Marketplace manifest | Puts every skill in exactly one plugin, `superpowers-issues` or `repo-kit` | `.claude-plugin/marketplace.json` |
| Checks | The test step: names, manifest coverage, templates, settings that must agree, and `anti-koshary`'s search patterns against planted hits | `scripts/check.sh` |

## How data moves
**One issue, from idea to pull request.** `setup-issue-tracker` writes `docs/agents/issue-tracker.md` in the target repository. `to-issues` reads it and files an intent issue from `skills/to-issues/assets/intent-issue.md`. When the issue is built, `superpowers-issue-bridge` passes its text to Superpowers' brainstorming and writes an `Intent-Issue:` line into the spec and the plan. The pull request closes the issue, or refers to it, in the syntax the tracker file records.

**A batch of issues.** `implement-issues` gets the queue from `fetch-issues` and its settings from `docs/agents/delivery.md` in the target repository. For each issue, a planner writes the spec and plan, and a build lead builds them in a separate worktree. The skill then opens a draft pull request, has a new agent run `review-prs` on it, and has the build lead answer with `answer-pr-reviews`. It never merges. [How implement-issues builds one issue](implement-issues-flow.md) traces every step.

This repository stores no user data. A run's state lives in the target repository, in its issue tracker, and on GitHub. Three markers carry state between runs and must stay in place: `<!-- implement-issues: plan -->` on a plan pull request, `<!-- implement-issues: plan revision -->` on each revision round, and `<!-- answer-pr-reviews -->` at the end of each reply.

## Outside services
| Service | Used for | Configured in |
| --- | --- | --- |
| [Superpowers](https://github.com/obra/superpowers) | Brainstorming, plans, builds and code review. The bridge and the delivery skills that build, review or answer need it | Installed separately in each agent |
| GitHub, through `gh` | Pull requests, and issues when GitHub is the tracker | `docs/agents/issue-tracker.md`, and `gh auth login` |
| Another issue tracker | Issues, when the tracker isn't GitHub | `docs/agents/issue-tracker.md` in the target repository |
| Codex CLI | Optional: runs the Review agent, read-only | `docs/agents/delivery.md` in the target repository |
| [Skills CLI](https://github.com/vercel-labs/skills) | Installs single skills with `npx skills add` | None |
| `@google/design.md` | Optional: the official format and lint for `setup-design-md`, which otherwise uses its own template | None |
