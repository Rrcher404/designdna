---
name: landing-page
description: Use when the user asks for a landing page, hero section, marketing page, product page, splash page, "page that converts," or any single-page web artifact meant to introduce a product or idea. Triggers on "landing," "hero," "marketing site," "splash," "product page," "single-page site." Produces an HTML/Tailwind file (or Next.js component) that strictly inherits from design.md.
inputs:
  - /design.md (REQUIRED)
  - brief (REQUIRED — what's the page about, who's the audience, what's the conversion goal)
outputs:
  - /output/index.html (single-file HTML+Tailwind by default)
  - or /output/page.tsx (Next.js variant, if requested)
connectors_used:
  - mcp__56697543-c3c7-42e7-8d8c-a1b15c9872bf__deploy_to_vercel (optional, for deploy)
  - local file output (default)
personas_invoked:
  - the-painter (sketch)
  - the-architect (lock structure)
  - the-voice (copy)
  - the-critic (final review)
---

# Landing Page

## When to use

User says any of: *"make a landing page", "build a hero section", "marketing page for X", "splash page", "product page", "single-page site", "I need a page for the launch", "convert this idea into a landing"*.

If the user is asking for a multi-page site or an app, this is the wrong skill — point them to a multi-route setup or the `mobile-app-screen` skill.

## What you'll produce

A **single self-contained HTML file** at `/output/index.html` that:
- Uses Tailwind via CDN (or, if requested, ships as a Next.js component for Vercel deploy)
- Pulls every color from `design.md`'s Color tables — no invented values
- Uses fonts exactly as specified in `design.md`'s Typography section
- Includes at least one Signature Motif from `design.md`
- Passes the Anti-pattern check before output
- Can be deployed by drag-dropping to Vercel, Netlify, or any static host

## Step 1: Load design.md

Open `/design.md` from project root. Parse and internalize, in this order:

1. **SOUL** — set the register before touching any tokens
2. **COLOR** — extract Canvas, Ink Primary, Accent Primary at minimum
3. **TYPOGRAPHY** — Display, Headline, Body, Stat fonts
4. **SPACING & GRID** — baseline unit, max content width
5. **SIGNATURE MOTIFS** — pick at least one to use on this page
6. **COMPOSITION TEMPLATES** — choose templates that match the page's intent
7. **VOICE & TONE** — the copy register
8. **ANTI-PATTERNS** — full list, especially layout-related ones

If `/design.md` doesn't exist or doesn't follow the designdna schema, STOP and ask the user to add one.

## Step 2: Apply medium-specific constraints

Landing pages have rules other mediums don't:

- **Above-the-fold ratio**: Hero zone occupies 70-90vh on desktop, 60-80vh on mobile. The first thing the user sees must be 100% on-brand — no "marketing chrome" creeping in.
- **Max content width**: Use `design.md`'s landing max width (typically 1080-1200px). No edge-to-edge text on desktop.
- **One accent moment per section**: A hero gets one accent-colored word, one accent button, or one accent motif — not all three.
- **The Conversion Path**: Single primary CTA per section. If the user lists multiple CTAs, ask which is primary; demote the rest.
- **No autoplay video with sound**. Anti-pattern by default.
- **Loading states**: If async content exists, use skeletons matching final layout — never spinners as the only state.

## Step 3: Persona handoff

```
Brief in
   ↓
the-painter   → sketches the hero direction (rough HTML, real copy intent)
   ↓
the-architect → locks the grid, Tailwind classes match design.md tokens exactly
   ↓
the-voice     → rewrites every line through Voice & Tone (anti-vocabulary stripped)
   ↓
the-critic    → checks against Anti-patterns + token compliance — REJECTS if violated
   ↓
output
```

If the Critic rejects, the artifact loops back to whichever persona owns the violation. Don't ship through a Critic rejection.

## Step 4: Connector / tool usage

**Default path (no connector):** Write the HTML to `/output/index.html`. Ship.

**Vercel deploy path:** If user wants a live URL, use `mcp__56697543-c3c7-42e7-8d8c-a1b15c9872bf__deploy_to_vercel` after writing the file. Confirm deploy URL with the user before announcing it as the final.

**Asset upload (optional):** If the page references brand images, upload to Adobe asset library or local `/output/assets/`. Don't link to placeholder Unsplash URLs in shipped output — that's an anti-pattern.

## Step 5: Quality gates

Before returning the file, the agent MUST pass these checks:

- [ ] Every color in inline styles or Tailwind config maps to a token in `design.md`'s Color tables
- [ ] Fonts match `design.md`'s Typography table exactly (no "Inter" if `design.md` says "Instrument Sans")
- [ ] At least one Signature Motif is rendered (CSS, SVG, or image)
- [ ] No anti-pattern violations (run the full list from `design.md`)
- [ ] Headline copy passes Voice & Tone (no forbidden vocabulary)
- [ ] Single primary CTA per section
- [ ] Mobile breakpoint (under 768px) renders cleanly — at minimum, hero remains readable

If any check fails, regenerate. Do not ship an artifact that fails token compliance.

## Anti-patterns

This skill **never** produces:

- Pure white backgrounds (`#FFFFFF`) — Canvas color from design.md instead
- Gradient text on headlines
- Drop shadows on text
- Stock-photo-style hero images of generic teams
- "Game-changer" / "revolutionary" / "disruptive" / "in today's fast-paced world"
- Auto-playing carousels in hero
- Sticky headers with more than 6 nav items
- Cookie banners that block the hero
- Three or more fonts on the page
- Lorem ipsum in shipped output

## Examples

### Example 1: SaaS product launch

**Brief:** *"Landing page for a B2B AI tool called Threadline that turns long Slack threads into clean summaries. Audience: ops leads at 50-500 person companies. Goal: book a demo."*

**Output structure:**
```
[Hero — 80vh]
  - Series label: "FOR OPERATIONS LEADS"
  - Display headline: "Slack threads become summaries you actually read."
  - Subhead: "Threadline turns 200-message decisions into a 4-line digest, sourced and signed."
  - Single CTA button: "Book a demo"
  - Bracket-corner motif at bottom-right

[Three-column proof — 40vh]
  - "Used by 200+ ops leads"
  - "Save 4 hours / week per team"
  - "Sources every claim back to the message"

[Single testimonial — 50vh]
  - Editorial card with bracket corners + Editorial Serif quote

[CTA closer — 30vh]
  - One headline, one button, brand handle below.
```

### Example 2: Open-source project

**Brief:** *"Landing for an open-source markdown spec called designdna. Audience: solo builders / small teams. Goal: GitHub stars + repo clones."*

**Output structure:**
```
[Hero]
  - Tagline: "One file. Every medium. Same designer."
  - Subhead: "Encode your brand soul once. Every AI output inherits it."
  - Two CTAs: "Read the spec" (primary) + "Star on GitHub" (secondary, smaller)
  - Pixel-cursor signature motif

[How it works — 3 steps]
  - Diagram: design.md → skills → personas → artifact

[Code preview]
  - Editorial card showing a sample design.md frontmatter + Soul section

[CTA closer]
  - "Fork the repo. Make better things."
```

---

*Skill version: 1.0. Update freely. The medium evolves.*
