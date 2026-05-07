---
name: design.md
version: 1.0
brand: "Editorial Light (Example)"
last_updated: 2026-05-07
license: MIT
schema: designdna/v1
---

# Editorial Light — Design.md (Example)

> *A worked example of a designdna-compliant design.md for a brand whose register is "editorial magazine you keep on your desk." Use as a template — fork, replace tokens, rewrite the Soul section, ship.*

---

## SOUL

Editorial Light is a light-first system. The brand sits at the intersection of three traditions: printed editorial design (The New Yorker, Aperture, Monocle), annotated notebooks (grid paper, hand-drawn brackets, marginalia), and pixel-era nostalgia (the cursor, the bracket, the square dot — quiet nods to the computing lineage without leaning retro).

The result is content that feels **made** — not generated, not templated, not scraped from a feed.

The mood is calm. The pace is measured. The trust comes from restraint — knowing when to stop adding things. When in doubt, the brand looks like an editorial magazine you keep on your desk because every page has been considered. If something we ship doesn't pass that vibe-test, it doesn't ship.

> **Agent Notes:** Use the Soul section to set the *register* of generation before you touch tokens. This brand is calm, considered, restrained. Do not produce loud, animated, or busy outputs even if the request is ambiguous about energy.

---

## COLOR

### Primary palette

| Role | Color name | Hex | Usage |
|------|-----------|-----|-------|
| **Canvas** | Warm cream | `#F5F0E8` | Primary background |
| **Canvas grid** | Cream + 4% ink | `rgba(13,13,13,0.04)` | Subtle grid paper texture overlay |
| **Canvas elevated** | Off-white | `#FAF7F1` | Cards, containers, highlighted zones |
| **Canvas subtle** | Warm beige | `#EDE6D9` | Hover states, secondary surfaces |
| **Ink primary** | Near-black | `#0D0D0D` | Headlines, body, accent shapes |
| **Ink secondary** | Warm gray | `#555047` | Supporting text, captions, callouts |
| **Ink muted** | Dim gray | `#8C877E` | Sources, metadata, footnotes |
| **Border subtle** | Warm gray | `#D6CFC2` | Container borders, dividers |
| **Border emphasis** | Ink | `#0D0D0D` | Active dividers, motif lines |
| **Accent primary** | Burnt orange | `#C75B12` | Key emphasis, highlights, series marks |
| **Accent glow** | Warm orange | `#E8731A` | Hover states, active emphasis |
| **Accent subtle** | Orange at 10% | `rgba(199,91,18,0.10)` | Highlighted blocks, quiet fills |

### Functional colors (used sparingly)

| Role | Color | Hex | Usage |
|------|-------|-----|-------|
| **Data positive** | Forest | `#2F6B5C` | Positive trends, growth |
| **Data negative** | Brick | `#A8453C` | Warnings, concerns, declines |
| **Data neutral** | Slate | `#4A5F75` | Neutral data, comparisons |

### Color rules

- Cream is the canvas, always. Pure white (`#FFFFFF`) is forbidden — it strips the warmth.
- Ink is `#0D0D0D`, never `#000000`. Pure black reads as too sharp against cream.
- Burnt orange is a spice, not a sauce. One accent per surface — a highlighted word, a single bracket, a series mark. If the whole surface is orange, the orange has stopped working.
- Grid texture is always-on for feed-bound assets. The faint grid paper overlay is non-negotiable for social posts — it's the single most distinctive atmospheric element. Without it, the design looks generic.

> **Agent Notes:** Every color used in any output MUST appear in the tables above. If you reach for a color that isn't there, STOP and either choose from the list or escalate. No invented colors. Ever.

---

## TYPOGRAPHY

### Font stack

| Role | Font | Weight | Size range |
|------|------|--------|-----------|
| **Display / Hero** | Jayagiri Sans | Bold / Extra Bold | 48-72pt |
| **Headline** | Jayagiri Sans | Bold | 32-44pt |
| **Subhead** | Instrument Sans | SemiBold | 20-26pt |
| **Body** | Instrument Sans | Regular | 15-18pt |
| **Body editorial** | Young Serif | Regular | 16-19pt (quotes, long-form cards) |
| **Label** | Instrument Sans | Medium | 11-13pt, ALL CAPS, +2pt letter-spacing |
| **Source / meta** | Instrument Sans | Regular | 10-12pt |
| **Stat display** | Jayagiri Sans | Extra Bold | 72-120pt |

### Font notes

- Jayagiri Sans is the headline voice — rounded, confident, slightly quirky without being informal. It reads as *made* rather than *designed*. (Canva-exclusive; for web, use as webfont or fall back to a similar rounded sans.)
- Instrument Sans carries the body. Open, modern, readable at any size. Pairs cleanly with Jayagiri without competing.
- Young Serif is reserved for editorial cards: pull quotes, long-form blocks, deep dives. It signals "this is written, not captioned."
- Georgia stays available as a fallback for Young Serif when web fonts aren't accessible.

### Typography rules

- Headlines are Jayagiri Sans Bold in ink. Almost never accent-colored. The weight does the work.
- Stats are Jayagiri Sans Extra Bold at 72-120pt. When a number is the hero, it dominates the surface. One per surface, no exceptions.
- Body in Instrument Sans for operational content. Body in Young Serif for reflective content. The font switch signals tone without a caption.
- Labels are ALL CAPS with letter-spacing. Signposts, never headlines.
- Line height: 1.1 for display, 1.3 for headlines, 1.5 for body. Generous. Breathing room is the luxury.

> **Agent Notes:** Match font role to content type, not to size. A 32pt block of body text should still be in Instrument Sans, not Jayagiri. The font carries the register.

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
- Grid columns: 12-col on desktop, 4-col on mobile, 1080px max content width on landings.

> **Agent Notes:** All spacing is multiples of `space-6` (24px). If a value isn't a multiple of 24, you've made it up. Reset.

---

## RADIUS, SHADOWS, BORDERS

| Token | Value |
|-------|-------|
| `radius-sm` | 4px |
| `radius-md` | 8px |
| `radius-lg` | 16px |
| `radius-pill` | 9999px |
| `border-default` | 1px solid `#D6CFC2` |
| `border-emphasis` | 1px solid `#0D0D0D` |
| `shadow-soft` | 0 2px 8px rgba(13,13,13,0.04) |
| `shadow-elevated` | 0 8px 24px rgba(13,13,13,0.08) |

Borders are preferred over shadows. The brand reads better flat than lifted.

---

## SIGNATURE MOTIFS

### 1. Editorial Bracket Corners

Hand-drawn-feeling black corner brackets that frame key cards or mark the bottom-right of cover surfaces. They signal "this is a considered composition" — like registration marks on a printed page.

```
Stroke: 2px ink (#0D0D0D)
Length: 24-32px per leg
Placement: top-left and bottom-right of featured cards,
           OR bottom-right of covers
```

### 2. Grid Paper Texture

Faint 24px grid lines at 4% ink opacity overlaid on every feed-bound surface. Always-on for social posts. The single most distinctive atmospheric element.

### 3. Pixel Cursor Accent

An 8x8 ink-black square with a 2px white outline, placed at the start or end of a key phrase. Signals the computing lineage without leaning retro.

> **Agent Notes:** At least one signature motif MUST appear on every public-facing artifact. Bracket corners on every Editorial Cover and Editorial Card. Grid texture on every social post. Pixel cursor optional but encouraged.

---

## COMPOSITION TEMPLATES

### Editorial Cover
```
[Top — 15%]    Series label + post counter ("THE LENS · 03 / 06")
[Middle — 55%] Jayagiri headline (40-56pt, ink)
               Optional: pixel cursor accent top-left
[Bottom — 30%] Subhead in Young Serif (20-24pt, ink secondary)
               Editorial bracket corners (bottom-right)
```

### Hero Stat
```
[Top — 20%]    Label: what this number is
[Middle — 50%] GIANT STAT (72-120pt Jayagiri Extra Bold, ink or orange)
               One-line context beneath in Instrument Sans
[Bottom — 30%] Source attribution (ink muted, 11pt)
               Bracket corner motif
```

### Editorial Card
```
[Header — 15%] Section headline in Jayagiri (32pt)
[Card — 65%]   Elevated card (#FAF7F1) with:
               - 1px ink border
               - Bracket corners
               - Young Serif body inside at 16-19pt
               - Optional orange underline on one key phrase
[Footer — 20%] Source or context in Instrument Sans
```

### Split Comparison
```
[Header — 15%]    Comparison headline
[Left — 42%]      Item A in bordered card, ink-on-cream
[Gap — 4%]        Ink divider line (1px) or bracket separator
[Right — 42%]     Item B in bordered card
[Footer — 12%]    Source in Instrument Sans
```

### CTA Closer
```
[Top — 40%]    Jayagiri CTA headline (28pt)
[Middle — 30%] Brand handle in Instrument Sans (16pt, ink)
[Bottom — 30%] Series identifier + progress dots + hashtag
```

> **Agent Notes:** When a brief asks for a layout, pick the template by intent first. Don't invent a layout if one of these fits.

---

## VOICE & TONE

### Register

Plainspoken, considered, restrained. We talk like an editor explaining tradeoffs to a colleague. Confident without selling. Direct without being curt.

### Things we say
- "Made, not generated."
- "Spice, not sauce."
- "Considered, not crowded."
- "The constraint is the shortcut."
- "Restraint is a feature."

### Things we don't say
- "Game-changer." "Disruptive." "Synergize." "Revolutionary."
- "We're excited to announce..." (Just announce.)
- "In today's fast-paced world..."
- "Discover the future of..."
- "Tap to learn more 👆"

### Sentence patterns we love
- Short. Then long with rhythm. Then short.
- Clear claims, then the proof underneath.
- Numbers as headlines when the number is the story.

### Sentence patterns we avoid
- Throat-clearing openers ("In today's fast-paced world...")
- Hedging chains ("might potentially possibly could...")
- Unnecessary adverbs

> **Agent Notes:** Every piece of copy generated for this brand passes through this section. If a draft contains forbidden vocabulary, it does not ship — rewrite first.

---

## MOTION

### Easing
- `ease-soft`: cubic-bezier(0.4, 0.0, 0.2, 1) — most UI motion
- `ease-snap`: cubic-bezier(0.5, 0.0, 0, 1) — confident transitions
- `ease-in-out`: cubic-bezier(0.4, 0.0, 0.2, 1)

### Timing
- Micro: 150ms
- Standard: 250-350ms
- Heroic: 600-900ms

### Motion register

The brand moves calmly. Motion is in service of the content, not decoration. If a motion exists only because someone could add it, remove it.

> **Agent Notes:** Default to `ease-soft` at 250ms. Escalate to heroic timing only for narrative moments. Never overshoot bounce.

---

## CROSS-MEDIUM CONSTRAINTS

### Web (landing, app)
- Light mode default. Canvas (#F5F0E8) as primary background.
- Max content width 1080px on landings, 1200px on dashboards.

### Mobile
- Same palette, same fonts. Display sizes drop to 32-44pt for hero.
- Tap targets minimum 44x44pt.

### Slides / decks
- 1920x1080 default. 1080x1080 if shareable on social.
- All Composition Templates above are valid for slides.
- One signature motif per slide minimum.

### Social
- IG carousel: 1080x1350. IG square: 1080x1080.
- LinkedIn doc: 1080x1350. LinkedIn image: 1200x627.
- X post: 1600x900.
- Grid texture overlay required on all feed-bound surfaces.

### Email
- Max width 600px. Inline-styles only.
- Same accent rule — one accent per email.

### Print
- CMYK conversion of palette.
- Bleed: 3mm.

---

## ANTI-PATTERNS

- Pure white backgrounds. Pure black text. Pure black backgrounds.
- More than one accent color per surface.
- Stock-photo people.
- Decorative gradients on text.
- Drop shadows on text.
- "Game-changer" / "disruptive" / "synergize" / "in today's fast-paced world."
- Centered body copy at long lengths (>3 lines).
- Auto-playing video on landing pages with sound.
- Loading spinners as the only loading state.
- Emoji in headlines.
- Lorem ipsum in shipped artifacts.
- Three or more fonts on a single surface.

> **Agent Notes:** Run anti-pattern check as the LAST step before output. If any anti-pattern is present, REJECT the artifact and regenerate.

---

## REFERENCES / SECOND BRAIN

- **The New Yorker** — typographic restraint, editorial weight, the way photographs are framed
- **Aperture magazine** — pacing of imagery, paper-toned warmth
- **Monocle** — cream-paper aesthetic, bracketed photography, cosmopolitan calm
- **Linear's marketing site** (linear.app) — typographic restraint on web, generous spacing
- **Stripe's documentation** — information density without crowding
- **Nicely Built (newsletter)** — editorial-card layouts in product newsletters
- **The Browser Company's Arc browser site** — playful editorial tone in software marketing

When you face a decision the rest of this file doesn't answer: *what would these references do here?*

---

## CHANGELOG

- **2026-05-07** — v1.0. Initial Editorial Light example for the designdna repo.

---

*Editorial Light is a worked example. Fork it. Replace the tokens. Keep the bones. Ship.*
