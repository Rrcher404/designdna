---
name: slide-deck
description: Use when the user asks for a slide deck, presentation, pitch deck, talk slides, keynote, demo deck, board deck, fundraising deck, or any sequence of slides meant to be presented or shared. Triggers on "deck", "slides", "presentation", "pitch", "keynote", "talk slides". Produces a .pptx file (or HTML deck) that strictly inherits from design.md's Composition Templates.
inputs:
  - /design.md (REQUIRED)
  - brief (REQUIRED — what's the deck about, who's the audience, slide count target)
outputs:
  - /output/{name}.pptx (default)
  - /output/deck.html (HTML deck variant)
connectors_used:
  - mcp__PowerPoint__By_Anthropic___create_presentation (default)
  - mcp__PowerPoint__By_Anthropic___add_slide
  - mcp__PowerPoint__By_Anthropic___add_text_to_slide
  - mcp__PowerPoint__By_Anthropic___export_pdf (for PDF export)
  - mcp__e656f13c-...__generate-design (Canva alternative)
personas_invoked:
  - the-painter (initial sketch + opening sequence)
  - the-architect (heavy — slide-by-slide template assignment)
  - the-voice (every line of copy)
  - the-critic (per-slide check before next-slide generation)
---

# Slide Deck

## When to use

User says any of: *"make a deck", "build a pitch", "slides for [topic]", "keynote slides", "10-slide deck about X", "fundraising deck", "demo presentation"*.

Pair with `motion-piece` if the deck needs animated transitions or video segments.

## What you'll produce

A `.pptx` file (or HTML deck) where:
- Every slide uses one of `design.md`'s Composition Templates (Editorial Cover, Hero Stat, Editorial Card, Split Comparison, CTA Closer, etc.)
- Every slide has at least one Signature Motif present
- Typography is strictly the Display + Body fonts from `design.md`
- One accent moment per slide max
- Cover slide is the strongest design moment
- CTA closer follows the design.md pattern (no aggressive selling)

## Step 1: Load design.md

Read `/design.md`. Pay particular attention to:

1. **COMPOSITION TEMPLATES** — these ARE your slide layouts. Don't invent new ones.
2. **TYPOGRAPHY** — especially the Stat Display size range (72-120pt). Decks live and die on hero stats.
3. **SIGNATURE MOTIFS** — at least one per slide. Cover slide gets the motif most clearly placed.
4. **VOICE & TONE** — deck copy is dense and quoted often. The voice has to hold under scrutiny.
5. **ANTI-PATTERNS** — especially "no centered body copy at long lengths" and "one accent per surface."

## Step 2: Apply medium-specific constraints

Decks have specific demands:

- **Slide ratio**: 1920x1080 (16:9) by default. 1080x1080 if user wants social-shareable.
- **Cover slide is non-negotiable**: Editorial Cover template, full strength. The series label, the display headline, the bracket motif. This is the scroll-stopper of the deck.
- **One idea per slide**: If a slide has two main ideas, it becomes two slides. The Architect enforces this.
- **Stats get their own slide**: Hero Stat template. 72-120pt number. One number per slide.
- **Body copy is short**: Slides aren't documents. If a slide needs more than ~40 words of body, it's two slides or it's a speaker note.
- **Speaker notes carry weight**: Don't cram exposition onto the slide. Use the speaker notes field for the actual narrative.
- **CTA closer is restrained**: Brand handle + series identifier + one short line. No aggressive selling, no five-button CTA stack.

## Step 3: Persona handoff

```
Brief in
   ↓
the-painter      → opens with a 3-bullet narrative arc (cover, middle, closer)
                   AND sketches the cover slide visual
   ↓
the-architect    → assigns each slide to a Composition Template from design.md
                   AND maps content to the zones in each template
   ↓
the-voice        → rewrites every headline + subhead through Voice & Tone
                   AND drafts speaker notes
   ↓
[per-slide loop]:
the-architect    → renders slide N
the-critic       → reviews slide N against Anti-patterns + design.md compliance
                   if rejected: bounce back to architect or voice as appropriate
   ↓
the-conductor    → final cross-slide consistency check (motif placement,
                   accent rotation, narrative pacing)
   ↓
output
```

The per-slide critic loop is the difference-maker. Don't generate all 10 slides then check — check after each one. Rejections at slide 3 prevent slide 4-10 from inheriting the same mistake.

## Step 4: Connector / tool usage

**Default (.pptx via PowerPoint MCP):**

```
1. mcp__PowerPoint__By_Anthropic___create_presentation
   → creates new .pptx
2. For each slide:
   mcp__PowerPoint__By_Anthropic___add_slide
   mcp__PowerPoint__By_Anthropic___set_slide_title
   mcp__PowerPoint__By_Anthropic___add_text_to_slide  (one call per text zone)
   mcp__PowerPoint__By_Anthropic___insert_image  (for motifs, hero images)
3. mcp__PowerPoint__By_Anthropic___save_presentation
4. (optional) mcp__PowerPoint__By_Anthropic___export_pdf
```

**Canva alternative:** If user prefers Canva or wants ongoing editability in Canva, use `mcp__e656f13c-...__generate-design` with type "presentation". Pass design.md token values as Canva style overrides.

**HTML deck variant:** For decks meant to ship as a single URL (rev-share decks, web-shareable pitches), generate an HTML file with one slide per `<section>`, CSS scroll-snap, fullscreen-capable. Same templates, just rendered to HTML.

## Step 5: Quality gates

Per-slide checks (must pass before moving to next slide):

- [ ] Slide assigned to a named Composition Template from design.md
- [ ] At least one Signature Motif visible
- [ ] Headline in Display font, body in Body font (no font drift)
- [ ] Single accent moment (not 2+)
- [ ] Body copy under 40 words OR designated as Editorial Card slide
- [ ] No centered long-form body copy
- [ ] No anti-pattern vocabulary in headline or subhead

Whole-deck checks (final pass):

- [ ] Cover slide is the strongest design moment
- [ ] Motifs rotate or stay consistent intentionally — not random
- [ ] Stat slides each carry one number, not a stat-cluster
- [ ] Closer is restrained (no aggressive CTA stack)
- [ ] Speaker notes exist for every content slide

## Anti-patterns

This skill **never** produces:

- Title slides with bullet lists below the title
- "Thank you" closer slides — use the CTA Closer template instead
- Stock-photo people on cover slides
- Centered body copy at >3 lines
- Slide numbers in the corners as ugly default text — design them in or omit
- Identical slides where only the headline changes (variation belongs in templates)
- More than 12 words in a headline
- Animations/transitions for decoration (if motion is in the brief, use motion-piece skill)

## Examples

### Example 1: Fundraising deck

**Brief:** *"Seed pitch deck for an AI-native legal tech startup, 12 slides, audience is early-stage VC."*

**Slide map:**
1. Editorial Cover — *"The next $40B legal market won't be served by lawyers."*
2. Hero Stat — *"$96B in legal work goes undone every year because hiring a lawyer is too expensive."*
3. Editorial Card — the problem in narrative form
4. Split Comparison — Old way vs. New way
5. Hero Stat — Market size
6. Editorial Card — Product overview
7. Split Comparison — Traditional firm vs. our product
8. Hero Stat — Traction (users / revenue)
9. Editorial Card — Team
10. Editorial Card — How we win
11. Hero Stat — The ask
12. CTA Closer — Contact + brand mark

### Example 2: Conference talk deck

**Brief:** *"30-slide deck for a 25-minute conference talk on AI-native creative workflows. Audience: design + engineering leads."*

The Painter opens with a 3-act arc: Setup (the problem), Confrontation (the change), Resolution (the new model). Each act is a Hero Stat or Editorial Cover, framing 8-10 supporting Editorial Cards or Split Comparisons. Closer is a CTA Closer with the speaker's handle and a single takeaway line.

---

*Skill version: 1.0. Decks are a craft. Make them feel made.*
