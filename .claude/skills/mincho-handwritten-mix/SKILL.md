---
name: mincho-handwritten-mix
description: Apply the "Mincho font + Handwritten MIX" NotebookLM / Kael.im slide design style. Use when the user wants to generate presentation slides, decks, or a slide-generation prompt in a fashion-magazine aesthetic — a yellow background with black text, large dynamic modern serif (Mincho) headlines, unique fashion photography, and scattered handwriting/sticker accents. Triggers include "mincho handwritten style", "fashion magazine slides", "yellow background serif slides", "make these slides look like a chic fashion editorial".
---

# Mincho Font + Handwritten MIX Slide Style

This skill applies the **Mincho font + Handwritten MIX** design style from the
awesome-notebookLM-prompts collection. It produces a slide-generation prompt
that turns source material (papers, notes, transcripts, brain dumps) into
presentation-ready decks with a bold fashion-magazine editorial look.

> Source: https://x.com/kawai_design
> Original style entry: README.md → "Mincho font + Handwritten MIX"

## When to use

Invoke this skill when the user wants slides (NotebookLM, Kael.im, or any
deck generator) styled like a chic fashion magazine — a yellow background
with black text, large dynamic modern serif (Mincho) typography, unique
fashion photography, and pop handwriting or sticker accents scattered
throughout for a stylish editorial layout.

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants (preserve whatever language the
     user requested — do not force Japanese or English).
2. **Emit the design prompt below**. If the user is feeding this into
   NotebookLM / Kael.im directly, hand them the full prompt block. If you are
   generating the slides yourself, follow the prompt as your design
   specification.
3. **Honor the hard rules**: yellow background, black text, large dynamic
   modern serif placement, fashion-magazine boldness, and scattered
   handwriting/sticker touches for a pop and chic feel.

## The Mincho font + Handwritten MIX design prompt

```
Yellow background, black text, large dynamic modern serif font placement, stylish, photos are unique fashion photography, with pop and chic touches like handwriting or stickers scattered throughout, bold layout like a fashion magazine
```

## Quick reference (design tokens)

| Element      | Specification                                                       |
|--------------|--------------------------------------------------------------------|
| Background   | Yellow                                                             |
| Text         | Black                                                              |
| Headline font| Large dynamic modern serif (Mincho), stylish placement            |
| Photography  | Unique fashion photography                                        |
| Accents      | Pop and chic handwriting or stickers scattered throughout         |
| Layout       | Bold, fashion-magazine style                                      |

## Notes

- The serif/Mincho headlines should be placed large and dynamically — the
  typography is the centerpiece, treated like a fashion-editorial spread.
- The handwriting and sticker accents add the "pop and chic" looseness that
  contrasts with the bold serif type.
