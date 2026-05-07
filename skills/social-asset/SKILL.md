---
name: social-asset
description: Use when the user asks for an Instagram post, IG carousel, LinkedIn post, X/Twitter image, social card, feed post, social ad, or any feed-bound static image. Triggers on "social post", "Instagram carousel", "LinkedIn doc", "X graphic", "feed image", "social card", "share image". Produces platform-correct images that strictly inherit from design.md, with always-on signature motifs.
inputs:
  - /design.md (REQUIRED)
  - brief (REQUIRED — platform, content, slide count if carousel)
outputs:
  - /output/social/{platform}-{n}.png (per platform)
connectors_used:
  - mcp__c336040e-...__document_render_layout (Adobe Express, default)
  - mcp__e656f13c-...__generate-design (Canva alternative)
  - mcp__c336040e-...__image_apply_preset (post-process)
personas_invoked:
  - the-painter (cover slide for carousels)
  - the-architect (template assignment per slide)
  - the-voice (every line)
  - the-critic (motif check, anti-pattern check, platform-fit check)
---

# Social Asset

## When to use

User says any of: *"make an IG post", "carousel about [topic]", "LinkedIn doc post", "X post image", "share card", "social asset", "feed graphic"*.

For animated/video social, use `motion-piece`. For email-like sequences in DM form, use `email-campaign`.

## What you'll produce

Platform-correct image files at the dimensions specified in `design.md`'s Cross-Medium Constraints → Social subsection. Default sizes:

| Platform | Dimensions |
|---|---|
| IG Carousel | 1080 x 1350 |
| IG Square | 1080 x 1080 |
| LinkedIn Doc | 1080 x 1350 |
| LinkedIn Image | 1200 x 627 |
| X Post | 1600 x 900 |

## Step 1: Load design.md

Critical sections:

- **SOUL** — feed register: warm? clinical? playful? Set this BEFORE rendering anything.
- **COLOR** — Canvas is the brand. NEVER pure white in feed assets — that's how brands disappear in feeds.
- **TYPOGRAPHY** — feed-appropriate sizes. Display 40-56pt for hero slides.
- **SIGNATURE MOTIFS** — *especially* the always-on grid texture or paper texture. The motif is what makes the brand recognizable in a thumbnail.
- **COMPOSITION TEMPLATES** — Editorial Cover, Hero Stat, Editorial Card, CTA Closer all map directly to slides.
- **CROSS-MEDIUM CONSTRAINTS** → Social — read fully.
- **ANTI-PATTERNS** — feed-specific (no stock-photo overlays, no bland geometric shapes, no "tap arrow" CTAs).

## Step 2: Apply medium-specific constraints

Social has the tightest brand-recognizability bar of any medium. The asset gets ~0.4 seconds in a feed before the user scrolls. The signature motif IS the brand in that window.

- **Always-on signature motif**: Grid texture, paper grain, bracket corners, accent series mark — at least one is non-negotiable on EVERY social asset.
- **Text safe zones**: Avoid bottom 100px on IG (UI overlays). Top 50px is generally safe.
- **Cover slide is its own thing**: For carousels, the cover slide must work as a standalone — even if no one swipes, the cover is the impression.
- **Series identifier**: Every carousel slide carries a small series label so even out-of-context slides identify the brand.
- **One accent moment per slide**: Same as elsewhere. The accent is a spice.
- **CTA closer**: Restrained. Brand handle + one short line. No "TAP TO LEARN MORE 👇".

## Step 3: Persona handoff

```
Brief in
   ↓
the-painter      → sketches the cover slide direction
                   (the cover is the painter's slide — let it breathe)
   ↓
the-architect    → assigns Composition Templates per slide
                   (Editorial Cover for cover, Hero Stat / Editorial Card for body,
                    CTA Closer for last slide)
   ↓
the-voice        → headline + subhead per slide,
                   signature voice phrases preserved
   ↓
[per-slide]:
the-critic       → motif check, anti-pattern check, platform-fit check
   ↓
output (PNG per slide, named platform-N.png)
```

## Step 4: Connector / tool usage

**Adobe Express render (default):**
```
mcp__c336040e-...__document_render_layout
  - layout: maps to design.md Composition Template
  - dimensions: per platform
  - typography: design.md font stack
  - palette: design.md color tables
  - signature_motif: always-on (grid texture, brackets, etc.)
```

**Canva alternative:**
```
mcp__e656f13c-...__generate-design
  - type: "instagram_post" / "linkedin_post" / etc.
  - then: perform-editing-operations to enforce design.md tokens
```

**Post-process:**
```
mcp__c336040e-...__image_apply_preset
  - apply consistent grain / texture overlay across all slides
  - this is what makes the carousel feel like ONE piece, not 8 different posts
```

## Step 5: Quality gates

Per slide:

- [ ] Canvas color present (no pure white)
- [ ] Display + Body fonts only (no font drift)
- [ ] At least one Signature Motif visible
- [ ] Single accent moment
- [ ] Series identifier present (carousel slides only)
- [ ] Text within safe zones for the platform
- [ ] No anti-pattern vocabulary in copy

Per carousel:

- [ ] Cover slide is the strongest design moment
- [ ] Motif placement is consistent across slides
- [ ] Last slide is a CTA Closer template
- [ ] All slides use the same Color tokens (no palette drift mid-carousel)

## Anti-patterns

- Pure white or pure black backgrounds (canvas evaporates the brand)
- Stock-photo overlays with text on top
- "👆 / 👇 TAP" CTAs (visual noise)
- Emoji in headlines
- Two or more accent colors per slide
- Asymmetric typography for "design" reasons (the templates exist for a reason)
- Random gradients
- Black-and-white slides in a brand that lives on cream
- Slides that work as standalones but don't connect (carousel cohesion test)

## Examples

### Example 1: IG carousel — "Why every brand needs a design.md"

6 slides:

1. **Editorial Cover** — Series: "DESIGNDNA · 01 / 06". Display: *"Your AI is inventing your brand from scratch every prompt."* Bracket motif bottom-right.
2. **Hero Stat** — *"63%"* with subhead *"of small teams ship 3+ touchpoints that don't visually match each other."*
3. **Editorial Card** — The fix in narrative form, Editorial Serif body, accent underline on "design.md".
4. **Split Comparison** — "Without design.md" vs. "With design.md" — two cards, two outcomes.
5. **Hero Stat** — *"1 file"* with subhead *"is all it takes to encode the brand soul once."*
6. **CTA Closer** — *"Free, MIT licensed."* + handle + repo link + signature motif.

### Example 2: LinkedIn document post — single share asset

LinkedIn Doc 1080x1350. Editorial Cover template. Series label "FROM THE NOTEBOOK · 04". Display headline carrying the post's whole point in 8 words. Pull-quote in Editorial Serif card. CTA Closer at the bottom with the writer's handle.

---

*Skill version: 1.0. The thumbnail is the impression. Make it count.*
