---
name: sharp-edged-minimalism
description: Apply the "Sharp-Edged Minimalism" (Refined Minimal Portfolio) NotebookLM / Kael.im slide design style. Use when the user wants to generate presentation slides, decks, or a slide-generation prompt in a professional, architectural, whitespace-driven minimal aesthetic with top-left navigation, a strict grid, jet-black text on light gray, and a large catalog of layout variations. Triggers include "sharp-edged minimalism", "minimal portfolio slides", "architectural minimal deck", "refined minimal whitespace presentation", "make these slides look like a design studio portfolio".
---

# Sharp-Edged Minimalism Slide Style

This skill applies the **Sharp-Edged Minimalism** (Refined Minimal Portfolio)
design style from the awesome-notebookLM-prompts collection. It produces a
slide-generation spec that turns source material (papers, notes, transcripts,
brain dumps) into clean, presentation-ready decks with an architectural,
whitespace-first minimal aesthetic and a rich catalog of layout variations.

> Source: https://x.com/yoshifujidesign/status/1997878247322001626
> Original style entry: README.md → "sharp-edged minimalism:"

## When to use

Invoke this skill when the user wants slides (NotebookLM, Kael.im, or any deck
generator) styled as a refined minimal portfolio — professional, architectural,
sharp-edged minimalism with top-left section navigation, a strict grid system,
generous negative space, jet-black text on light gray or white, and the option
to pick from a catalog of layout types (title typography, text + data emphasis,
card grid, full-screen graphic, dark-mode diagram, timelines, charts, and more).

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants (the style preserves whatever
     language the user requested — do not force Japanese or English; the body
     uses a Gothic typeface in the user's language).
2. **Emit the design spec below**, substituting the user's content and language
   where indicated. If the user is feeding this into NotebookLM / Kael.im
   directly, hand them the full YAML spec block. If you are generating the
   slides yourself, follow the spec as your design specification and choose
   appropriate layout variations from the catalog per slide.
3. **Honor the hard rules**: strict grid alignment, intentional large negative
   space, top-left section number + title on every slide, jet-black accents for
   bold lines and emphasis, body text in the user's requested language.

## The Sharp-Edged Minimalism design spec

Keep the YAML verbatim — the rules and the layout catalog are load-bearing.
The body typeface uses the language the user requested in the prompt.

```
# presentation_design_spec_minimal_jp.yaml
# Style: Refined Minimal Portfolio
# Characteristics: Top-left navigation, aesthetics of whitespace, grid-based layout

Global Design Settings:
  Tone: "Professional, architectural, sharp-edged minimalism"
  Color Palette:
    Base: "#E9E9E9 (light gray) or #FFFFFF (white)"
    Text: "#000000 (jet black) or #333333 (dark gray)"
    Accent: "#000000 (black) – used for bold lines and emphasized text"
    Special: "Dark mode (black background) – used for slides that need emphasis"
  Typography:
    Headings: "English sans-serif (e.g., Helvetica Now, Inter). Bold and decoratively positioned."
    Body: "(the language what users requested in the prompt) Gothic typeface. Small size with generous letter spacing and line height." But the language should be what users said in the prompt.
  Common Layout Rules:
    Navigation: "Place a small section number and title such as '01. INTRODUCTION' in the top-left (or top-right) of every slide."
    Grid: "Use a strict grid system to align elements."
    Whitespace: "Intentionally leave large areas empty (negative space) to create a sense of luxury."

Layout Variations (Catalog):
  - Type: "Title Typography"
    Design: "Scattered layout. Randomly place award badges or keywords like stamps. The central title is small, bold, and restrained."

  - Type: "Text + Data Emphasis"
    Design: "Asymmetrical split. Narrative text on the left, oversized numbers (black) on the right. Include thin divider lines."

  - Type: "Card Grid"
    Design: "Tightly spaced grid. Arrange high-quality images with a web-like interaction feel, such as text appearing on mouse-over."

  - Type: "Full-Screen Graphic"
    Design: "Office interior photography occupying the full screen (or more than half). Concrete textures, desks lined with Macs. Reduce saturation for a cool tone. Add a very small caption in the bottom-left."

  - Type: "Photo + List Split"
    Design: "50:50 split. Left: architectural or abstract photography. Right: data list (bold headings + light-weight descriptions). Used for company info. Bold item names, thin body text. Generous spacing; avoid overcrowding." But the language should be what users said in the prompt. 

  - Type: "Minimal Map"
    Design: "Silhouette-style map. Light gray background with a white map. Use ultra-thin callout lines to indicate locations."

  - Type: "Vertical Timeline"
    Design: "Vertical axis. A single thin line with text branching left and right. Clean chronological order."

  - Type: "Bubble Chart / Venn Diagram"
    Design: "Wireframe style. Black background with thin white line art. Semi-transparent overlapping circles."

  - Type: "Dialogue (Chat Style)"
    Design: "Minimal conversational format. Not comic speech bubbles, but simple text blocks with bold speaker names."

  - Type: "Chronological List"
    Design: "Rhythmic list. Large years (e.g., 2024) on the left, descriptions on the right. Strong contrast in font sizes."

  - Type: "Dark Mode Diagram"
    Design: "Intellectual tech aesthetic. Black background with thin white lines connecting nodes. Constellation- or network-like appearance. Circles connected by fine lines or geometric patterns, expressing a fusion of technology and creativity."

  - Type: "3-Step Columns"
    Design: "Typography-driven columns. Large numbers (01, 02, 03) act as pillars. No icons; rely on typographic contrast."

  - Type: "Logo Grid"
    Design: "Monochrome grid. Convert all logos to black or gray and align them in a strict grid."

  - Type: "Two Columns (Problem vs Solution)"
    Design: "Sharp contrast. A thick black vertical line separates 'Problem' and 'Solution'. Text aligned in block form."

  - Type: "Centered Layout (Dark Mode)"
    Design: "Cinematic. A small video thumbnail or key visual centered on a black background. Add an emotional English tagline."

  - Type: "Formula / Flow Diagram"
    Design: "Mathematical style. Expressions like 'A × B = C' rendered in large serif type. Minimal arrows."

  - Type: "Arrow Steps"
    Design: "Linear process. Place text inside large arrows. High contrast (black arrows with white text)."

  - Type: "Chart"
    Design: "Precision data. Graphs with thin lines ending in small black dots. Scientific instrument-like appearance."

```

## Quick reference (design tokens)

| Element       | Specification                                                       |
|---------------|--------------------------------------------------------------------|
| Base / bg     | Light gray `#E9E9E9` or White `#FFFFFF`                             |
| Text          | Jet black `#000000` or dark gray `#333333`                          |
| Accent        | Black `#000000` — bold lines and emphasized text                   |
| Special mode  | Dark mode (black background) for emphasis slides                    |
| Heading font  | English sans-serif (Helvetica Now, Inter), bold, decorative         |
| Body font     | Gothic typeface in the user's language; small, generous spacing     |
| Navigation    | Small section number + title (e.g. `01. INTRODUCTION`) top-left     |
| Grid          | Strict grid system for alignment                                   |
| Whitespace    | Intentional large negative space for a luxurious feel               |
| Layouts       | Pick from the catalog (title typography, data emphasis, card grid, full-screen graphic, timelines, dark-mode diagram, charts, etc.) |

## Source

source: https://x.com/yoshifujidesign/status/1997878247322001626?s=20
