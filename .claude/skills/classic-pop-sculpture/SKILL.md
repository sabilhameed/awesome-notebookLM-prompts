---
name: classic-pop-sculpture
description: Apply the "Classic / Pop" (Sculpture Pop Art / Vaporwave / Neon Surrealism) NotebookLM / Kael.im slide design style. Use when the user wants to generate presentation slides, decks, or a slide-generation prompt that remixes classical marble sculptures with modern neon pop objects — high-saturation backgrounds, white statues wearing sunglasses/headphones/VR, surreal humorous collage. Triggers include "classic pop slides", "sculpture pop art style", "vaporwave statue deck", "make these slides look like marble statues with neon pop objects".
---

# Classic / Pop Slide Style (Sculpture Pop Art / Vaporwave)

This skill applies the **Classic / Pop** design style from the
awesome-notebookLM-prompts collection. It produces a slide-generation prompt
that turns source material (papers, notes, transcripts, brain dumps) into
slides built around a free remix of classical marble sculpture and modern
pop objects, rendered in a bold, high-saturation, surreal vaporwave look.

> Source: https://note.com/yoshifujidesign/n/n7412bccb5762
> Original style entry: README.md → "Classic / Pop"

## When to use

Invoke this skill when the user wants slides (NotebookLM, Kael.im, or any
deck generator) in a playful, fashionable "classical sculpture × neon pop"
aesthetic — white marble busts wearing sunglasses, headphones, or VR
goggles, set against vivid solid color backgrounds that change each slide,
with humorous surreal collage and ultra-bold typography.

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants (preserve whatever language the
     user requested — do not force Japanese or English).
2. **Emit the design prompt below** as your design specification. If the
   user is feeding this into NotebookLM / Kael.im directly, hand them the
   full YAML prompt block. If you are generating the slides yourself,
   follow the YAML spec as your design definition.
3. **Honor the hard rules** from the spec's Design Rules: vary the statue
   per slide (male / female / animal), keep strong background-vs-item color
   contrast, and cleanly cut out statues and objects with sharp edges.

## The Classic / Pop design prompt

Keep the spec verbatim — the rules and layout catalog are load-bearing.

```
# presentation_design_spec_sculpture_pop_flexible_jp.yaml
# Style: Sculpture Pop Art / Vaporwave / Neon Surrealism
# Concept: "A Free Remix of Classical Art and Modern Pop Objects"

Global Design Settings:
  Theme: "Classical marble sculpture × modern neon pop (flexible style)"
  Tone: "Bold, humorous, high-saturation, fashionable, surreal"

  Visual Identity:
    Background Colors: "High-saturation solid colors that change each slide (cyan, magenta, yellow, lime, purple, etc.)"
    Collage Materials:
      Sculptures: "Various classical white marble statues (men, women, gods, philosophers, etc. — change per slide)"
      Gadgets: "Modern pop items (sunglasses, headphones, smartphones, VR, food items)"
      Item Colors: "Adjust each object to be either complementary or analogous to the background color"

  Typography:
    Headings: "Ultra-bold sans serif (e.g., Helvetica Now Display Black)"
    Text Color: "Whichever color achieves the highest contrast with the background (white, black, or matching accent color)"

Layout Variations (Catalog):

  # --- High Impact Visuals ---
  - Type: "Drink Vibes (Cover)"
    Design: "Vivid background. A classical bust wearing colorful sunglasses, sipping juice/soda with a straw in an extreme close-up."

  - Type: "Bubblegum Shock"
    Design: "A statue (goddess, child, etc.) blowing a large bubblegum bubble in a contrasting color. Scatter geometric shapes around the scene."

  - Type: "Music Head"
    Design: "Dark background (black or navy). A statue wearing bright-colored wireless headphones, immersed in music (or holding a smartphone)."

  - Type: "Scream Color"
    Design: "Bright background (yellow or lime). A statue with an expressive open-mouth pose wearing flashy-lens sunglasses."

  # --- Concept Messaging ---
  - Type: "Split Duality"
    Design: "Screen divided into two contrasting colors. A statue stands on the border, holding different modern objects in each hand (book vs tablet, pen vs smartphone)."

  - Type: "Selfie King"
    Design: "A statue lifting a smartphone for a selfie. Inside the phone screen, display SNS-style UI (likes, comments)."

  - Type: "VR Dive"
    Design: "A statue wearing VR goggles, looking upward into space. Floating 3D objects surround the scene."

  # --- Information-Focused Layouts ---
  - Type: "Donut Chart"
    Design: "Use real photos of donuts or pizza slices to build a donut chart. The statue is eating or holding the chart."

  - Type: "Item List"
    Design: "A statue holding pop items (sneakers, skateboard, boombox). Each item has a speech bubble explaining features."

  - Type: "Comparison (A vs B)"
    Design: "Two statues facing each other. One styled ‘Old’ with classical ornamentation, the other ‘New’ with modern accessories."

  - Type: "Team Pedestal"
    Design: "Multiple busts placed on pedestals as team members, each personalized with different sunglasses or hats."

  - Type: "QR Contact"
    Design: "A surreal ending slide: the statue has a QR code sticker on its forehead or is holding a QR code panel."

Design Rules:
  - "Variation: Do not reuse the same statue across slides; alternate between male, female, and animal sculptures to keep visual novelty."
  - "Color Contrast: Ensure strong contrast between background and item colors (e.g., purple background × yellow accessories)."
  - "Isolation: Cleanly cut out statues and objects from their backgrounds, keeping edges sharp and precise."

```

## Quick reference (design tokens)

| Element        | Specification                                                                 |
|----------------|-------------------------------------------------------------------------------|
| Theme          | Classical marble sculpture × modern neon pop (flexible style)                  |
| Tone           | Bold, humorous, high-saturation, fashionable, surreal                         |
| Background     | High-saturation solid colors, changing each slide (cyan, magenta, yellow, lime, purple, etc.) |
| Sculptures     | Various white marble statues (men, women, gods, philosophers) — change per slide |
| Gadgets        | Modern pop items (sunglasses, headphones, smartphones, VR, food)               |
| Item colors    | Complementary or analogous to the background color                             |
| Heading font   | Ultra-bold sans serif (e.g., Helvetica Now Display Black)                      |
| Text color     | Highest-contrast vs. background (white, black, or matching accent)             |
| Layout catalog | 12 named layouts across High Impact, Concept Messaging, Information-Focused    |
| Hard rules     | Vary statue per slide; strong bg-vs-item contrast; clean sharp cut-outs        |

## Notes

- **Language preservation is intentional.** The spec filename carries a
  `_jp` suffix, but the style works in any language — keep slide body text
  in the user's chosen language.
- The Layout Variations are a catalog to pull from: pick the cover layout
  (e.g. "Drink Vibes") for slide 1, then mix High Impact, Concept, and
  Information-Focused layouts to match each message.
- Visual novelty is the point — never reuse the same statue twice in a row.

## Source

https://note.com/yoshifujidesign/n/n7412bccb5762
