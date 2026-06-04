---
name: studio-mockup-premium
description: Apply the "Studio / Mockup / Premium" NotebookLM / Kael.im slide design style. Use when the user wants to generate presentation slides, decks, or a slide-generation prompt in a high-end Apple-style product mockup aesthetic — clean tech, premium 3D device mockups (Studio Display, MacBook Pro, iPad, iPhone 16 Pro), studio lighting, electric purple and acid yellow accents, oversized typography. Triggers include "studio mockup style", "premium Apple mockup slides", "modern UI clean tech deck", "make these slides look like an Apple product showcase".
---

# Studio / Mockup / Premium Slide Style

This skill applies the **Studio / Mockup / Premium** design style from the
awesome-notebookLM-prompts collection. It produces a slide-generation prompt
that turns source material (papers, notes, transcripts, brain dumps) into
clean, presentation-ready decks in a high-quality Apple-device-mockup,
modern-UI, clean-tech aesthetic — concept: "Showcase in Perfection."

> Source: https://note.com/yoshifujidesign/n/n7412bccb5762
> Original style entry: README.md → "Studio / Mockup / Premium"

## When to use

Invoke this skill when the user wants slides (NotebookLM, Kael.im, or any
deck generator) styled as a premium product showcase — high-resolution 3D
Apple device mockups, studio lighting with soft shadows, card-based UI grids,
oversized numbers, and electric purple / acid yellow accents on white,
light-gray, or jet-black backgrounds. Good for product launches, tech demos,
SaaS/UI showcases, and anything that should feel "high-quality, advanced,
clean, refined, professional."

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants (the style preserves whatever
     language the user requested — English is used large, the user's language
     small; do not force Japanese or English).
2. **Emit the design prompt below**, substituting the user's content and
   language where indicated. If the user is feeding this into NotebookLM /
   Kael.im directly, hand them the full prompt block. If you are generating
   the slides yourself, follow the prompt as your design specification.
3. **Honor the hard rules**: high-resolution mockups with no visible pixels,
   realistic screen reflections/gloss, device screens occupying 70–80% of the
   slide, devices allowed to overflow the slide edge, and spacious minimal UI
   spacing.

## The Studio / Mockup / Premium design prompt

Replace any "(the language ... users ...)" placeholders with the target
language before sending. Keep the rest verbatim — the spec is load-bearing.

```
# presentation_design_spec_premium_mockup_jp.yaml
# Source: Uploaded Images (Apple Device Mockups with Modern UI)
# Style: Premium Mockup / Modern UI / Clean Tech
# Concept: "Showcase in Perfection"

Global Design Settings:
  Tone: "High-quality, advanced, clean, refined, professional"

Color Palette:
  Background:
    - "#FFFFFF (pure white)"
    - "#F5F5F7 (very light gray, studio-like)"
    - "#000000 (jet black, switching by slide)"
  Accent Colors:
    - "#8D59E9 (Electric Purple – main action color)"
    - "#EBE021 (Acid Yellow – highlight points & badges)"
  Sub Colors:
    - "#D8E2EC (pale blue-gray for cards and base areas)"
    - "#2D2D2D (charcoal for text and UI parts)"

Visual Identity:
  Devices: "High-quality 3D mockups of Apple products (Studio Display, MacBook Pro, iPad, iPhone 16 Pro)"
  UI Screen Design:
    Background: "Jet black (#000000) or vivid gradients (purple, yellow, orange)"
    Typography: "Extra-bold sans serif (e.g., Helvetica Now Display Bold) in white"
    Layout: "Card-based UI, grid layout, oversized numbers"

Typography:
  Headings: "Blocky sans serif type with a large jump ratio. English large, (the language should be what users said in the prompt) small."
  Body: "Thin gray gothic font. For emphasis, place text on black (#000000), white (#FFFFFF), Electric Purple (#8D59E9), or Acid Yellow (#EBE021)."

Common Layout Rules:
  - "Studio Lighting: Apply soft shadows under devices to create a realistic studio environment."
  - "Screen as Hero: Device screens should occupy 70–80% of the slide area."
  - "Crop/Overflow: Allow part of the device to extend beyond slide boundaries for scale and impact."

Layout Variations:
  - Type: "Hero Display"
    Design: "Center the Studio Display with a black-background UI and ultra-bold white title (e.g., 'STUDIO DISPLAY MOCKUPS'). Large English title, small (the language should be what users said in the prompt) subtitle."

  - Type: "Floating Mobile"
    Design: "Float an iPhone mockup in mid-air showing an app UI. Add blurred accent-colored lighting behind it."

  - Type: "Grid Interface"
    Design: "Inside a MacBook screen, arrange colorful UI cards (purple, cyan, yellow) in a clean grid."

  - Type: "Dark Mode Presentation"
    Design: "Device screen in dark mode. Use white + Acid Yellow for high-contrast emphasis."

  - Type: "Angle Shot"
    Design: "Show device from a diagonal side angle to highlight thinness and texture. Add spec info in the whitespace."

  - Type: "Split Screen"
    Design: "Left: half a device mockup. Right: large typography. Ensure seamless connection between screen colors and background."

  - Type: "Card Grid (Text Only)"
    Design: "Extend the device’s UI layout to the whole slide. Place white or purple cards on #D8E2EC."

  - Type: "Big Typography"
    Design: "Black background (#000000) with massive white ultra-bold text. English large, (the language what users requested in the prompt) very small. Use thin white dividers."

  - Type: "Split UI"
    Design: "Left: large numbers ('16', '3680'). Right: descriptive text. Wrap in card-like frames."

  - Type: "Feature List Card"
    Design: "White background with rounded gray band (#F5F5F7). Inside: aligned icons + text, large English title, small (the language should be what users said in the prompt) subtitle."

Design Rules:
  - "High Resolution: All mockup images must be high resolution with no visible pixels."
  - "Reflection & Gloss: Reproduce realistic screen reflections for premium feel."
  - "UI Spacing: Device UI should also follow a spacious, minimal layout."

```

## Quick reference (design tokens)

| Element        | Specification                                                                 |
|----------------|-------------------------------------------------------------------------------|
| Tone           | High-quality, advanced, clean, refined, professional                          |
| Background     | Pure white `#FFFFFF`, light gray `#F5F5F7`, or jet black `#000000` (per slide) |
| Accent         | Electric Purple `#8D59E9` (main action), Acid Yellow `#EBE021` (highlights/badges) |
| Sub colors     | Pale blue-gray `#D8E2EC` (cards/base), Charcoal `#2D2D2D` (text/UI)           |
| Devices        | High-quality 3D Apple mockups (Studio Display, MacBook Pro, iPad, iPhone 16 Pro) |
| Headings       | Blocky sans serif, large jump ratio; English large, user-language small        |
| Body           | Thin gray gothic; emphasis on black/white/purple/yellow                       |
| UI typography  | Extra-bold sans serif (e.g., Helvetica Now Display Bold) in white             |
| Screen size    | Device screens occupy 70–80% of slide; allow device overflow off the edge     |
| Lighting       | Soft shadows under devices; realistic studio environment                      |
| Hard rules     | High resolution (no visible pixels), realistic reflection/gloss, spacious minimal UI |

## Notes

- **Language preservation is intentional.** The repeated "(the language ...
  users ...)" caveats in the YAML are deliberate — English is shown large and
  the user's chosen language small. Keep them.
- Best paired with high-resolution 3D Apple device mockups, studio lighting,
  card-based UI grids, and oversized numbers.
- Pick from the ten Layout Variations (Hero Display, Floating Mobile, Grid
  Interface, Dark Mode Presentation, Angle Shot, Split Screen, Card Grid,
  Big Typography, Split UI, Feature List Card) to vary slides across the deck.
