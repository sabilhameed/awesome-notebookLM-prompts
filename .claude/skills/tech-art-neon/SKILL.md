---
name: tech-art-neon
description: Apply the "Tech / Art / Neon" (Constructivism / Tech-Art / Avant-Garde) NotebookLM / Kael.im slide design style. Use when the user wants to generate presentation slides, decks, or a slide-generation prompt with an "Architecture of Intelligence" look — warm-gray paper backgrounds, charcoal text, neon-yellow geometric accents, architectural draft lines, monochrome cut-out collage, and technical-drawing layouts. Triggers include "tech art neon style", "constructivism slides", "neon collage deck", "blueprint / technical drawing slides", "make these slides look avant-garde and structural".
---

# Tech / Art / Neon Slide Style (Constructivism / Tech-Art)

This skill applies the **Tech / Art / Neon** design style from the
awesome-notebookLM-prompts collection. It produces a slide-generation prompt
that turns source material (papers, notes, transcripts, brain dumps) into
slides with an avant-garde, structural "Architecture of Intelligence" feel —
warm matte paper backgrounds, neon-yellow geometry, architectural draft
lines, and clean monochrome cut-out collage.

> Source: https://note.com/yoshifujidesign/n/n7412bccb5762
> Original style entry: README.md → "Tech / Art / Neon"

## When to use

Invoke this skill when the user wants slides (NotebookLM, Kael.im, or any
deck generator) in an intellectual, future-oriented, gallery/blueprint
aesthetic — fine grid backgrounds, line-art wireframes partially filled in
neon yellow, target-scope concentric rings, radar charts, and strictly
grid-aligned small text with typewriter-style numbers.

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants (preserve whatever language the
     user requested — do not force Japanese or English).
2. **Emit the design prompt below** as your design specification. If the
   user is feeding this into NotebookLM / Kael.im directly, hand them the
   full YAML prompt block. If you are generating the slides yourself,
   follow the YAML spec as your design definition.
3. **Honor the hard rules** from the spec's Design Rules: limit the palette
   to three colors (beige background, monochrome photos, neon yellow
   geometry); never place photos as plain rectangles (always cut out the
   subject); and respect the layering order grid → neon shapes → cut-out
   photo → foreground text.

## The Tech / Art / Neon design prompt

Keep the spec verbatim — the color limits, layering order, and layout
patterns are load-bearing.

```
# presentation_design_spec_neon_collage_jp.yaml
# Source: Uploaded Image (1bce448a...jpg)
# Style: Constructivism / Tech-Art / Avant-Garde
# Concept: "Architecture of Intelligence"

Global Design Settings:
  Tone: "Avant-garde, structural, intellectual, artistic, future-oriented"

  Visual Identity:
    Background Color: "Warm gray / beige (#E0E0D0) — matte, paper-like texture"
    Text Color: "Charcoal gray (#333333) — not pure black"
    Accent Color: "Neon Yellow (#DFFF00) — used for geometric shapes"
    Line Color: "Ultra-thin gray lines (0.5pt), similar to architectural draft lines"

  Typography:
    Headings: "Mix of serif (Didot, Bodoni) and sans serif (Helvetica)"
    Body: "Small-size text aligned strictly to the grid"
    Numbers: "Typewriter-style fonts (Courier New)"

Slide Composition Patterns:

  # --- Cover / Concept ---
  Section: "Cover / Concept"
  Layout Type: "Triple Collage"
  Design Details:
    - "Structure: Screen divided into three sections with grid lines"
    - "Visuals: Monochrome cut-out portraits"
    - "Accents: Neon yellow circles and squares behind or in front of the subject"
    - "Decoration: Concentric rings (target-scope style) placed around the focal point"

  # --- Analysis / Diagram ---
  Section: "Analysis / Dissection"
  Layout Type: "Technical Drawing"
  Design Details:
    - "Background: Fine grid similar to graph paper"
    - "Main: Line-art / wireframe illustrations of products or concepts, partially filled in neon yellow"
    - "Annotations: Thin leader lines with blueprint-style labels (e.g., Fig.1, Fig.2)"

  # --- Process / Flow ---
  Section: "Process / Flow"
  Layout Type: "Geometric Connection"
  Design Details:
    - "Elements: Neon yellow circles, squares, triangles"
    - "Connections: Dotted or dashed lines linking shapes to express logic flow"
    - "Photography: Use shapes as masks to embed monochrome photos inside them"

  # --- Data / Infographic ---
  Section: "Data / Infographic"
  Layout Type: "Radar Chart Art"
  Design Details:
    - "Chart: Large spiderweb-style radar chart across the slide"
    - "Data Lines: Thick neon yellow plotting lines"
    - "Background: Subtle texture resembling old maps or blueprints"

Design Rules:
  - "Color Limitation: Use only three main colors — beige (background), monochrome (photos), neon yellow (geometry)"
  - "Collage: Never place photos as plain rectangles; always cut out the subject cleanly"
  - "Layering Order: Grid background → neon geometric shapes → monochrome cut-out photo → foreground text"

```

## Quick reference (design tokens)

| Element       | Specification                                                              |
|---------------|---------------------------------------------------------------------------|
| Tone          | Avant-garde, structural, intellectual, artistic, future-oriented          |
| Background    | Warm gray / beige `#E0E0D0` — matte, paper-like texture                    |
| Text          | Charcoal gray `#333333` (not pure black)                                   |
| Accent        | Neon Yellow `#DFFF00` — used for geometric shapes                          |
| Lines         | Ultra-thin gray `0.5pt`, architectural draft style                         |
| Heading font  | Mix of serif (Didot, Bodoni) and sans serif (Helvetica)                   |
| Body          | Small-size text aligned strictly to the grid                              |
| Numbers       | Typewriter-style (Courier New)                                             |
| Layouts       | Triple Collage (cover), Technical Drawing, Geometric Connection, Radar Chart Art |
| Color limit   | Only three colors: beige bg, monochrome photos, neon yellow geometry       |
| Layering      | Grid background → neon shapes → monochrome cut-out photo → foreground text |
| Hard rule     | Never plain-rectangle photos; always cleanly cut out the subject           |

## Notes

- **Language preservation is intentional.** The spec filename carries a
  `_jp` suffix, but the style works in any language — keep slide body text
  in the user's chosen language.
- The four Layout Types map to slide roles: use Triple Collage for the
  cover/concept, Technical Drawing for analysis, Geometric Connection for
  process/flow, and Radar Chart Art for data/infographics.
- The strict three-color limit and the grid → geometry → photo → text
  layering order are what hold the avant-garde, blueprint feel together.

## Source

https://note.com/yoshifujidesign/n/n7412bccb5762
