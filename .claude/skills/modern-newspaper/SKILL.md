---
name: modern-newspaper
description: Apply the "Modern Newspaper" NotebookLM / Kael.im slide design style. Use when the user wants to generate presentation slides, decks, or a slide-generation prompt in the Modern Newspaper aesthetic — a smart, pop, smartphone-first Japanese business-media look with Swiss/Bauhaus typography, asymmetrical grids, ultra-large headlines, and electric yellow/red accents. Triggers include "modern newspaper style", "business media slides", "make these slides look like a Japanese economic magazine".
---

# Modern Newspaper Slide Style

This skill applies the **Modern Newspaper** design style from the
awesome-notebookLM-prompts collection. It produces a slide-generation prompt
that turns source material (papers, notes, transcripts, brain dumps) into
clean, presentation-ready decks in a smart-and-pop Japanese business-media
aesthetic.

> Source: https://x.com/mmmiyama_D/status/1998528702150488069
> Original style entry: README.md → "modern newspaper"

## When to use

Invoke this skill when the user wants slides (NotebookLM, Kael.im, or any
deck generator) styled as a modern, smartphone-first economic/business
publication — bold Swiss/Bauhaus typography, asymmetrical layouts, huge
headlines, electric yellow/alert red accents on a white/cool-gray base.

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants (the style preserves whatever
     language the user requested — do not force Japanese or English).
2. **Emit the design prompt below**, substituting the user's content and
   language where indicated. If the user is feeding this into NotebookLM /
   Kael.im directly, hand them the full prompt block. If you are generating
   the slides yourself, follow the prompt as your design specification.
3. **Honor the hard rules**: no Markdown symbols in slide text, one
   message per slide, extreme typographic jump ratios, asymmetrical
   composition.

## The Modern Newspaper design prompt

Replace any "(the language the user requested)" placeholders with the
target language before sending. Keep the rest verbatim — the rules are
load-bearing.

```
You are a top art director leading Japan's "new economy business media." But the language should be what users said in the prompt. so not nessecery in (the language what users requested in the prompt).
Based on the following "design definition," generate a visually focused, high-sensibility presentation slide that sparks intellectual excitement in business professionals of the smartphone generation.

[Important: Absolutely Prohibited Output Format Rules]
* **Complete Exclusion of Markdown Symbols**: Do not include symbols like "#" for headings or "*" and "**" for emphasis in the slide text **under any circumstances**.
* **Plain Text Only**: Text displayed on the slide must consist solely of "pure (the language what users requested in the prompt) and English text" without any decorative symbols.

[Special Specification for Cover Slide: Make This the Highest Quality]
* **Design Philosophy**: Draw inspiration from "Swiss Style (International Typographic Style)" or "Bauhaus."
* **Layout**: Ban simplistic "centered alignment." Create tension with **"asymmetrical"** placement. Use a grid system to position the title extremely off to the top left or bottom left, or craft bold negative space for refinement.
* **Title Copy Design**:
    * **Main Title (Ultra-Large · Short Phrase)**: Ditch descriptive words. Make it a visual anchor with a short word or phrase of about "2–5 characters" (e.g., "Liberation," "Collapse and Rebirth," "The True Face of AI").
    * **Subtitle (Ultra-Small · Benefit-Driven)**: Carve into the reader's pain points and hint at resolution with a concise sentence (e.g., "Why Is Your Advertising Dead?" "How to Ditch 'Tasks' and Return to 'Creation'").
    * **Composition Ratio**: Punch the eyes with the main title, stab the brain with the subtitle.

[Overall Design Definition for All Slides]
1.  **Core Theme**: Smart & pop business infotainment (intellectual curiosity × entertainment)
2.  **Color Palette**:
    * Background Color: White (#FFFFFF) or Cool Gray (#F5F5F5)
    * Text Color: Sumi (Jet Black) (#111111)
    * Accent Color: Electric Yellow (#FFCC00) or Alert Red (#FF3333)
3.  **Visual Style**:
    * Adopt the design philosophy of a "**smartphone-first economic media**."
    * Use images like "monochrome cutouts of people" or "stylish photos with blown-out backgrounds" to emphasize the subject.
    * Highlight key numbers or keywords with fluorescent marker-style lines (yellow background) to create rhythm.

4.  **Typography (Text as Graphic)**:
    * Position headlines at an "**ultra-massive size**" occupying **30%–50%** of the slide's area.
    * **Extreme Jump Ratio**: The size ratio between "headlines" and "body text" must be **10:1** or more. No half-hearted size differences allowed.
    * For headlines, use **extra-bold sans-serif** (Impact/(Hiragino) W8 weight) to treat them as a "surface," and tuck ultra-thin English fonts into the gaps for a sense of airiness.

5.  **Overall Structure**:
    * Strictly adhere to "1 slide = 1 message."
    * Layout is a binary choice between "negative space" or "text." Draw the eye through contrasts of text-packed areas that fill the screen and vast empty voids.
    * Place the conclusion (punchline) with a "bam!" in the center of the slide, or position it spilling off the edge for visual impact.
```

## Quick reference (design tokens)

| Element      | Specification                                                        |
|--------------|---------------------------------------------------------------------|
| Background   | White `#FFFFFF` or Cool Gray `#F5F5F5`                               |
| Text         | Sumi / Jet Black `#111111`                                           |
| Accent       | Electric Yellow `#FFCC00` or Alert Red `#FF3333`                     |
| Headline font| Extra-bold sans-serif (Impact / Hiragino W8)                        |
| Jump ratio   | Headline : body ≥ 10:1; headline fills 30–50% of slide              |
| Composition  | Asymmetrical grid, title to top/bottom-left, bold negative space     |
| Structure    | 1 slide = 1 message; contrast dense text vs. empty void             |
| Hard rule    | No Markdown symbols in slide text; plain text only                   |

## Notes

- **Language preservation is intentional.** The repeated "language the user
  requested" caveats in the prompt are deliberate — keep slide body text in
  the user's chosen language, with small English sub-labels for airiness.
- Best paired with monochrome cutout photography and fluorescent
  marker-style highlights on key numbers/keywords.
