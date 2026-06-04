---
name: deformed-flat-persona
description: Apply the "Deformed Flat Persona" NotebookLM / Kael.im slide design style. Use when the user wants to generate presentation slides, decks, or a slide-generation prompt featuring flat-color illustrations of slightly deformed people with thick outlines, gentle tones, and minimal solid backgrounds. Triggers include "deformed flat persona style", "flat character illustration slides", "thick-outline mascot slides", "make these slides with simple flat people illustrations".
---

# Deformed Flat Persona Slide Style

This skill applies the **Deformed Flat Persona** design style from the
awesome-notebookLM-prompts collection. It produces a slide-generation prompt
that turns source material (papers, notes, transcripts, brain dumps) into
presentation-ready decks built around flat, slightly deformed character
illustrations with thick outlines.

> Source: https://x.com/kawai_design
> Original style entry: README.md → "Deformed Flat Persona"

## When to use

Invoke this skill when the user wants slides (NotebookLM, Kael.im, or any
deck generator) styled around flat-color illustrations of people drawn with a
slightly deformed form and thick outlines, using gentle white-mixed tones (up
to three colors) on a single solid flat-color background.

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants (preserve whatever language the
     user requested — do not force Japanese or English).
2. **Emit the design prompt below**. If the user is feeding this into
   NotebookLM / Kael.im directly, hand them the full prompt block. If you are
   generating the slides yourself, follow the prompt as your design
   specification.
3. **Honor the hard rules**: flat colors only, slightly deformed people with
   thick outlines, gentle tones with a bit of white mixed in, a maximum of 3
   colors, and a single solid flat-color background.

## The Deformed Flat Persona design prompt

```
# Style:
- Flat colors

# Illustration:
- A person with slightly deformed form
- Thick outlines

# Color:
- Gentle tones with a bit of white mixed in
- Up to 3 colors allowed

# Outline:
- Thick

# Background:
- Solid flat color with 1 color
```

## Quick reference (design tokens)

| Element       | Specification                                       |
|---------------|-----------------------------------------------------|
| Style         | Flat colors                                         |
| Illustration  | A person with a slightly deformed form              |
| Outline       | Thick                                               |
| Color         | Gentle tones with a bit of white mixed in           |
| Color count   | Up to 3 colors allowed                              |
| Background    | Solid flat color, 1 color                           |

## Notes

- The color limit (up to 3) and gentle white-mixed tones are load-bearing —
  they keep the look soft and cohesive across the deck.
- Thick outlines on the deformed figures are the defining visual signature.
