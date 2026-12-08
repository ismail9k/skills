# setup-design-md Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a `repo-kit` skill, `setup-design-md`, that writes and maintains a Google-format `DESIGN.md` and always binds agents to it from the repo's instruction file.

**Architecture:** One self-contained skill directory: `SKILL.md` for the steps, `assets/DESIGN.md` as the fallback template mirroring spec `alpha`, `assets/design-rule.md` as the source of the binding rule. `scripts/check.sh` guards the template's section order and the rule's marker; README, `AGENTS.md` and the manifest list the new skill.

**Tech Stack:** Markdown skills; `bash scripts/check.sh` (bash 3.2) as the test step; optional `npx @google/design.md` (`spec`, `lint`) at run time.

**Spec:** `docs/superpowers/specs/2026-12-08-setup-design-md-design.md`

## Global Constraints

- Name `setup-design-md` everywhere: directory, frontmatter `name:`, `repo-kit`'s `skills` in `.claude-plugin/marketplace.json`.
- The ten sections, exactly and in this order: Overview, Colors, Typography, Layout, Elevation & Depth, Shapes, Motion & Micro-interaction, Voice & Content Strategy, Components, Do's and Don'ts.
- Token groups in the template's front matter: `version`, `name`, `description`, `colors`, `typography`, `rounded`, `spacing`, `motion`, `components`; `version: alpha`.
- Binding rule text, verbatim from the spec, with the library sentence marked conditional; its first line starts `**Design — binding.**`.
- Rule target: `AGENTS.md` if it exists; else `CLAUDE.md` if it exists; else create a minimal `AGENTS.md`. One file only. Never written twice.
- Written in actions; no platform tool names, no model names. Ends with "What NOT to do".
- No path references to other skills; no dependency on another skill.
- `bash scripts/check.sh` passes before every commit.

## Review Focus

- **`CLAUDE.md` that only imports `AGENTS.md`** — the rule lands in `AGENTS.md` alone. Pinned in Task 2's self-check.
- **Rerun on a repo that already has the rule** — the skill finds `**Design — binding.**` and doesn't add it again; an outdated copy is replaced in place. Pinned in Task 2's self-check.
- **No `npx` or no network** — the template is used and the report says lint was skipped; the run doesn't stop. Pinned in Task 2's self-check.
- **Image source** — no approximate value is written before the user confirms it. Pinned in Task 2's self-check.
- **Repo with neither UI nor reference** — the skill switches to the interview, not an error. Pinned in Task 2's self-check.

---

### Task 1: Template and rule assets, guarded by check.sh

**Files:**
- Create: `skills/setup-design-md/assets/DESIGN.md`
- Create: `skills/setup-design-md/assets/design-rule.md`
- Modify: `scripts/check.sh` (header list, new section 7 before the summary)

**Interfaces:**
- Produces: `assets/DESIGN.md` (template with `<placeholder>` values and the ten `##` sections) and `assets/design-rule.md` (the rule block), both cited by name from SKILL.md in Task 2.

- [ ] **Step 1: Add check 7 to `scripts/check.sh`**, headed `setup-design-md assets stay in step with the spec`:
  - `sed -n 's/^## //p' skills/setup-design-md/assets/DESIGN.md | tr '\n' '|'` equals `Overview|Colors|Typography|Layout|Elevation & Depth|Shapes|Motion & Micro-interaction|Voice & Content Strategy|Components|Do's and Don'ts|`.
  - The template's front matter has a `version: alpha` line.
  - `assets/design-rule.md` contains `**Design — binding.**`.
  - Add line 7 to the header comment.
- [ ] **Step 2: Run it and see it fail**
  Run: `bash scripts/check.sh` — Expected: `FAIL` lines for check 7 (files missing), `CHECKS FAILED`.
- [ ] **Step 3: Write both assets.** The template: YAML front matter with every token group from Global Constraints, each holding a placeholder and a one-line comment naming its type (Color, Dimension, Typography object, Motion object, token reference); under each `##`, one placeholder line saying what prose goes there. The rule asset: the verbatim rule from the spec, under the heading `## Design`, with the library sentence wrapped in a marker the skill drops when no library is used.
- [ ] **Step 4: Run it and see it pass**
  Run: `bash scripts/check.sh` — Expected: check 7 `ok` lines. Checks 1–2 still FAIL for `setup-design-md` (no `SKILL.md`, not in the manifest) until Task 2, so don't commit yet. Task 2 commits both.

### Task 2: SKILL.md and manifest entry

**Files:**
- Create: `skills/setup-design-md/SKILL.md`
- Modify: `.claude-plugin/marketplace.json` (`repo-kit` → `skills`, its `description` and `keywords`)

**Interfaces:**
- Consumes: `assets/DESIGN.md`, `assets/design-rule.md` from Task 1.

- [ ] **Step 1: Add `./skills/setup-design-md` to `repo-kit`'s `skills` only**, and run `bash scripts/check.sh` — Expected: FAIL in check 1 (no frontmatter name) or check 2 for `setup-design-md`.
- [ ] **Step 2: Write SKILL.md.** The frontmatter `name: setup-design-md` and a `description` that triggers on "DESIGN.md", "design system for agents", "extract tokens from this site/image", and also says what it isn't for: exporting tokens or generating components. Then these steps, each one implementing the spec's Decisions:
  1. **Read first:** `git status`; any existing `DESIGN.md` files; `AGENTS.md` and `CLAUDE.md`; the dependencies, to find a design library; token sources (Tailwind config, CSS variables, theme files, the library's theme); whether `npx @google/design.md spec` runs.
  2. **Pick the source and say which:** a reference the user passed (URL or image), else existing UI, else the interview. Monorepo: one file per app when the apps look different.
  3. **Collect tokens** per source. URL: computed styles in a browser if the agent has one, else HTML and CSS. Image: estimates, marked approximate. Light and dark go in as grouped tokens.
  4. **Ask once, in one message:** the extracted tokens; every approximate image value, each to confirm; every code-vs-file and code-vs-reference mismatch, for the user to decide; the prose the code can't show (overview, rationale, Do's and Don'ts); and, on a new project, whether a design library was chosen.
  5. **Write:** the format comes from the CLI's `spec` when it runs, else `assets/DESIGN.md`. An existing file is updated in place and keeps human prose. Unfilled sections are omitted. A library is recorded in Components with `@` references and gets a don't-hand-roll line.
  6. **Bind agents:** the rule from `assets/design-rule.md` goes into the target from Global Constraints. If `**Design — binding.**` is already there, it replaces that block. The library sentence appears only when a library is used.
  7. **Check:** `lint` when the CLI runs, else say it was skipped. Report the source used, the file written, mismatches left as work to do, and what wasn't verified.
  8. **What NOT to do:** invent prose or a library recommendation; edit code; write an unconfirmed image value; add the rule twice or to both files; export tokens or generate components; copy the spec into the skill beyond the asset.
- [ ] **Step 3: Self-check SKILL.md against the five Review Focus lines.** Each must be a sentence a reader can point to.
- [ ] **Step 4: Run the checks**
  Run: `bash scripts/check.sh` — Expected: `all checks passed`. Run: `claude plugin validate --strict .` — Expected: no errors.
- [ ] **Step 5: Commit**
  `git add scripts/check.sh skills/setup-design-md .claude-plugin/marketplace.json` → `feat(setup-design-md): add the skill, its assets and checks, and ship it in repo-kit`

### Task 3: README and AGENTS.md

**Files:**
- Modify: `README.md` (intro paragraph, a `## setup-design-md` section after `apply-insights`, the Requirements table, the Install table's `repo-kit` row)
- Modify: `AGENTS.md` (skill count "Eleven" → "Twelve", Utility row of the group table, the layout tree, the asset list, the Naming section)

- [ ] **Step 1: README.** In the intro, add the skill to the `repo-kit` list. Write a section of a few lines: what it writes, the three sources, the always-written rule, and that `npx @google/design.md` is optional. Requirements row: `Nothing required; Node.js for the official lint`. Add it to the Install table's `repo-kit` row.
- [ ] **Step 2: AGENTS.md.** Add the skill to the Utility row as "writes `DESIGN.md` and a binding rule in `AGENTS.md` or `CLAUDE.md`". Add `setup-design-md/ SKILL.md + assets/` to the tree and its two assets to the asset paragraph. In Naming, add: "`setup-*` skills write files that instruct agents; `write-*` skills write docs that describe a repo for people."
- [ ] **Step 3: Verify**
  Run: `bash scripts/check.sh` — Expected: `all checks passed`. Run: `git grep -n setup-design-md -- README.md AGENTS.md .claude-plugin` — Expected: hits in all three.
- [ ] **Step 4: Commit**
  `git add README.md AGENTS.md` → `docs: list setup-design-md and the setup-/write- naming rule`

### Task 4: End-to-end run

- [ ] **Step 1:** Install the skill from this checkout into a scratch copy of a small repo with a UI (Tailwind or CSS variables), and run it. Expected: `DESIGN.md` with tokens that match the code, a lint result or "lint skipped", and the rule written once in `AGENTS.md`.
- [ ] **Step 2:** Run it a second time. Expected: no second rule and no lost prose.
- [ ] **Step 3:** Report what wasn't exercised: the image source, the URL without a browser, and monorepos.
