---
name: neo-retro-dev-deck
description: Apply the "Neo-Retro Dev Deck / Pixel-Infographic Editorial" NotebookLM / Kael.im slide design style. Use when the user wants to generate presentation slides, decks, or a slide-generation prompt in a retro-futuristic, developer-centric, pixel-art-meets-startup aesthetic — cream grid-paper backgrounds, thick black outlines, hot pink / yellow / cyan color blocks, 8-bit icons, and confident, opinionated builder copy. Triggers include "neo-retro dev deck style", "pixel infographic slides", "make these slides look like 90s computer manuals", "retro developer slide deck", "pixel-art editorial deck".
---

# Neo-Retro Dev Deck / Pixel-Infographic Editorial Slide Style

This skill applies the **Neo-Retro Dev Deck / Pixel-Infographic Editorial**
design style from the awesome-notebookLM-prompts collection. It produces a
slide-generation prompt that turns source material (papers, notes,
transcripts, brain dumps) into presentation-ready decks that feel like
annotated engineering notes — 90s computer manuals crossed with modern AI
dev-tool marketing and pixel-art startup slides.

> Source: README.md → "Neo-Retro Dev Deck / Pixel-Infographic Editorial"
> (documented directly in the repo README; no external source link)

## When to use

Invoke this skill when the user wants slides (NotebookLM, Kael.im, or any
deck generator) in a retro-futuristic, developer-centric, editorial
infographic style — light cream grid-paper backgrounds, thick black
outlines, high-contrast hot pink / yellow / cyan color blocks, low-res
8-bit/16-bit pixel-art icons, and short, declarative, slightly rebellious
builder copy. Example phrasings: "neo-retro dev deck", "pixel infographic
editorial", "make these slides look like a 90s computer manual / pixel-art
dev tool", "controlled-imperfection collage deck".

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants (the style preserves whatever
     language the user requested — headlines can mix that language with
     English; do not force a specific language).
2. **Emit the design prompt below**, substituting the user's content and
   language where indicated. If the user is feeding this into NotebookLM /
   Kael.im directly, hand them the full prompt block. If you are generating
   the slides yourself, follow the prompt as your design specification.
3. **Honor the hard rules**: cream grid-paper background, strict
   high-contrast palette with thick black outlines, pixel-art icons only,
   short declarative copy with no marketing fluff, and controlled
   imperfection (assembled, not perfectly aligned). No gradients, no
   realistic photos, no soft shadows, no corporate templates.

## The Neo-Retro Dev Deck design prompt

Keep the language-mixing caveats verbatim — the rules are load-bearing.

```
Overall Style Name
Neo-Retro Dev Deck / Pixel-Infographic Editorial
1. Core Visual Identity
Aesthetic:
Retro-futuristic, developer-centric, editorial infographic style
Feels like:
90s computer manuals
modern AI dev tools marketing
pixel-art meets startup slide deck
Mood:
Confident, playful, opinionated, slightly rebellious
“Builders explaining the future, not selling fluff”
2. Canvas & Background
Use a light cream / off-white grid paper background
Subtle square grid (engineering notebook feel)
Grid lines very light, never distracting
Slides should feel like annotated engineering notes, not corporate PPTs
3. Typography System
Primary headline font:
Bold, heavy sans-serif with strong geometry
Black text
Slightly condensed
High contrast against background
Language mixing:
Headlines can be "the language should be what users said in the prompt" + English mixed
English sub-labels under "the language should be what users said in the prompt" titles (small, clean)
Hierarchy:
Huge bold headline blocks
Medium sub-titles
Small explanatory captions below icons or boxes
4. Color Palette (Strict)
Use high-contrast blocks with thick black outlines:
Hot Pink (agent / brain / intelligence concepts)
Bright Yellow (editor / code / tools)
Cyan / Light Blue (browser / web / execution)
Black (text, borders)
White / cream (background)
Each section = one dominant color block
5. Layout Language
Stacked modular blocks
Rectangles with thick black borders
Slight overlaps allowed (intentional, collage-like)
Horizontal bars for section headers
Card-based structure for steps, evolution, layers
Slides should feel assembled, not perfectly aligned
(controlled imperfection)
6. Iconography & Graphics
Use pixel-art style icons, including:
Rocket
Robot / agent
Gear
Code brackets
Browser window
Chat bubbles
Icons should look:
Low-resolution
8-bit or 16-bit inspired
Flat colors, black outline
Decorative elements:
Small gears
Arrows
Chevrons <>
Pixel sparks / motion lines
7. Content Patterns (Very Important)
A. “System Architecture” Slides
Use stacked layers with labels
Each layer:
One color
One icon
One bold title
One short explanatory line
Example structure:
Agent Manager
AI Editor
Agent-Controlled Browser
B. “Evolution / Timeline” Slides
Left → right progression
Each step in its own box:
Auto-complete
Chat
Agent
New Model (highlighted)
Final step should be visually larger and more colorful
C. “Manifesto / Thesis” Slides
One huge headline in a boxed frame
Minimal text
Surrounded by playful icons
Feels like a statement, not documentation
8. Tone of Text
Short
Declarative
Slightly opinionated
No marketing fluff
Good:
“Agents execute tasks autonomously”
“Coding enters the agent era”
Bad:
“Empowering users with cutting-edge solutions”
9. What to Avoid
No gradients
No realistic photos
No soft shadows
No corporate templates
No minimalism for its own sake
This is expressive, not quiet
10. Generation Instruction (Critical)
Generate multiple slides following this exact visual system.
Maintain consistency in:
grid background
color usage
icon style
typography hierarchy
Slides should look like they belong to one cohesive deck, not individual posters.
```

## Quick reference (design tokens)

| Element        | Specification                                                              |
|----------------|---------------------------------------------------------------------------|
| Background     | Light cream / off-white grid paper; subtle light square grid              |
| Text / borders | Black; thick black outlines on every block                               |
| Accent: pink   | Hot Pink → agent / brain / intelligence concepts                         |
| Accent: yellow | Bright Yellow → editor / code / tools                                    |
| Accent: cyan   | Cyan / Light Blue → browser / web / execution                           |
| Section rule   | Each section = one dominant color block                                  |
| Headline font  | Bold, heavy, slightly condensed geometric sans-serif (black)            |
| Hierarchy      | Huge headline → medium sub-title → small captions under icons/boxes      |
| Icons          | Pixel-art, 8-bit/16-bit, flat colors, black outline (rocket, robot, gear, code brackets, browser, chat) |
| Layout         | Stacked modular rectangles, slight overlaps, controlled imperfection     |
| Copy tone      | Short, declarative, opinionated; no marketing fluff                      |
| Hard avoids    | No gradients, realistic photos, soft shadows, corporate templates        |

## Notes

- **Language mixing is intentional.** The repeated "the language should be
  what users said in the prompt" caveats are deliberate — headlines may mix
  the user's chosen language with English, with small clean English
  sub-labels beneath the main titles.
- Lean into the three content patterns (System Architecture / Evolution
  Timeline / Manifesto) to keep a multi-slide deck cohesive.
- This is expressive, not quiet: controlled imperfection and collage-like
  overlaps are features, not bugs.

## Source

Documented directly in this repository's `README.md` under the heading
"Neo-Retro Dev Deck / Pixel-Infographic Editorial". No external source link.
