---
name: anti-gravity-artifact
description: Apply the "Anti-Gravity / Living Artifact Presentation" NotebookLM / Kael.im slide design style. Use when the user wants to generate presentation slides, decks, or a slide-generation prompt in a calm, minimal, Apple/DeepMind-grade aesthetic — pure white canvases, high negative space, soft low-opacity blue→cyan→violet gradient accents on the edges, clean rounded sans-serif typography, thin-line icons, and precise, slightly philosophical copy. Triggers include "anti-gravity style", "artifact deck", "living artifact presentation", "make these slides feel like a calm AI product launch", "DeepMind research deck style", "minimal airy slides".
---

# Anti-Gravity / Living Artifact Presentation Slide Style

This skill applies the **Anti-Gravity / Living Artifact Presentation**
design style from the awesome-notebookLM-prompts collection. It produces a
slide-generation prompt that turns source material (papers, notes,
transcripts, brain dumps) into a cohesive, product-narrative deck that
feels less like a slide deck and more like a living artifact — an interface
for ideas with Apple-level clarity and calm AI-infrastructure restraint.

> Source: README.md → "Anti-Gravity / Artifact Deck"
> (documented directly in the repo README; no external source link)

## When to use

Invoke this skill when the user wants slides (NotebookLM, Kael.im, or any
deck generator) in a minimal, airy, high-negative-space style — pure white
backgrounds, soft low-opacity blue→cyan→violet gradients only on
corners/edges (never behind text), clean rounded medium-bold sans-serif,
restrained calm-blue accents, thin-line outline icons, and clear, precise,
slightly philosophical copy with no hype. Example phrasings: "anti-gravity
style", "living artifact presentation", "artifact deck", "calm AI product
launch slides", "DeepMind / Apple research deck look", "minimal airy
slides where everything feels inevitable".

## How to apply

1. **Confirm the inputs** you have to work with:
   - The **source content** the slides should cover.
   - The **output language** the user wants (the style preserves whatever
     language the user requested as primary, with smaller/lighter English
     secondary labels; do not force a specific language).
2. **Emit the design prompt below**, substituting the user's content and
   language where indicated. If the user is feeding this into NotebookLM /
   Kael.im directly, hand them the full prompt block. If you are generating
   the slides yourself, follow the prompt as your design specification.
3. **Honor the hard rules**: white-space discipline, soft gradient accents
   only on edges (never behind text), one idea per slide, thin-line icons
   only, calm restrained color, precise non-hype copy. No pixel art, thick
   borders, bright blocks, collage, stickers, or loud contrasts. If it
   feels "fun", it's wrong; if it feels "inevitable", it's right.

## The Anti-Gravity / Living Artifact design prompt

Keep the language caveat verbatim — the rules are load-bearing.

```
Style Name
Anti-Gravity / Living Artifact Presentation
1. Core Concept (This Matters Most)
This presentation is not a slide deck.
It is a living artifact.
Visualizes thinking becoming structure
Feels like an interface for ideas
Calm, modern, confident, precise
Built for agents, systems, and future workflows
Think:
Apple-level clarity
Google DeepMind research decks
Calm AI infrastructure product launches
2. Overall Aesthetic
Minimal
Airy
High negative space
No visual noise
Everything feels intentional and breathable
Emotion:
“This system already works. We are just showing you.”
3. Background & Canvas
Pure white background as default
Add soft, flowing gradient accents:
Blue → cyan → violet
Very low opacity
Appears on corners or edges only
Never behind text
Gradients feel like:
Light
Motion
Energy
Anti-gravity fields
No hard shapes. No grids. No textures.
4. Typography System
Headlines
Clean, modern sans-serif
Slightly rounded geometry
Medium–bold weight
Calm authority (not aggressive)
Examples:
“Anti-gravity”
“Artifact”
“Agent-controlled Browser”
Language
(the language should be what users said in the prompt) primary
English secondary labels
English often smaller and lighter
Hierarchy
Large headline
One concise explanatory sentence
Short bullet or paragraph blocks
No long paragraphs.
5. Color System
Use very restrained color:
Primary text:
Black or very dark gray
Accent color:
Calm blue (used sparingly)
Used for:
Headline emphasis
Arrows
Key icons
Gradients are decorative, not structural
If everything looks calm and confident, it’s correct.
6. Layout Language
Left-aligned layouts
Clear reading flow
Wide margins
Lots of white space
Common structures:
Text on left, visual on right
Three-column feature cards
One idea per slide
Slides feel like product docs turned into visuals
7. Visual Metaphors
Use simple, conceptual metaphors:
A. Thought → Structure
Messy scribble illustration
Arrow
Clean diagram / checklist / UI
This shows:
“Agents turn ambiguity into artifacts.”
B. Interface as Proof
Realistic browser / app screenshots
Cursor highlights
Click indicators
Message:
“The agent actually does this.”
C. Cards as Capabilities
Soft rounded rectangles
Subtle shadows
Icon + title + 1–2 lines
No decoration beyond function.
8. Iconography
Thin-line icons
Outline style
Consistent stroke weight
Calm and professional
Examples:
Code brackets
Network / manager node
Browser window
Checklist
Diagram nodes
No pixel art. No emojis. No playful icons.
9. Motion & Flow (Implied)
Even in static slides, imply motion:
Arrows
Directional flow
Sequential layouts
Everything suggests systems in operation, not static diagrams.
10. Tone of Copy
Clear
Precise
Slightly philosophical
No hype language
Avoid:
Buzzwords
Marketing slogans
Emotional exaggeration
11. What to Avoid (Strict)
No pixel art
No thick borders
No bright blocks
No collage
No stickers
No loud contrasts
If it feels “fun”, it’s wrong.
If it feels “inevitable”, it’s right.
12. Generation Instruction (Important)
Generate a cohesive multi-slide presentation following this system.
Maintain:
White space discipline
Soft gradient accents
Calm typographic hierarchy
Minimal but meaningful visuals
Every slide should feel like part of one product narrative, not standalone posters.
```

## Quick reference (design tokens)

| Element       | Specification                                                                 |
|---------------|------------------------------------------------------------------------------|
| Background    | Pure white default; no grids, hard shapes, or textures                       |
| Gradient      | Soft blue → cyan → violet, very low opacity, corners/edges only, never behind text |
| Primary text  | Black or very dark gray                                                       |
| Accent        | Calm blue, used sparingly (headline emphasis, arrows, key icons)             |
| Headline font | Clean modern sans-serif, slightly rounded, medium–bold, calm authority      |
| Language      | User's requested language primary; smaller/lighter English secondary labels |
| Hierarchy     | Large headline → one concise sentence → short bullet/paragraph; no long paragraphs |
| Layout        | Left-aligned, wide margins, lots of white space; one idea per slide          |
| Common layouts| Text left / visual right; three-column feature cards                         |
| Icons         | Thin-line outline icons, consistent stroke weight (no pixel art, no emojis)  |
| Cards         | Soft rounded rectangles, subtle shadows, icon + title + 1–2 lines           |
| Copy tone     | Clear, precise, slightly philosophical; no hype/buzzwords/slogans            |
| Hard avoids   | No pixel art, thick borders, bright blocks, collage, stickers, loud contrasts |

## Notes

- **Language preservation is intentional.** The "(the language should be
  what users said in the prompt)" caveat is deliberate — keep slide text in
  the user's chosen language as primary, with smaller, lighter English
  secondary labels.
- The guiding heuristic is the litmus test from the prompt: "If it feels
  'fun', it's wrong. If it feels 'inevitable', it's right." Restraint and
  calm confidence are the goal.
- Imply motion even in static slides (arrows, directional flow, sequential
  layouts) so the deck reads as systems in operation, not static diagrams.

## Source

Documented directly in this repository's `README.md` under the heading
"Anti-Gravity / Artifact Deck" (style name: "Anti-Gravity / Living Artifact
Presentation"). No external source link.
