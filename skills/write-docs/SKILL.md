---
name: write-docs
description: >
  Use when a repository needs its README or docs written, or checked against
  the code and brought up to date — "document this repo", "write the docs",
  "update the README", "are the docs still right?", "record our decisions" —
  or when the README is missing, a template, or contradicts the code. Not for
  specs, plans, or API reference generated from code.
argument-hint: "[file or topic]"
---

# Write Docs

Give a repository the same four docs as every other one, and keep them true:

| File | For | Sections |
| --- | --- | --- |
| `README.md` | People | What it is · Who it's for · How to run it · Docs |
| `docs/architecture.md` | Agents and maintainers | Overview · Main parts · How data moves · Outside services |
| `docs/glossary.md` | Agents and maintainers | Terms grouped by area: term, meaning here, where it lives |
| `docs/decisions.md` | Agents and maintainers | Newest first: date, decision, why, source, replaced by |

The fixed names and sections are the point: an agent, or a tool that merges
the docs of many repositories, finds the same thing in the same place.

Facts come from the code. Reasons come from people. A doc that guesses either
one is worse than no doc, because the next agent believes it.

With a file or topic as the argument, do only that part. This skill needs
nothing but git. `gh` helps when the repository is on GitHub.

## Step 1 — Read before writing

1. `git status`, so existing work isn't mistaken for yours.
2. **Visibility.** On GitHub, `gh repo view --json visibility`. Treat the
   repository as public unless you have confirmed it is private, and follow
   Public repositories, below.
3. **Every doc:** the README, `docs/`, `AGENTS.md`, `CLAUDE.md`, and READMEs in
   subfolders. Sort them into lasting docs and dated working files, such as
   specs and plans in `docs/superpowers/`.
4. **The code:** manifests and their scripts, entry points, routes, the
   database schema, environment variables by name, CI and deploy config.
   Follow one real request or job from start to end.

## Step 2 — Check what exists

Compare each claim in the lasting docs with the code: commands, paths, limits,
names, flows. List what is:

- **missing** from the four files;
- **wrong**, with the file and line in the code that shows it;
- **kept in two places**, or contradicted between two docs.

When two docs disagree, the code decides. When the code doesn't settle it,
ask.

## Step 3 — Collect decisions

Look in specs, plans, issues, pull requests and commit messages for choices
about the product, the business, or how it is built: what was picked, over
what, and why. Prices, audience, limits, what the product won't do, and the
choice of a service or pattern all count. A description of the code doesn't.

For each, note its date, its source, its reason in the words of whoever gave
it, and whether a later decision replaced it.

- **Whose decision was it?** Keep what the owner decided or approved. A choice
  an agent made on its own — a plan's implementation detail, an item in a pull
  request's list of agent decisions — is a candidate only.
- **No reason on record?** Ask for it. Never work one out from the result.

## Step 4 — Show it and ask once

In one message, show:

1. the files you would create, and the corrections to existing ones, each
   wrong claim next to what the code says;
2. the decisions, numbered, with candidates and missing reasons marked;
3. text in `AGENTS.md` that states facts rather than rules, and where it would
   move;
4. dated specs and plans that could go once their decisions are recorded;
5. what you would leave out of a public repository.

Write only what the user confirms. A missing reason they don't supply becomes
"Not recorded". When nobody can answer, write the first group, plus decisions
whose source shows the owner made them. Leave the rest undone and list it in
your report.

## Step 5 — Write

Start each missing file from its template in `assets/`, and replace every
placeholder.

- **Keep what people wrote.** Correct the wrong part of a sentence and leave
  the rest. Keep extra README sections, such as License, after the four.
- **Respect an existing layout.** Docs stay where they are. In a repository
  with its own guides or a docs site, `docs/architecture.md` is a short
  overview that links to them.
- **Say each fact once** and link to it from anywhere else. Architecture links
  to `docs/decisions.md` for reasons.
- **Add a file only when a topic outgrows the four:** one undated, kebab-case
  file in `docs/`, named for its topic. A small repository needs none.
- **Write "None" in an empty section.** Don't pad it.
- **The README's Docs section links every lasting doc,** one line each. A
  folder with its own index needs only a link to the index.
- **`AGENTS.md` keeps rules and links.** When it exists, add links to the docs.
  Move or delete its existing text only when the user approved that in Step 4.
- **Language:** the one the repository's docs already use, else English.
- **Plain words.** Short sentences, names as the code spells them, and no
  promotion.

**Deleting specs and plans.** Only on a yes, only after their decisions are in
`docs/decisions.md`, and never ones for unfinished work: an open issue, an open
pull request, or a plan with steps left. First find every link to them,
including the Source lines in `docs/decisions.md`, and point it at something
that still exists. For a source that is only in the deleted file, write its
path and the last commit that has it: `git show <commit>:<path>` still opens
it.

## Public repositories

Leave out everything internal: costs, margins, revenue, customers, suppliers,
unreleased plans, and the content of private repositories. If a decision only
makes sense with an internal reason, leave the whole entry out rather than
hinting at it. Report what you left out to the user, never in the docs.

In every repository, public or private: no passwords, keys, tokens, account
numbers or personal data. Name an environment variable, never its value.

## Step 6 — Check your own work

- Run the README's commands that are safe to run: install, build, test, and
  starting it locally. Never deploy, migrate, or touch production. Say which
  you didn't run.
- Confirm that every path, link and name in the docs exists.
- Read the diff once as a stranger: can they tell what this is and start it?

Leave the changes uncommitted unless asked. Report what was created,
corrected, left out, and not verified, and each question still open.

## What NOT to do

- Don't invent a reason, a decision, an audience, or a feature.
- Don't present an agent's choice as the owner's.
- Don't write internal information into a public repository, or assume a
  repository is private.
- Don't rewrite or move text a person wrote without approval.
- Don't fill the four files with generic text so that they look complete.
- Don't delete specs or plans without a yes, or before their decisions are
  recorded.
- Don't edit code to match a doc. Report the mismatch if the code looks wrong.
