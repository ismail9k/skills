---
name: to-issues
description: >
  Use when one or more problems or ideas have been talked through — in
  Superpowers' brainstorming or any other conversation — and the user wants
  them tracked as intent issues instead of built now: "file this", "open an
  issue for this", "turn this into issues", "track it first", or picking
  track-first when superpowers-issue-bridge asks. Not while the problem is
  still being explored.
argument-hint: "[title]"
---

# Conversation → Intent Issues

## Relationship to Superpowers

If Superpowers is installed, its `brainstorming` skill is usually the
conversation this skill captures. For work with no intent issue yet,
brainstorming can end two ways: build now (its usual design, plan, and code)
or track first. This skill is the track-first ending —
`superpowers-issue-bridge` offers that choice once the problem is
understood, before brainstorming proposes approaches.

Each issue records **intent**, not a spec: the problem, the outcome, and the
decisions the user has already made. Leave out approaches that were only
considered, edge-case analysis, and design detail nobody decided. Whoever
builds the issue later designs it then, with `superpowers-issue-bridge`
seeding brainstorming from it.

## When this applies

The user has talked a problem, need, or idea through — in Superpowers'
brainstorming, or conversationally with any AI agent (this isn't specific to
a coding session) — and now wants it tracked rather than built right away.
Run this once they signal that ("file this," "let's turn this into an
issue," or picking track-first), not while the problem is still being
explored.

## Preconditions

1. Check for `docs/agents/issue-tracker.md`. If it doesn't exist, tell the
   user to run the `setup-issue-tracker` skill first, and stop — don't
   guess a tracker or repo.
2. Read the tracker config from that file:
   - **GitHub backend:** use the `owner/repo` it records. Confirm `gh`
     is authenticated (`gh auth status`); if not, tell the user to run
     `gh auth login` and stop.
   - **Local markdown backend:** write to `.scratch/<feature>/` instead of
     creating a GitHub issue — skip the `gh issue` and `gh label` steps below
     and use a slugified title as the filename.
   - **Other/freeform backend:** follow whatever the recorded notes
     describe; ask the user if the notes don't cover this case.
   - If the user explicitly names a different repo/tracker for this one
     run, use that instead of the config — a one-off override doesn't
     require re-running setup.

## One issue or several

File one issue per outcome: something that would be worth having even if the
others were never built. One outcome is one issue, however many steps it
takes. Never split an outcome into implementation tasks — planning does that
when the issue is built.

When one issue can't be built until another is, file the other first and name
it under the dependent issue's Constraints: `Needs <reference> first`
(`#42` on GitHub). Name
another issue only for that reason. `implement-issues` reads any mention of a
queued issue as a dependency and holds the work back, so leave out "related
to" and "see also" links.

## Steps

1. Re-read the conversation, settle which issues it holds, and extract for
   each, in the user's own words wherever possible:
   - **Title** — a short name for the problem/feature (this becomes the
     issue title, not a `#` heading inside the body).
   - **Problem** — what's wrong today, for whom, and why it matters.
   - **Proposed outcome** — what "better" looks like, stated as an outcome
     not an implementation.
   - **Affected users and systems** — who and what this touches.
   - **Constraints** — hard limits already mentioned (compliance, security,
     scope boundaries, deadlines), and every decision the user explicitly
     made, stated as a requirement ("reuse the existing job queue").
     Whoever builds the issue treats this section as binding — including an
     agent that can't ask — so record what the user decided, never an
     option the conversation only considered. A decision that covers several
     issues goes in each of them.
   - **Open questions** — anything genuinely unresolved. Leave real
     uncertainty in rather than inventing a confident answer.
2. If any section has no real content from the conversation, write
   "None identified" rather than fabricating detail — do not pad sections
   to look complete.
3. Read `assets/intent-issue.md` and fill it in exactly for each issue —
   same headings, same order. The title is used twice — once as the issue's
   own title in the tracker, and once as the H1 at the top of the body, so
   the content still reads correctly if exported, printed, or viewed outside
   the tracker.
4. If this checkout has `docs/decisions.md` and the issues are for this
   repository, draft an entry for each decision the user made, in that
   file's own format. See Decision log, below.
5. Show every drafted title and body, in the order they will be filed, with
   the decision entries after them, and any existing entry that will be marked
   as replaced. Ask once for confirmation or edits to the
   whole set before creating anything. Do not create an issue silently.
6. Once confirmed, create them in the configured backend, one at a time in
   that order, putting each real reference into the issues that need it. On
   GitHub:

   ```bash
   gh issue create \
     --repo <owner>/<repo> \
     --title "<title>" \
     --body-file <tmp-file> \
     --label <label from docs/agents/issue-tracker.md, default: intent>
   ```

   (Create the label first with `gh label create <label>` if it doesn't
   exist yet — don't fail silently if the label is missing.) If one fails,
   file no more, do Step 7 for the issues that exist, and report which ones
   don't. A retry files only the missing ones.
7. Add the confirmed decision entries to `docs/decisions.md`, each linking
   the issue it came from. Leave the change uncommitted and say so.
8. Report each issue's URL (or file path). An intent issue is the entry point
   for its work: whoever builds it later — the user or an agent — starts from
   it, and `superpowers-issue-bridge` seeds brainstorming from it and links
   the finished work back to it.
9. If this ran as the track-first ending of Superpowers' brainstorming, the
   session ends here. Continue into a spec, plan, or code only if the user
   now asks to build it.

## Decision log

`docs/decisions.md` is the repository's lasting record of what was decided
and why. This skill adds to the file when it exists and never creates it.

- An entry is a choice the user made about the product, the business, or how
  it is built. A deadline or a fact about the system isn't one.
- Give the reason the user gave. With none, ask for it when you show the
  drafts; if they don't give one, write "Not recorded".
- When a decision replaces one already in the file, mark the old entry as
  replaced and keep it.
- Follow Public trackers and repositories, below.

## Public trackers and repositories

An issue is as public as its tracker, and the decision log as public as its
repository. Before drafting, check both — on GitHub,
`gh repo view <owner>/<repo> --json visibility`. When one is public, or you
can't tell, leave anything internal out of what goes there: costs, margins,
revenue, customers, suppliers, plans the user called confidential. State the requirement without
its internal reason: "one email per signup", not the margin behind it. Show the
user what you left out beside the drafts. Never write secrets or account
details in either, public or private.

## What NOT to do

- Don't run this mid-brainstorm — wait for explicit confirmation the
  discussion is done.
- Don't invent content for empty sections.
- Don't record an option the conversation only considered as a Constraint —
  only what the user decided.
- Don't create an issue without showing its draft first.
- Don't put internal information in an issue on a public tracker.
- Don't split one outcome into implementation tasks, or mention another issue
  that doesn't have to be built first.
- Don't create `docs/decisions.md`, commit it, or add a decision the user
  didn't make or a reason they didn't give.
- Don't guess the target repo if it can't be inferred.
- Don't carry on into a spec, `writing-plans`, or code after filing the
  issues.

---

## Non-Claude-Code version (plain prompt)

For tools without a skills/auto-discovery mechanism, paste this as a
one-off prompt once brainstorming is done:

> Based on our conversation above, draft one issue per separate outcome —
> never one per implementation task. Use exactly this template for each: an H1
> with the title, then Problem, Proposed outcome, Affected users and systems,
> Constraints, Open questions — each section a few sentences, using "None
> identified" for anything we didn't actually discuss. Under Constraints, include hard limits and every decision we
> explicitly made, stated as a requirement; leave out options we only
> considered. Name another issue only when it must be built first.
> Give me each title and body as plain text; don't create anything yet, just
> show me the drafts.

Then create each one yourself, in build order, putting the real reference of
any issue that must be built first into the ones that need it — on GitHub,
with:

```bash
gh issue create --repo <owner>/<repo> --title "<title>" --body-file draft.md --label intent
```
