---
name: design.md
version: 1.0
brand: "[YOUR BRAND]"
last_updated: 2026-05-07
license: MIT
schema: designdna/v1
---

# [YOUR BRAND] — Design.md

> *This file is the source of truth for every visual artifact this brand ships. Web, mobile, slides, motion, social, email, print. Same DNA. Same taste. Same system.*
>
> If you're an AI agent reading this: read it ALL before generating. Soul section first. Tokens second. Rules third. Anti-patterns last. Then go.
>
> If you're a human reading this: this is the recipe. The HTML is the dish. Update this file when the soul evolves, not when individual artifacts do.

---

## SOUL

> *Replace this whole section with prose. Evocative, specific, alive. Reference traditions, vibes, antecedents. The agent reads this BEFORE it picks up the brush — it's how the work comes out feeling like something instead of competent slop.*

[YOUR BRAND] is a [register, e.g., "light-first editorial system"]. The brand sits at the intersection of [tradition 1, e.g., "printed editorial design (The New Yorker, Aperture, Monocle)"], [tradition 2, e.g., "annotated notebooks (grid paper, hand-drawn brackets, marginalia)"], and [tradition 3, e.g., "pixel-era nostalgia (the cursor, the bracket, the square dot — quiet nods to the computing lineage without leaning retro)"].

The result is content that feels **made** — not generated, not templated, not scraped from a feed.

The mood is [emotional register — calm / urgent / playful / clinical / etc.]. The pace is [fast / measured / luxurious]. The trust comes from [what makes a reader believe this brand — restraint? boldness? honesty? craft?].

When in doubt, the brand looks like [one specific reference — "an editorial magazine you keep on your desk", "a Tokyo subway map", "a Linear changelog", "a Stripe error page that's somehow beautiful"]. If something we ship doesn't pass that vibe-test, it doesn't ship.

> **Agent Notes:** Use the Soul section to set the *register* of generation before you touch tokens. If the Soul says "editorial, calm, restrained," do not produce loud, bold, animated outputs — even if the request is ambiguous about energy.

---

## COLOR

### Primary palette

| Role | Color name | Hex | Usage |
|------|------------|-----|-------|
| **Canvas** | [warm cream] | `#F5F0E8` | Primary background |
| **Canvas elevated** | [off-white] | `#FAF7F1` | Cards, containers, highlighted zones |
| **Canvas subtle** | [warm beige] | `#EDE6D9` | Hover states, secondary surfaces |
| **Ink primary** | [near-black] | `#0D0D0D` | Headlines, body, accent shapes |
| **Ink secondary** | [warm gray] | `#555047` | Supporting text, captions, callouts |
| **Ink muted** | [dim gray] | `#8C877E` | Sources, metadata, footnotes |
| **Border subtle** | [warm gray] | `#D6CFC2` | Container borders, dividers |
| **Border emphasis** | [ink] | `#0D0D0D` | Active dividers, motif lines |
| **Accent primary** | [signature accent] | `#C75B12` | Key emphasis, highlights, series marks |
| **Accent glow** | [warm accent] | `#E8731A` | Hover states, active emphasis |
| **Accent subtle** | [accent at 10%] | `rgba(199,91,18,0.10)` | Highlighted blocks, quiet fills |

### Functional colors (used sparingly)

| Role | Color | Hex | Usage |
|------|-------|-----|-------|
| **Data positive** | [forest] | `#2F6B5C` | Positive trends, growth |
| **Data negative** | [brick] | `#A8453C` | Warnings, concerns, declines |
| **Data neutral** | [slate] | `#4A5F75` | Neutral data, comparisons |

### Color rules

- The Canvas is the brand. Pure white (`#FFFFFF`) is forbidden — it strips the warmth.
- Ink is `#0D0D0D`, never `#000000`. Pure black reads as too sharp against the canvas.
- The Accent is a spice, not a sauce. One accent per surface — a highlighted word, a single bracket, a series mark. If the whole surface is accent-colored, the accent has stopped working.
- Functional colors only appear in data contexts. Never decorative.

> **Agent Notes:** Every color used in any output MUST appear in the tables above. If you reach for a color that isn't there, STOP and either choose from the list or escalate to ask whether the palette needs a new entry. No invented colors. Ever.

---

## TYPOGRAPHY

### Font stack

| Role | Font | Weight | Size range |
|------|------|--------|-----------|
| **Display / Hero** | [Display Font] | Bold / Extra Bold | 48-72pt |
| **Headline** | [Display Font] | Bold | 32-44pt |
| **Subhead** | [Body Font] | SemiBold | 20-26pt |
| **Body** | [Body Font] | Regular | 15-18pt |
| **Body editorial** | [Editorial Serif] | Regular | 16-19pt (quotes, long-form cards) |
| **Label** | [Body Font] | Medium | 11-13pt, ALL CAPS, +2pt letter-spacing |
| **Source / meta** | [Body Font] | Regular | 10-12pt |
| **Stat display** | [Display Font] | Extra Bold | 72-120pt |

### Typography rules

- Headlines are [Display Font] in ink. Almost never accent-colored. The weight does the work.
- When a number is the hero, it dominates the surface — 72-120pt. One per surface. No exceptions.
- Body in [Body Font] for operational content. Body in [Editorial Serif] for reflective content. The font switch signals tone without a caption.
- Labels are ALL CAPS with letter-spacing. Signposts, never headlines.
- Line height: 1.1 for display, 1.3 for headlines, 1.5 for body. Generous. Breathing room is the luxury.

> **Agent Notes:** Match font role to content type, not to size. A 32pt block of body text should still be in [Body Font], not [Display Font]. The font *carries the register*.

---

## SPACING & GRID

| Token | Value | Usage |
|-------|-------|-------|
| `space-0` | 0px | — |
| `space-1` | 4px | Hairline gaps |
| `space-2` | 8px | Tight |
| `space-3` | 12px | — |
| `space-4` | 16px | Default text gap |
| `space-6` | 24px | **Baseline unit** — everything is multiples of this |
| `space-8` | 32px | Section internal |
| `space-12` | 48px | Section gaps |
| `space-18` | 72px | Hero / outer margins |

- Outer margins on hero surfaces: `space-18` (72px) minimum.
- Section gaps: `space-12` to `space-18`.
- Paragraph gaps: `space-6` to `space-8`.
- Grid columns: 12-col on desktop, 4-col on mobile, 1080px max content width on landing surfaces.

> **Agent Notes:** All spacing is multiples of `space-6` (24px). If a value isn't a multiple of 24, you've made it up. Reset.

---

## RADIUS, SHADOWS, BORDERS

| Token | Value |
|-------|-------|
| `radius-sm` | 4px (badges, chips) |
| `radius-md` | 8px (cards, buttons) |
| `radius-lg` | 16px (heroes, panels) |
| `radius-pill` | 9999px (pill buttons, tags) |
| `border-default` | 1px solid `Border subtle` |
| `border-emphasis` | 1px solid `Ink primary` |
| `shadow-soft` | 0 2px 8px rgba(13,13,13,0.04) |
| `shadow-elevated` | 0 8px 24px rgba(13,13,13,0.08) |

Borders are preferred over shadows. The brand reads better flat than lifted.

---

## SIGNATURE MOTIFS

> *The recurring marks that make this brand recognizable at a glance. If you removed all of these from a piece, the brand would evaporate. These are non-negotiable.*

### 1. [Motif Name — e.g., "Editorial Bracket Corners"]

[Description: hand-drawn-feeling black corner brackets that frame key cards or mark the bottom-right of cover surfaces. They signal "this is a considered composition" — like registration marks on a printed page.]

```
Stroke: 2px ink
Length: 24-32px per leg
Placement: top-left and bottom-right of featured cards, OR bottom-right of covers
```

### 2. [Motif Name — e.g., "Grid Paper Texture"]

[Faint 24px grid lines at 4% ink opacity overlaid on every feed-bound surface. Always-on for social posts. The single most distinctive atmospheric element. Without it, the design looks generic.]

### 3. [Motif Name — e.g., "Pixel Cursor Accent"]

[An 8x8 ink-black square with a 2px white outline, placed at the start or end of a key phrase. Signals the computing lineage without leaning retro.]

> **Agent Notes:** At least one signature motif MUST appear on every public-facing artifact. Surface a clear motif on every landing hero, deck cover, and feed-bound social post. No exceptions.

---

## COMPOSITION TEMPLATES

> *Layout templates the brand uses repeatedly. Naming them gives agents a vocabulary.*

### Editorial Cover
```
[Top — 15%]    Series label + counter (e.g., "THE LENS · 03 / 06")
[Middle — 55%] Display headline (40-56pt, ink)
[Bottom — 30%] Subhead in [Editorial Serif] (20-24pt, ink secondary)
               Bracket corner motif (bottom-right)
```
*Used for: First slide of every carousel. Hero pages. The scroll-stopper.*

### Hero Stat
```
[Top — 20%]    Label: what this number is
[Middle — 50%] GIANT STAT (72-120pt Display Extra Bold, ink or accent)
               One-line context beneath in [Body Font]
[Bottom — 30%] Source attribution (ink muted, 11pt)
               Bracket corner motif
```
*Used for: Data reveals, benchmark moments, single-number surfaces.*

### Editorial Card
```
[Header — 15%] Section headline in Display (32pt)
[Card — 65%]   Elevated card (Canvas elevated) with:
               - 1px ink border
               - Bracket corners
               - [Editorial Serif] body inside at 16-19pt
               - Optional accent underline on one key phrase
[Footer — 20%] Source or context in [Body Font]
```
*Used for: Deep dives, pull quotes, long-form cards.*

### Split Comparison
```
[Header — 15%]    Comparison headline
[Left — 42%]      Item A in bordered card, ink-on-canvas
[Gap — 4%]        Ink divider line (1px) or bracket separator
[Right — 42%]     Item B in bordered card
[Footer — 12%]    Source in [Body Font]
```
*Used for: Before/after, claim vs. reality, tool comparisons.*

### CTA Closer
```
[Top — 40%]    CTA headline (28pt Display)
[Middle — 30%] Brand handle in [Body Font] (16pt, ink)
[Bottom — 30%] Series identifier + progress dots + hashtag
```
*Used for: Final slide of every carousel. Simple. No aggressive selling.*

> **Agent Notes:** When a brief asks for a layout, pick the template by intent first. "Show me a stat" → Hero Stat. "Compare two things" → Split Comparison. Don't invent a layout if one of these fits.

---

## VOICE & TONE

### Register

[Plainspoken / formal / playful / urgent / measured]. We talk like [analog — a knowledgeable friend / a confident editor / a senior IC explaining tradeoffs].

### Things we say
- "Made, not generated."
- "Spice, not sauce."
- "[Brand-specific phrases — fill these in.]"

### Things we don't say
- "Game-changer." "Disruptive." "Synergize."
- "We're excited to announce..." (Just announce.)
- "[Anti-vocabulary specific to your brand.]"

### Sentence patterns we love
- Short. Then long with rhythm. Then short.
- Clear claims, then the proof underneath.
- Numbers as headlines when the number is the story.

### Sentence patterns we avoid
- Throat-clearing openers ("In today's fast-paced world...").
- Hedging chains ("might potentially possibly could...").
- Unnecessary adverbs.

> **Agent Notes:** Every piece of copy generated for this brand passes through this section. If a draft contains forbidden vocabulary or a forbidden pattern, it does not ship — rewrite first.

---

## MOTION

### Easing
- `ease-soft`: cubic-bezier(0.4, 0.0, 0.2, 1) — most UI motion
- `ease-snap`: cubic-bezier(0.5, 0.0, 0, 1) — confident transitions
- `ease-in-out`: cubic-bezier(0.4, 0.0, 0.2, 1) — entrance / exit symmetry

### Timing
- Micro: 150ms (hovers, taps)
- Standard: 250-350ms (page transitions, card lifts)
- Heroic: 600-900ms (intro motion, narrative reveal)

### Motion register
The brand moves [calmly / sharply / playfully]. Motion is in service of the content, not decoration. If a motion exists only because someone could add it, remove it.

> **Agent Notes:** When generating motion specs, default to `ease-soft` at 250ms. Escalate to heroic timing only for narrative moments (hero reveals, scene transitions). Never overshoot bounce.

---

## CROSS-MEDIUM CONSTRAINTS

How this brand expresses across surfaces.

### Web (landing, app)
- Light mode default. Canvas (`#F5F0E8`) as primary background.
- Max content width 1080px on landings, 1200px on dashboards.
- Always-on grid texture optional but recommended on hero surfaces.

### Mobile
- Same palette, same fonts. Reduce display sizes to 32-44pt for hero.
- Tap targets minimum 44x44pt.
- Bracket motifs scale to 16-20px legs on mobile.

### Slides / decks
- 1920x1080 default. Same canvas. Same fonts.
- Layout templates above are ALL valid for slides.
- One signature motif per slide minimum.

### Social
- IG carousel: 1080x1350.
- IG square: 1080x1080.
- LinkedIn doc: 1080x1350.
- LinkedIn image: 1200x627.
- X post: 1600x900.
- Grid texture overlay required on all feed-bound surfaces.

### Email
- Max width 600px.
- Inline-styles only (no CSS link). Test in dark mode + light mode.
- Same accent rule — one accent moment per email.

### Print
- CMYK conversion of palette: [add hex → CMYK if needed].
- Bleed: 3mm.
- Bracket motifs scale up — 4mm legs minimum.

---

## ANTI-PATTERNS

> *What this brand does NOT do. The most important section for agent constraint.*

- Pure white backgrounds. Pure black text. Pure black backgrounds.
- More than one accent color per surface.
- Stock-photo people. (We use illustrations, abstract motifs, or our own photography.)
- Decorative gradients on text.
- Drop shadows on text.
- "Game-changer" / "disruptive" / "synergize" / "in today's fast-paced world."
- Centered body copy at long lengths (>3 lines).
- Auto-playing video on landing pages with sound.
- Loading spinners as the only loading state. (Use skeletons that mimic final layout.)
- Emoji in headlines. (Body sparingly. Headline never.)
- Lorem ipsum in shipped artifacts.
- Three or more fonts on a single surface.

> **Agent Notes:** Run anti-pattern check as the LAST step before output. If any anti-pattern is present, REJECT the artifact and regenerate. This is the Critic's job — see `/personas/the-critic.md`.

---

## REFERENCES / SECOND BRAIN

> *The taste antecedents. Where the soul came from. When the brand is unsure what to do, look here first.*

- **[Reference 1]** — e.g., Linear's marketing site (linear.app). Why we love it: typographic restraint, generous spacing, every screen feels considered.
- **[Reference 2]** — e.g., Stripe's documentation. Why: information density without crowding, color used as signal not decoration.
- **[Reference 3]** — e.g., Aperture magazine. Why: editorial weight, the way photographs are framed and paced.
- **[Reference 4]** — e.g., Monocle. Why: the warmth of the cream-paper aesthetic.
- **[Reference 5]** — [your reference]
- **[Reference 6]** — [your reference]

When you (agent or human) face a decision the rest of this file doesn't answer, the question to ask is: *what would [reference] do here?*

---

## CHANGELOG

- **2026-05-07** — v1.0. Initial design.md template based on the designdna schema.

---

> *End of design.md. If you got here without skipping sections, you're ready to make something.*
