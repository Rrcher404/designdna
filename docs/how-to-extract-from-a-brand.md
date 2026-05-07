# How to extract a design.md from a brand

The fastest way to write a great design.md is *not* to write one from scratch. It's to study a brand whose taste you trust and extract its DNA into your own file.

This is the workflow.

---

## Step 1: Pick a brand whose taste you trust

Don't pick the biggest brand. Pick the brand whose work makes you go "*how did they do that?*"

Solid candidates:
- **Linear** — typographic restraint, generous spacing, every screen feels considered
- **Stripe** — color-as-signal, information density without crowding
- **Vercel** — confident black, minimal accent, motion in service of content
- **Notion** — calm, illustrative, warm
- **Apple's marketing pages** — for hero scale and motion
- **Aperture / Monocle / The New Yorker** — for editorial register
- **Figma** — for color and playfulness
- A brand from outside tech that your audience admires (Aesop, Le Labo, Muji, Patagonia)

Pick **one**. Multiple references at once produce mush.

---

## Step 2: Capture surfaces

Open ~10 surfaces from the brand and screenshot them:
- Homepage hero
- Two interior pages (deeper navigation)
- Their docs or blog
- Their pricing page
- A recent social post (IG, X, or LinkedIn)
- Their changelog or news section
- Their footer
- A landing page for a specific product

Save these into a folder. This is your reference set.

---

## Step 3: Run an extraction prompt

Feed the screenshots and this prompt to your AI agent:

```
Study these screenshots from [brand]. Extract their design system into a 
designdna v1 design.md file. Specifically:

1. SOUL — write a 100-200 word prose description of the brand's felt 
   experience. What traditions does it pull from? What's the mood? 
   What's the register? What does the work feel like?

2. COLOR — extract the palette. Identify: canvas (background), 
   ink primary, ink secondary, ink muted, accent primary, accent glow, 
   border tokens. Approximate hex if needed.

3. TYPOGRAPHY — identify display font, body font, and any editorial 
   serif. Note the weight ranges and sizes used.

4. SPACING — observe the baseline unit. What's the rhythm of vertical 
   space? How generous are the margins?

5. SIGNATURE MOTIFS — what recurring visual element makes this brand 
   recognizable at a glance? (A specific border treatment? A specific 
   illustration style? A specific shadow? A texture? A logo placement 
   pattern?)

6. COMPOSITION TEMPLATES — name 3-5 layouts the brand uses repeatedly.

7. VOICE & TONE — read their copy. What's the register? What words do 
   they use? What words do they avoid? What sentence patterns recur?

8. ANTI-PATTERNS — what does this brand visibly NOT do? (No stock photos? 
   No gradients? No bold animations? No emoji?)

Output as a complete design.md following the designdna v1 spec.
```

The agent will produce a draft. Review every section. The Soul section in particular — the agent's first pass will be generic ("modern, clean, professional"). Push back: "be more specific. What does it actually feel like to use this brand?"

---

## Step 4: Strip the brand-specific bits

This is the important step.

The draft is now an extraction of [brand]'s DNA. It is **not yet your design.md**. To make it yours:

- Replace [brand]'s exact colors with colors that match your product's mood (you can keep the *role structure* and the *relationships* between colors — just shift hue/saturation)
- Replace [brand]'s fonts with fonts that match your audience (keep the role structure: Display, Body, Editorial Serif, Stat)
- Replace [brand]'s signature motifs with your own — *but use the same logic*. If the reference brand has a specific corner mark, your brand can have a different specific corner mark. The pattern carries; the specifics change.
- Rewrite the Soul section in your voice. The reference's Soul described *their* register. Yours describes *yours*.

What you keep from the extraction:
- The structure of sections
- The level of specificity (not "warm cream" — `#F5F0E8` warm cream)
- The opinion (anti-patterns, things-we-don't-say)
- The Agent Notes pattern

What you replace:
- The actual values
- The actual references
- The actual register

The result is a design.md that has the *backbone* of a great brand's system but the *soul* of yours.

---

## Step 5: Iterate against output

The first version of your design.md is wrong. That's fine. Use it.

- Generate a landing page using it.
- Generate a deck using it.
- Generate a social asset.

Now look at the outputs. Where do they feel off? That's where design.md is wrong. Update it.

- "The accent color feels too aggressive in social posts" → adjust the accent or add a rule about social-specific muting.
- "The headlines never sound like us" → strengthen Voice & Tone, add more banned phrases, add more loved phrases.
- "The deck cover doesn't have enough soul" → add a new Composition Template called "Editorial Cover" with explicit soul-bearing requirements.

design.md is not a write-once file. It's a living source of truth that gets sharper every time you ship.

---

## Step 6: Bump the version when the soul shifts

The Changelog at the bottom of design.md is real. Use semver:

- **PATCH** for token tweaks (new color added, font weight changed)
- **MINOR** for soul-level updates (new typeface, new register, restructured palette)
- **MAJOR** for schema breaks (you've moved to designdna v2 spec)

Date every change. One-line rationale. Future you (and any human or agent who consumes this file) will thank you.

---

## Watch out for

- **Generic extractions.** If your draft Soul section says "modern, clean, professional," it's not done. Push for specificity.
- **Mood-board incoherence.** Don't extract from 5 brands at once. The result is a Frankenstein. One brand at a time.
- **Anti-pattern under-fill.** Most first drafts have 3 anti-patterns. Real brands have 12+. Add more as you ship.
- **Missing Agent Notes.** Every section needs the blockquote at the bottom. Without it, agents read the section as decoration, not direction.

---

## The shortcut: fork an existing example

In `/examples/` you'll find pre-written design.md files for different aesthetic registers. Copy the one closest to your brand's vibe. Edit instead of starting from blank.

This is faster than extracting from scratch and gives you a fully-formed Soul section to *react to* instead of *invent from*.

---

*Taste is developed, not downloaded. But the file that holds the taste — that you can write down, version, and iterate on. That's the trick.*
