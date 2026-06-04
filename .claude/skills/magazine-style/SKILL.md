---
name: magazine-style
description: Apply the "Magazine style" NotebookLM / Kael.im slide design style. Use when the user wants slides or a deck rendered as a mature-cute, sophisticated magazine-style editorial — large cutout model/product photo, asymmetric speech bubbles, NO.1/NO.2 numbered sections, crop marks in the corners, and a matte dusty-pink palette. Triggers include "magazine style", "editorial magazine layout", "make these slides look like a fashion magazine", "mature-cute magazine design".
---

# Magazine Style Slide Style

This skill applies the **Magazine style** design style from the
awesome-notebookLM-prompts collection. It compiles source material into a
mature-cute, sophisticated magazine-style editorial layout — large center
cutout photo, asymmetric speech bubbles, numbered sections, crop marks, and
a matte pink palette.

> Source: https://x.com/tetumemo/status/1996930284500201685?s=20
> Original style entry: README.md → "Magazine style"

## When to use

Invoke this skill when the user wants slides that read like a polished
fashion/lifestyle magazine spread — feminine, trendy, mature-cute, with a
deep-etched hero photo, hand-drawn speech bubbles, and poster-like crop
marks. Example phrasings: "magazine style", "editorial magazine layout",
"make these slides look like a fashion magazine", "mature-cute magazine
design."

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the editorial should compile.
   - The **output language** the user wants (the style preserves whatever
     language the user requested — do not force Japanese or English).
2. **Emit the design prompt below**, substituting the user's source content
   and language. If the user is feeding this into NotebookLM / Kael.im
   directly, hand them the full prompt block. If you are generating the
   slides yourself, follow the prompt as your design specification.
3. **Honor the hard rules**: deep-etched center cutout photo, asymmetric
   speech bubbles, NO.1/NO.2 numbered sections, L-shaped crop marks in the
   four corners, matte dusty/shell pink background, and avoid the listed
   "Expressions to Avoid" (childish vivid colors, flashy gradients, heavy
   shadows).

## The Magazine style design prompt

Keep the text verbatim — the rules are load-bearing.

```
# Instructions
Please compile [Source Information] in a [mature-cute, sophisticated magazine-style editorial design].

# Layout Requirements
・Place a large cutout photo of the subject (model woman or product) in the center, emphasizing movement or pose
・Place speech bubbles or text boxes asymmetrically in the left and right margins
・Distribute main points as small sections numbered like "NO.1" "NO.2"
・Place a vertical text box (white background) at the edge of the screen (e.g., right side) and insert a catchy copy
・Place L-shaped lines resembling crop marks ("trim marks") in the four corners to create a poster or page-like feel
・Format: Landscape (4:3 or 3:2), high resolution
・But the language should be what users said in the prompt.

# Design Requirements
・Background color: Matte, subdued tone stylish pink (dusty pink or shell pink)
・Main image: Use a photo with the background completely removed (deep etching)
・Decorative elements: Use hand-drawn style speech bubbles, simple circles, and thin straight lines as accents
・Fonts: Headings in sophisticated Gothic or Mincho, comments in hand-drawn style font for a casual feel
・In speech bubbles or text boxes, write key points from the source information in emotional handwritten text of a young woman
・Color palette: Matte pink for background, charcoal gray or black for text, white for accents
・Overall atmosphere: Mature-cute, feminine, trendy, polished tone

# Expressions to Avoid
・Overly childish vivid colors, overly flashy gradients, heavy shadows
```

## Quick reference (design tokens)

| Element        | Specification                                                    |
|----------------|-----------------------------------------------------------------|
| Background     | Matte dusty pink or shell pink                                  |
| Text           | Charcoal gray or black                                          |
| Accents        | White                                                           |
| Hero image     | Center cutout (deep-etched, background fully removed)           |
| Headings font  | Sophisticated Gothic or Mincho                                  |
| Comments font  | Hand-drawn style (emotional handwritten, young-woman voice)     |
| Sections       | Numbered small sections "NO.1", "NO.2"                          |
| Decoration     | Hand-drawn speech bubbles, simple circles, thin straight lines  |
| Corners        | L-shaped crop / trim marks (poster feel)                        |
| Format         | Landscape (4:3 or 3:2), high resolution                         |
| Atmosphere     | Mature-cute, feminine, trendy, polished                         |
| Avoid          | Childish vivid colors, flashy gradients, heavy shadows          |

## Notes

- **Language preservation is intentional.** "But the language should be what
  users said in the prompt." — keep slide text in the user's chosen language.
- The "Expressions to Avoid" block is part of the spec; respect it to keep
  the mature-cute, not childish, tone.
