---
# DESIGN.md format, spec version alpha (github.com/google-labs-code/design.md, docs/spec.md).
# Replace every <placeholder>. Drop a token group you have no values for and
# list it under `omitted` with the reason. Delete these comments when done.
version: alpha
name: <design system name>
description: <one line, optional>
# omitted:
#   - section: motion
#     reason: <why>
colors:                      # Color: any CSS color; hex "#RRGGBB" preferred
  primary: "<#RRGGBB>"
  # light:                   # themes as nested groups: colors.light.*, colors.dark.*
  #   surface: "<#RRGGBB>"
  # dark:
  #   surface: "<#RRGGBB>"
typography:                  # Typography: fontFamily, fontSize, fontWeight, lineHeight, letterSpacing, fontFeature, fontVariation
  body-md:
    fontFamily: <family>
    fontSize: <Dimension: px | em | rem>
rounded:                     # <scale-level>: Dimension
  md: <Dimension>
spacing:                     # <scale-level>: Dimension or number
  md: <Dimension>
motion:                      # Motion: duration, delay (Duration, ms), timingFunction
  state-change:
    duration: <Duration, e.g. 100ms>
    timingFunction: <CSS easing>
components:                  # backgroundColor, textColor, typography, rounded, padding, size, height, width
  button-primary:
    backgroundColor: "{colors.primary}"
---

## Overview

<The look and feel in a few sentences, in the owner's words.>

## Colors

<Each color: its descriptive name, its token, and the role it plays.>

## Typography

<Each type style: where it is used and why.>

## Layout

<Grid, spacing rhythm, and how the spacing scale is applied.>

## Elevation & Depth

<How surfaces are layered: shadows, borders, tonal steps.>

## Shapes

<Corner rounding and shape language, and where each level applies.>

## Motion & Micro-interaction

<What moves and what doesn't, duration rhythm, easing, reduced motion.>

## Voice & Content Strategy

<Tone, capitalization, terminology, action labels, empty and error states.>

## Components

<The component kit. When a design library is used, name it and point at its components with `@<path>` references.>

## Do's and Don'ts

<Guardrails, one per line, starting with "Do" or "Don't".>
