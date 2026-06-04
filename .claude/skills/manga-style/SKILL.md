---
name: manga-style
description: Apply the "Manga style" NotebookLM / Kael.im slide design style. Use when the user wants slides, decks, or study material rendered as a comic/manga story — turning information into a narrative panel-based format that is fun and easy to remember. Triggers include "manga style", "comic style slides", "turn this into a manga", "make this a comic so it's easier to remember", "manga-style summary".
---

# Manga Style Slide Style

This skill applies the **Manga style** design style from the
awesome-notebookLM-prompts collection. It turns source material into a
comic/manga story so understanding goes deeper through "fun," making the
content easier to relate to and remember.

> Source: https://x.com/kawai_design
> Original style entry: README.md → "Manga style"

## When to use

Invoke this skill when the user wants slides or learning material presented
as a comic/manga — telling the information as a story with panels and
characters so it is more memorable and easier to connect to their own
situation. Example phrasings: "manga style", "comic style slides", "turn
this into a manga", "make this a comic so it sticks."

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the manga should cover.
   - The **output language** the user wants (the style preserves whatever
     language the user requested — do not force Japanese or English).
2. **Emit the design prompt below**. If the user is feeding this into
   NotebookLM / Kael.im directly, hand them the full prompt block. If you
   are generating the material yourself, follow the prompt as your design
   specification.
3. **Honor the hard rules**: turn the information into a comic/story format,
   keep it fun, and frame it so the reader can relate it to their own
   situation for easier recall.

## The Manga style design prompt

Keep the text verbatim — the intent is load-bearing.

```
Understanding becomes deeper with "fun." Sometimes, it's recommended to turn information into a comic and input it along with a story. You can relate it to your own situation, and it's easier to remember.
```

## Quick reference (design tokens)

| Element     | Specification                                                       |
|-------------|--------------------------------------------------------------------|
| Format      | Comic / manga panels with a story                                  |
| Goal        | Deeper understanding through "fun"                                 |
| Hook        | Relate content to the reader's own situation                       |
| Benefit     | Easier to remember / more memorable                               |
| Language    | Whatever language the user requested                              |

## Notes

- This entry is intentionally a short, open-ended creative directive rather
  than a strict color/typography spec — the value is the storytelling
  approach, so lean into characters, panels, and narrative.
