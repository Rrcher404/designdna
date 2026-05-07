# Launch Post + Reply Thread

The X launch post for designdna v1, plus the reply chain that gives readers more depth.

---

## Main post (the hook)

> Your AI agent is inventing your brand from scratch every prompt.
>
> Landing page looks great. Deck looks like a different company. Launch video is a third company. Three touchpoints, three brands.
>
> I built **designdna** to fix that. One file. Every medium. Same designer.
>
> [link to repo]

**Image:** Editorial Cover style — cream canvas, bracket corners, the file name `design.md` rendered as the hero. Headline: *"One file. Every medium. Same designer."* Subhead: *"Open-source. MIT. Take it."*

---

## Reply thread (each is a reply to the post above)

### Reply 1 — what it actually is

Here's the idea:

`design.md` is an open-source convention from Google. A markdown file that captures the soul of your brand — colors, type, spacing, voice — that you attach to your AI prompt.

designdna takes it further. It encodes the *soul*, not just the tokens.

### Reply 2 — what's in the schema

A designdna-compliant `design.md` has:

• Soul section (prose — the felt experience)
• Color tokens (with rules, not just values)
• Typography (roles, not just fonts)
• Spacing & grid (with a baseline unit)
• Signature motifs (the recurring marks that make you recognizable)
• Composition templates (named layouts you reuse)
• Voice & tone (vocabulary + cadence + anti-vocabulary)
• Motion language (easing, timing, register)
• Cross-medium constraints
• Anti-patterns (critical for agent constraint)

### Reply 3 — the skill constellation

design.md alone isn't enough. You need skills that consume it.

The repo ships with 6:
• `landing-page`
• `slide-deck`
• `mobile-app-screen`
• `motion-piece`
• `social-asset`
• `email-campaign`

Each one loads design.md first, then layers medium-specific constraints. Same DNA in every output.

### Reply 4 — the persona cast

This is where it gets weird (in a good way).

5 personas drive the work:

• **The Painter** — first sketch, messy, alive
• **The Architect** — locks the grid, tokens, templates
• **The Voice** — owns the brand's words
• **The Critic** — final gate, cites every break by section
• **The Conductor** — pacing, loops, ship calls

Five judgment patterns instead of one undifferentiated "make it good" prompt. They argue. The work comes out better.

### Reply 5 — the bet

Most small teams don't have brand debt from too much design. They have brand debt from too little.

You ship 4 touchpoints, the customer sees 4 different brands, the trust evaporates.

The fix isn't more design. The fix is encoding the design soul once, then making every AI output inherit from it.

That's the bet.

### Reply 6 — how to use it

3 minutes to start:

1. Copy `design.md` to your project root
2. Fill in the Soul section (prose, evocative, specific to YOU)
3. Fill in the tokens
4. Drop `/skills/` into your repo
5. Tell your agent: "Read design.md, then load /skills/landing-page/SKILL.md, then build me [thing]"

The agent now has the soul, the structure, and the constraints. Every output inherits.

### Reply 7 — what's next

v1 is opinionated but humble. Next:

• Community-contributed example design.md files for different aesthetic registers
• `designdna validate` CLI for schema checks
• More skills (long-form blog post, podcast cover art, app store listing)
• Maybe a Cowork plugin so the personas auto-load

If you fork it, ship something with it, or write your own design.md — tag me. I want to see how it lives in the wild.

### Reply 8 — closer

MIT licensed. Free. Take it. Ship better things with it.

Repo: [link]
Spec: [link to /spec/SPEC.md]

— [Jene]

---

## Optional: alternative hook variations

If the main hook doesn't land, try:

**Variant A (problem-led):**
> 4 touchpoints. 4 different brands. The customer sees the inconsistency before you do.
>
> One markdown file fixes it. Open-source. Take it.
>
> [link]

**Variant B (claim-led):**
> The HTML is the dish. The design.md is the recipe. The skills are the ingredients.
>
> One file. Every medium. Same designer.
>
> Just shipped designdna v1 — open-source, MIT, free.
>
> [link]

**Variant C (story-led):**
> I kept shipping work that looked like 4 different companies. Landing → deck → carousel → email. Every time I started a new generation session, my AI invented the brand from scratch.
>
> So I built designdna. The file your AI reads first.
>
> [link]

---

## Posting strategy notes

- Post Tuesday or Wednesday morning (US) for max builder eyeballs.
- Image on the main post is non-negotiable. Without an image, the link gets buried.
- Reply 1 should land within 60 seconds of the main post (use the schedule feature) so the thread is visible immediately.
- Engage with replies for the first 90 minutes. The algorithm rewards conversation.
- Cross-post to LinkedIn 4-6 hours later (different audience, different pacing).

---

*Ship it.*
