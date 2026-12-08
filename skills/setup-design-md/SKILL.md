---
name: setup-design-md
description: >
  Use when a repository needs a DESIGN.md, the design-system file coding agents
  read before building UI, or when an existing one needs updating — "set up
  DESIGN.md", "write our design system for agents", "extract the design tokens
  from this site / screenshot", "agents keep ignoring our colors". Writes the
  file and a binding rule in AGENTS.md or CLAUDE.md. Not for exporting tokens
  to Tailwind or DTCG, generating components, or designing a new visual
  identity.
argument-hint: "[image path or URL]"
---

# Setup DESIGN.md

Write the repository's design system as a `DESIGN.md` in Google's format
(github.com/google-labs-code/design.md): YAML tokens for exact values, plus
prose for why they exist and how to apply them. Then bind every agent to it.

The tokens can come from code, from an image or URL, or from the user. The
taste can only come from the user. A `DESIGN.md` that guesses at intent is
worse than none, because agents treat it as binding.

## Step 1 — Read before writing

1. `git status`, so existing work isn't mistaken for yours.
2. Any existing `DESIGN.md` files, root and per app.
3. `AGENTS.md` and `CLAUDE.md` at the root, and whether either already holds
   a block starting `**Design — binding.**`.
4. The dependencies, to find a design library (for example shadcn/ui, MUI,
   Chakra, Radix, Ant Design).
5. The token sources: the Tailwind config or `@theme` block, CSS custom
   properties, theme files, and the design library's theme.
6. Whether `npx @google/design.md spec` runs. It needs Node.js and network
   access. It's optional.

## Step 2 — Pick the source, and say which

Take the first that applies, and tell the user which one you're using and why:

1. **A reference the user passed**, an image path or a URL. That's the
   intended design.
2. **The existing UI**, when Step 1 found token sources.
3. **An interview**, when there's no UI and no reference. That's a new
   project, not an error.

**Monorepos:** write one root `DESIGN.md` when the apps share a look. When
they look different, ask which app or apps the file is for, and write one in
each app's folder.

## Step 3 — Collect the tokens

- **URL:** open the page in a browser if you have one, and read the computed
  styles of the body, headings, buttons, links, inputs and cards: colors,
  font families, sizes, weights, radius and spacing. Without a browser, fetch
  the HTML and its stylesheets and read the same values there.
- **Image:** read the colors, type and shapes from the picture. These values
  are estimates: mark each one as approximate. None is written until the user
  confirms it in Step 4.
- **Existing UI:** read the values from the sources Step 1 found. A design
  library's theme counts as a source.
- **Interview:** ask for each token group in turn. Accept "none" for any of
  them.

Name tokens by role (`primary`, `surface`, `on-surface`, `body-md`), not by
value. Write light and dark themes as grouped tokens in one file:
`colors.light.*` and `colors.dark.*`.

**Reference vs code:** when the user passed a reference and the repo also has
a UI, write the tokens from the reference. List every place the code
differs. Those differences are work still to do, never edits.

## Step 4 — Show it and ask once

In one message, show:

1. the source you used, and the tokens you collected;
2. every approximate value from an image, each to confirm or correct;
3. every mismatch between an existing `DESIGN.md` and the code. The file
   says what the design should be, so the code doesn't win by default: the
   user decides each one, file or code;
4. the prose the code can't show: the overview, the reason for each color
   and type style, and the Do's and Don'ts;
5. on a project with no design library, whether one has been chosen.

Never suggest a library, a palette, a font or a rule of your own. A section
the user leaves empty is omitted. If you can't ask, write only the tokens the
source gives exactly, omit every prose section, and report what's missing.

## Step 5 — Write `DESIGN.md`

- **The format:** when `npx @google/design.md spec` runs, follow its output.
  Otherwise follow `assets/DESIGN.md`, which mirrors spec version `alpha`.
  When the CLI's spec lists fewer sections or token groups than the template,
  follow the CLI. Keep the template's extra ones (Motion, Voice) only when
  the user gave content for them, in the template's order.
- **A new file:** start from `assets/DESIGN.md` and replace every
  placeholder. Drop the template's comments.
- **An existing file:** update it in place. Change only the tokens and
  sections the user confirmed, and keep everything else as written.
- **Omit, don't pad:** a section with no content is left out. A token group
  with no values is listed under `omitted`, with the user's reason if they
  gave one.
- **A design library:** name it in Components, point at its components with
  `@<path>` references (for example `@src/components/ui/button.tsx`), and add
  "Don't hand-roll a component `<library>` provides; use it" to Do's and
  Don'ts.

## Step 6 — Bind agents to it

Always do this, without asking. Write the block from `assets/design-rule.md`
into exactly one file:

1. `AGENTS.md`, if it exists. A `CLAUDE.md` that imports it is covered.
2. Else `CLAUDE.md`, if it exists.
3. Else create `AGENTS.md` holding only this block.

Fill it in:

- Keep the text between `<!-- if library -->` and `<!-- end library -->`
  only when a design library is used, with its name in place of `<library>`.
  Remove the markers either way.
- With `DESIGN.md` files per app, name each path in place of `DESIGN.md`.
- If a block starting `**Design — binding.**` already exists, replace that
  block. Never add a second one, and never write the rule into both files.

## Step 7 — Check and report

- When the CLI runs: `npx @google/design.md lint <path>` on each file
  written. Fix every error. Report the warnings, which include a warning
  about `motion` from CLI versions older than the spec.
- Without the CLI, say the lint was skipped and why.
- Confirm that every `{token.reference}` points at a token that exists, and
  that every `@` path exists.

Leave the changes uncommitted unless asked. Report the source used, each
file written, the rule's location, any mismatches left as work to do, and
what wasn't verified.

## What NOT to do

- Don't invent taste: no overview, rationale, or Do's and Don'ts the user
  didn't give, and no recommended library, palette, or font.
- Don't write an approximate value from an image before the user confirms it.
- Don't edit code to match `DESIGN.md`, or `DESIGN.md` to match code, without
  the user's call on each mismatch.
- Don't skip the binding rule, write it twice, or write it into both
  `AGENTS.md` and `CLAUDE.md`.
- Don't overwrite prose a person wrote in an existing `DESIGN.md`.
- Don't stop because the CLI is missing; use the template and say so.
- Don't export tokens to Tailwind or DTCG, or generate components.
