---
name: digital-neo-pop
description: Apply the "Digital / Neo / Pop" (Vitamin Pop / Digital Neo) NotebookLM / Kael.im slide design style. Use when the user wants bright, SNS-friendly slides with organic amoeba/cloud blob shapes, neon pink/cyan/purple colors, dot patterns, outline gothic headlines, and a catalog of pop layouts (donut charts, bubble clusters, sticker grids, organic timelines). Triggers include "digital pop style", "neo pop slides", "vitamin pop", "organic blob slide design", "SNS-friendly pop deck".
---

# Digital / Neo / Pop Slide Style

This skill applies the **Digital / Neo / Pop** (Vitamin Pop / Digital Neo)
design style from the awesome-notebookLM-prompts collection. It produces
bright, fluid, SNS-friendly slides combining a "Digital Pop × Academic"
tone — organic amoeba/cloud shapes, neon-sign colors, dot patterns, and a
catalog of pop layout variations for high information density.

> Source: https://note.com/yoshifujidesign/n/n7412bccb5762
> Original style entry: README.md → "Digital / Neo / Pop"

## When to use

Invoke this skill when the user wants a vivid, playful-yet-informative deck:
white/light-gray dot-pattern base, vivid pink/cyan/purple neon colors, black
outlines and outline text, organic wavy blob motifs, pop illustration icons
(blobs with eyes), and varied pop layouts (donut charts, lollipop charts,
bubble clusters, sticker grids, organic timelines, SNS chat frames).
Example phrasings: "digital pop style", "neo pop slides", "vitamin pop",
"organic blob slide design", "SNS-friendly pop deck."

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants.
2. **Emit the design prompt below** (a full YAML design spec). If the user
   is feeding this into NotebookLM / Kael.im directly, hand them the full
   prompt block. If you are generating the slides yourself, follow the spec
   as your design specification and pick from the Layout Variations catalog
   per slide.
3. **Honor the hard rules**: stick to the strict color palette (white/gray
   dot base; vivid pink, cyan, purple; black for text/outlines); use
   organic hand-drawn wavy shapes (never rigid rectangles/circles); prefer
   pop illustration / abstract avatar icons over real-people photos; and
   keep clear rhythm between dense-text and visual-heavy pages.

## The Digital / Neo / Pop design prompt

Keep the text verbatim — the rules and catalog are load-bearing.

```
# presentation_design_spec_pop_jp.yaml
# Style: Vitamin Pop / Digital Neo
# Characteristics: Organic shapes, bright color palette, SNS-friendly visual tone

Global Design Settings:
  Design Theme: "Digital Pop × Academic"
  Tone & Manner: "Modern, fluid, friendly, high information density"

  Key Visuals:
    Motifs: "Organic amoeba-like or cloud-like shapes. Random placement around slide edges, partially cropped."
    Decorations: "Dot patterns, hand-drawn highlight strokes, SNS-style icon decorations"

  Color Palette:
    Base: "White (#FFFFFF) or light-gray dot-pattern background"
    Main Colors: "Vivid pink, cyan, purple (neon-sign inspired)"
    Accent: "Black (used for text and outlines to anchor the pop colors)"
    Chart Colors: "Gradient-filled bars (e.g., green → yellow)"

  Typography:
    Headings: "Bold gothic type. Impact-focused. Outline text (white fill + black stroke) allowed."
    Body: "Highly readable gothic sans serif."
    Numbers: "Large Western type for emphasis, especially percentages."

Design Guidelines:
  - Organic Shapes: "Use irregular, hand-drawn, wavy shapes rather than strict rectangles or circles to express community fluidity."
  - Icons: "Prefer pop illustrations or abstract avatar icons (shapes with eyes, abstract faces) over photos of real people."
  - Information Contrast: "Balance text-heavy slides with highly visual slides."

Layout Variations (Catalog):

  - Type: "Title Composition"
    Design: "Place an organic blob or cloud shape at the center and position the title inside it. Add small stars and sparkles around it."

  - Type: "Text + Data Pop"
    Design: "Split layout: left = text, right = colorful donut chart (vivid pink, cyan, purple). Emphasize numbers at extremely large scale."

  - Type: "Organic Timeline"
    Design: "A wavy vertical line like a plant stem. Use leaf/bud-like icons at timeline milestones."

  - Type: "Bubble Cluster"
    Design: "Overlapping translucent circles like soap bubbles. Use dot patterns in the background to enhance the pop feeling."

  - Type: "SNS Chat Style"
    Design: "A smartphone-style frame containing chat bubbles and icons. Important insights highlighted with bold text or marker strokes. Speakers represented by differently colored amoeba-shaped icons."

  - Type: "Concept Formula / Flow Diagram"
    Design: "Explain formulas like “Energy × Empathy” using hand-drawn arrows, icons, and crayon-like strokes."

  - Type: "Colorful Step Flow"
    Design: "Large arrow flowing left → right. Each step in a different color (cyan → purple → pink). Clearly marks progression."

  - Type: "Lollipop Chart"
    Design: "Use lollipop-style bars (round tips) or rounded bar charts. Color-code categories. Optionally overlay a line chart for combined visualization."

  - Type: "Sticker Grid"
    Design: "Slightly tilted square cards, appearing taped or stickered on the slide. Mimics a collage of sticky notes."

  - Type: "Character Ending"
    Design: "Place a cloud/amoeba character in the center. Arrange SNS icons (circular) around it to display contact information."

Additional Notes:
  - Organic Shapes: "Use hand-drawn, wavy shapes—not rigid geometric forms—to convey community fluidity."
  - Icons: "Mix monochrome cut-out photos with bright pop illustrations and abstract avatar icons (eyes, blobs) to maintain friendliness."
  - Information Contrast: "Ensure clear rhythm between dense-text pages and visual-heavy pages."

```

## Quick reference (design tokens)

| Element        | Specification                                                       |
|----------------|--------------------------------------------------------------------|
| Theme          | Digital Pop × Academic; modern, fluid, friendly, high density       |
| Background     | White `#FFFFFF` or light-gray dot-pattern                          |
| Main colors    | Vivid pink, cyan, purple (neon-sign inspired)                      |
| Accent         | Black (text + outlines to anchor the pop colors)                   |
| Chart colors   | Gradient-filled bars (e.g., green → yellow)                        |
| Headings       | Bold gothic, impact-focused; outline text (white fill, black stroke)|
| Body           | Highly readable gothic sans serif                                  |
| Numbers        | Large Western type, especially percentages                        |
| Motifs         | Organic amoeba / cloud blobs, edge placement, partially cropped    |
| Decorations    | Dot patterns, hand-drawn highlight strokes, SNS-style icons        |
| Icons          | Pop illustrations / abstract avatars (eyes, faces) over real photos|
| Layout catalog | Title blob, Text+Data Pop, Organic Timeline, Bubble Cluster, SNS Chat, Concept Formula, Colorful Step Flow, Lollipop Chart, Sticker Grid, Character Ending |

## Notes

- The spec is a full YAML "design definition" plus a layout catalog — pick a
  layout type per slide to vary the deck while keeping the strict palette.
- Maintain "Information Contrast": alternate dense-text pages with
  visual-heavy pages for rhythm.
