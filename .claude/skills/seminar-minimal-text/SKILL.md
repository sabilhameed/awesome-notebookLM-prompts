---
name: seminar-minimal-text
description: Apply the "Seminar / Minimal Text" NotebookLM / Kael.im slide design style. Use when the user wants to generate presentation slides, decks, or a slide-generation prompt for seminar use with minimal text — a white background, black text, red accent, sans-serif font, high-quality fashion-portrait photography, dynamic typography, and high-sensibility design. Triggers include "seminar slides", "minimal text deck", "slides for a seminar", "white black red minimal presentation", "make these slides clean for a talk".
---

# Seminar / Minimal Text Slide Style

This skill applies the **Seminar use, minimal text** design style from the
awesome-notebookLM-prompts collection. It produces a slide-generation prompt
that turns source material into clean, low-text decks suited to live seminars,
with a white background, black text, a red accent, and high-quality
fashion-portrait photography.

> Source: Kawai — https://x.com/kawai_design
> Original style entry: README.md → "For seminar use, minimal text"

## When to use

Invoke this skill when the user wants slides (NotebookLM, Kael.im, or any deck
generator) for seminar or talk use with minimal on-slide text — white
background, black text, red accent, sans-serif type, high-quality
fashion-portrait photos, dynamic typography, and a high-sensibility feel.

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants (preserve whatever language the
     user requested — do not force a specific language).
2. **Emit the design prompt below**. If the user is feeding this into
   NotebookLM / Kael.im directly, hand them the full prompt block. If you are
   generating the slides yourself, follow the prompt as your design spec and
   keep on-slide text minimal for seminar delivery.
3. **Honor the hard rules**: white background, black text, red accent,
   sans-serif font, high-quality fashion-portrait photography, dynamic
   typography, high-sensibility design, minimal text.

## The Seminar / Minimal Text design prompt

Keep the text verbatim.

```
White background, black text, red accent color, sans-serif font, high-quality photo like a fashion portrait, dynamic typography, high-sensibility design
```

## Quick reference (design tokens)

| Element     | Specification                                |
|-------------|----------------------------------------------|
| Background  | White                                        |
| Text        | Black                                        |
| Accent      | Red                                          |
| Font        | Sans-serif                                   |
| Photography | High-quality photo, like a fashion portrait  |
| Typography  | Dynamic                                       |
| Feel        | High-sensibility design                       |
| Structure   | Minimal text (seminar use)                    |

## Source

source: Kawai — https://x.com/kawai_design
