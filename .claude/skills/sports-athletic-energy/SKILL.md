---
name: sports-athletic-energy
description: Apply the "Sports / Athletic / Energy" NotebookLM / Kael.im slide design style. Use when the user wants to generate presentation slides, decks, or a slide-generation prompt in a high-energy athletic aesthetic — speed, impact, and heartbeat, with asphalt-black backgrounds, motion-blur action photography, bolt-lime and neon-orange accents, extra-bold italic gothic headlines, and skewed diagonal shapes. Triggers include "sports style slides", "athletic energy deck", "make these slides look fast and powerful", "Nike-style sports presentation".
---

# Sports / Athletic / Energy Slide Style

This skill applies the **Sports / Athletic / Energy** design style from the
awesome-notebookLM-prompts collection. It produces a slide-generation prompt
that turns source material (papers, notes, transcripts, brain dumps) into
high-energy, presentation-ready decks built on the concept "Speed, Impact,
and Heartbeat."

> Source: https://note.com/yoshifujidesign/n/n7412bccb5762
> Original style entry: README.md → "Sports / Athletic / Energy"

## When to use

Invoke this skill when the user wants slides (NotebookLM, Kael.im, or any
deck generator) styled as a passionate, fast-paced, powerful, competitive
sports campaign — asphalt-black backgrounds, motion-blur action shots,
bolt-lime / neon-orange accents, extra-bold italic gothic headlines, and
skewed/diagonal shapes. Good for launches that need urgency and impact,
performance/metrics storytelling, competitive comparisons, and rallying
calls-to-action.

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants (the style preserves whatever
     language the user requested — do not force Japanese or English).
2. **Emit the design prompt below**, substituting the user's content and
   language where indicated. If the user is feeding this into NotebookLM /
   Kael.im directly, hand them the full prompt block. If you are generating
   the slides yourself, follow the prompt as your design specification.
3. **Honor the hard rules**: keep the black-to-transparent gradient overlay
   on photos, place page numbers inside angled diagonal-cut shapes, and skew
   rectangles/images or use parallelogram shapes for dynamism.

## The Sports / Athletic / Energy design prompt

Keep the spec verbatim — the rules are load-bearing.

```
# presentation_design_spec_sports_active_jp.yaml
# Style: Sports / Athletic / Energy
# Concept: "Speed, Impact, and Heartbeat"

Global Design Settings:
  Tone: "Passionate, fast-paced, powerful, competitive"

  Color Palette:
    Base: "#111111 (asphalt-like black)"
    Text: "#FFFFFF (white)"
    Accent:
      - "#CCFF00 (Bolt Lime)"
      - "#FF4500 (Neon Orange)"
    Gradient: "Overlay a black-to-transparent gradient on top of photos"

  Typography:
    Headings: "Extra-bold italic gothic type (Impact, Din Condensed, etc.)"
    Body: "Italic sans serif type"
    Numbers: "Stencil-style or jersey-style sports typography"

  Common Layout Rules:
    Navigation: "Place page numbers inside angled, diagonal-cut shapes"
    Shapes: "Skew rectangles or images, or use parallelogram shapes"

Layout Variations:
  - Type: "Action Cut"
    Design: "Use dynamic background photography (motion blur, running shots). Place large italic text in the foreground, overlapping the athlete or subject."

  - Type: "VS Layout"
    Design: "Divide the screen diagonally. Bottom-left = your side (strengths). Top-right = competitor (challenges). Use a jagged lightning-like divider."

  - Type: "Speed Meter"
    Design: "Display achievements or metrics in the style of a car speedometer or stadium scoreboard."

  - Type: "Highlight Stripe"
    Design: "Place a bold diagonal stripe behind key words, as if marked with a fast, energetic brush or marker."

```

## Quick reference (design tokens)

| Element        | Specification                                                       |
|----------------|--------------------------------------------------------------------|
| Tone           | Passionate, fast-paced, powerful, competitive                      |
| Base           | Asphalt-like black `#111111`                                        |
| Text           | White `#FFFFFF`                                                     |
| Accent         | Bolt Lime `#CCFF00`, Neon Orange `#FF4500`                          |
| Gradient       | Black-to-transparent gradient overlaid on photos                   |
| Headings       | Extra-bold italic gothic (Impact, Din Condensed, etc.)             |
| Body           | Italic sans serif                                                  |
| Numbers        | Stencil-style or jersey-style sports typography                    |
| Navigation     | Page numbers inside angled, diagonal-cut shapes                    |
| Shapes         | Skew rectangles/images, or use parallelogram shapes               |
| Layout types   | Action Cut, VS Layout, Speed Meter, Highlight Stripe              |

## Notes

- The energy comes from motion-blur action photography, diagonal/skewed
  geometry, and the lime/orange accents punching out of the asphalt-black
  base — lean into contrast and movement.
- Pick from the four Layout Variations (Action Cut, VS Layout, Speed Meter,
  Highlight Stripe) to vary slides across the deck.
