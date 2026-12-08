# setup-design-md: give a repo a DESIGN.md agents must follow

Status: approved for build, 8 December 2026. Size: a small change.

## Why

Agents building UI guess at colors, fonts and spacing, and hand-roll
components a design library already provides. Google Labs'
[DESIGN.md](https://github.com/google-labs-code/design.md) format describes a
visual identity to agents: YAML tokens plus prose rationale in ten ordered
sections. The user wants a skill that writes and maintains that file and makes
agents bound by it.

## Goals

- Write a `DESIGN.md` from any of three sources, picked from what the skill
  finds and named to the user:
  - **Existing UI:** tokens from the code (Tailwind config, CSS variables,
    theme files, the design library's theme). Ask the user only for rationale
    and taste.
  - **New project:** interview the user for everything.
  - **Image or URL the user passes:** a URL is read through computed styles in
    a browser when the agent has one, else its HTML and CSS. Image values are
    estimates: mark them approximate and confirm each with the user.
- Always write a binding rule into the repo's agent instruction file.
- Record the design library, when one is used, so agents use it.

## Non-goals

- Exporting to Tailwind or DTCG, generating components, inventing a visual
  identity.
- Changing `write-docs`. Linking `DESIGN.md` from its README Docs section is a
  separate follow-up on its own branch.

## Anti-goals

- Invented taste: prose (overview, rationale, Do's and Don'ts) comes only from
  the user. Unfilled sections are omitted, as the spec allows, never padded.
- Editing code to match the file.
- A dependency on another skill: it ships in `repo-kit` and works alone.

## Decisions

- **Name:** `setup-design-md`, in `repo-kit`. Naming rule, recorded in
  `AGENTS.md`: `setup-*` writes files that instruct agents; `write-*` writes
  docs that describe the repo for people. `write-docs` keeps its name.
- **Format:** when `npx @google/design.md` is available, take the format from
  `spec` and run `lint` after writing. Otherwise use `assets/DESIGN.md`, a
  template mirroring spec version `alpha` exactly (ten sections in order, same
  token schema), and report that lint was skipped.
- **Location:** one `DESIGN.md` at the root; per app in a monorepo whose apps
  look different.
- **Themes:** light and dark in one file, as grouped tokens
  (`colors.light.*`, `colors.dark.*`).
- **Existing `DESIGN.md`:** update in place, keep human prose, show the
  changes before writing.
- **File vs code mismatch:** the file states what the design should be, so the
  code does not win by default. List each mismatch; the user decides each.
- **Reference vs code:** an image or URL is the intended design. Write from it;
  report where the code differs as work to do.
- **Design library:** detected from dependencies (e.g. shadcn/ui, MUI, Chakra,
  Radix, Ant Design). Its theme is a token source. Recorded in Components with
  `@` references to its component folder, plus a "don't hand-roll what
  `<library>` provides" line in Do's and Don'ts. On a new project, ask whether
  one was chosen; never recommend one.
- **Binding rule, always written, never asked:** into `AGENTS.md` if it exists;
  else `CLAUDE.md` if it exists; else create a minimal `AGENTS.md`. One file
  only (a `CLAUDE.md` that imports `AGENTS.md` is covered by `AGENTS.md`).
  Never written twice. In a monorepo, it names each file's path. Text:

  > **Design — binding.** Read `DESIGN.md` before any UI work. Use only its
  > tokens; never hard-code a color, font, size, radius or spacing it doesn't
  > define. Build with `<library>` components; don't hand-roll one it
  > provides. If something you need isn't in `DESIGN.md`, stop and ask; don't
  > invent it.

  The library sentence appears only when a library is used.
- **Portability:** written in actions, no platform tool names; runs in Claude
  Code, Codex, Gemini CLI. Ends with "What NOT to do".

## Approaches

1. **Part of `write-docs`** as a conditional fifth doc. Reuses its
   check-against-code step, but `write-docs` reads code for facts, while
   DESIGN.md is binding, often precedes any code, and needs an interview.
   Rejected.
2. **A separate `repo-kit` skill.** Works with or without code, keeps the alpha
   format's churn in one place. **Picked.**

## Repo changes

- `skills/setup-design-md/SKILL.md` and `assets/DESIGN.md`.
- `setup-design-md` in `repo-kit`'s `skills` in
  `.claude-plugin/marketplace.json`.
- README and `AGENTS.md`: the new skill, the layout tree, and the naming rule.
- `scripts/check.sh`: the template keeps the ten spec sections in order.

## Left to the builder

- Exact SKILL.md step order and wording.
- How token extraction is phrased per source (which files to read first).
