---
name: review-prs
description: >
  Use when the user asks to review one or more GitHub pull requests — "review
  PR #12", "review the open PRs", "check the PRs the agents opened" — in
  Claude Code, Codex, or any other agent. Not for reviewing uncommitted local
  changes.
argument-hint: "[pr-number...|all] [owner/repo]"
---

# Review PRs

Point Superpowers' `requesting-code-review` at pull requests. Its reviewer
checks a change against its requirements and its code quality, but it finds no
pull request and posts nothing. This skill supplies the rest: which pull
requests, the issue each one answers, and one review on each with inline
comments and suggested changes.

It needs Superpowers, a GitHub repository and `gh`. The issue tracker can be
anything. This skill names actions, not tools. Use your platform's
equivalents.

## Report-only mode

Only when a caller dispatches this skill with `Report-only: yes` and a
`Context:` directory, as `implement-issues` does for a read-only Codex. The
directory holds:

- `pr.json` — the output of
  `gh pr view <number> --json number,url,title,body,baseRefName,headRefOid`;
- `comments.json` — the review comments already on the pull request;
- `issue.md` — the linked intent issue's body, absent when there is none.

The commits and the base branch are already fetched. In this mode,
don't call gh, don't write a file, and don't change the checkout. Take Steps 1
and 2 from the context directory and do Step 3 as written. End your reply with
exactly one fenced `json` block holding the review Step 4 would have posted.
After it, list the findings you dropped, and why. The caller posts the review.

## Step 1 — Pick the pull requests

1. `gh auth status` must pass; otherwise say why and stop.
2. Repository: the one the user names, else this checkout's
   (`gh repo view --json nameWithOwner`). Say which you used.
3. Pull requests: the ones the user names; for "all" or "the open ones",
   `gh pr list --repo <owner/repo> --state open --limit 1000 --json number,title,url,isDraft`,
   leaving drafts out.
4. Print the list and say that findings will be posted on each one. The
   user's confirmation is the go-ahead to post — unless you were dispatched
   with it already given; then print the list and continue.

## Step 2 — Gather what the review needs

For each pull request:

1. **The change.** `gh pr view <number> --json title,body,baseRefName,headRefOid`,
   then `git fetch origin pull/<number>/head <base>`. `HEAD_SHA` is the head
   commit; `BASE_SHA` is `git merge-base origin/<base> <HEAD_SHA>`.
2. **The requirements.** Find the issue it links to: the references in
   `docs/agents/issue-tracker.md`'s Linking section, in the title or body — on
   GitHub, `Closes #<number>` or `Relates to #<number>`. Read it with the
   Reading method. With no linked issue, the pull request's own body is the
   requirements, and the review body says so.
3. **What was already said.**
   `gh api --paginate repos/<owner>/<repo>/pulls/<number>/comments`, so no
   finding is posted twice.

## Step 3 — Review

Use `requesting-code-review` once per pull request, with the title and
description as what was implemented, and `BASE_SHA` and `HEAD_SHA`. As the
requirements, give it the whole issue and this line:

> Report what the issue asks for that the change doesn't do, what the change
> does that the issue doesn't ask for, and every Constraint it breaks.

Dispatch the reviewer on your own model unless your dispatch named another.
Reviewers for several pull requests can run at the same time. If you can't
dispatch one, do the review yourself from that skill's reviewer template.

**Check every finding before it is posted.** Open the code it points at and
confirm it holds. A wrong comment on someone's pull request costs them more
than a missing one. Drop what doesn't hold up, and note why.

## Step 4 — Post one review

Post one review per pull request, always as `event: "COMMENT"`:

```bash
gh api --method POST repos/<owner>/<repo>/pulls/<number>/reviews --input review.json
```

```json
{
  "commit_id": "<HEAD_SHA>",
  "event": "COMMENT",
  "body": "<counts by severity, and whether the change does what its issue asks>",
  "comments": [
    {
      "path": "src/signup.ts",
      "start_line": 41,
      "start_side": "RIGHT",
      "line": 42,
      "side": "RIGHT",
      "body": "<severity and consequence, then the suggestion block>"
    }
  ]
}
```

- **Anchor** each finding to the changed lines it is about. Leave out
  `start_line` and `start_side` for a single line. GitHub rejects the whole
  review if one comment points outside the diff, so a finding with no changed
  line to anchor to goes in the body, with its file and line.
- **Open** each comment with its severity — Critical, Important, or Minor —
  and one sentence on the consequence.
- **Suggest** the fix when it is concrete and stays inside the anchored lines:
  end with a suggestion block holding the complete new text of exactly those
  lines, in the file's own indentation. Otherwise explain the fix in words.

  ````markdown
  **Important** — an invalid address reaches the queue and fails later in
  the worker, where the user never sees the error.

  ```suggestion
  if (!isValidEmail(email)) throw new ValidationError("email");
  await queue.add("confirm", { email });
  ```
  ````

With no findings, post a review whose body says so.

## Step 5 — Report

One table: pull request, linked issue, findings posted by severity, and the
review's URL. Then the findings you dropped, and why.

## What NOT to do

- Don't approve or request changes — approval is the user's.
- Don't push to a pull request's branch; suggestions are the author's to
  apply.
- Don't post a finding you haven't checked against the code, or one already
  on the pull request.
- Don't review without the linked issue silently — say in the review body
  when there isn't one.
- Don't call gh, write a file, or post anything in report-only mode.
- Don't add review rules of your own here — what to look for is
  `requesting-code-review`'s job.
