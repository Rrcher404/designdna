---
name: email-campaign
description: Use when the user asks for an email, email campaign, newsletter, drip sequence, welcome flow, launch email, or any HTML email artifact. Triggers on "email", "newsletter", "drip", "welcome series", "launch email", "campaign", "subject line". Produces HTML email files (inline-styled) that strictly inherit from design.md while respecting email client constraints.
inputs:
  - /design.md (REQUIRED)
  - brief (REQUIRED — single email or sequence, audience, goal, send context)
outputs:
  - /output/emails/{name}.html (per email)
  - /output/emails/sequence-plan.md (for sequences)
connectors_used:
  - mcp__cff6865d-...__create_draft (Gmail draft, optional)
  - local file output (default)
personas_invoked:
  - the-voice (heavy — email is mostly copy)
  - the-architect (email-safe HTML structure)
  - the-critic (subject line check, anti-pattern check, render-test mindset)
---

# Email Campaign

## When to use

User says any of: *"draft an email", "welcome sequence", "launch email", "newsletter", "drip campaign", "subject line", "post-purchase email"*.

## What you'll produce

Single email: `/output/emails/{name}.html` — inline-styled, max 600px wide, mobile-readable.

Sequence: a `sequence-plan.md` with timing + branching logic + the per-email HTML files.

## Step 1: Load design.md

Special attention:

- **VOICE & TONE** — email is mostly voice. The register has to land in the inbox.
- **TYPOGRAPHY** — email type stack ≠ web type stack. Use system-safe fallbacks (Georgia for serif, Arial for sans, etc.) UNLESS design.md specifies email-safe webfonts.
- **COLOR** — Canvas + Ink + one Accent. Keep the palette tight.
- **CROSS-MEDIUM CONSTRAINTS** → Email — read fully. Inline styles, max 600px, dark-mode test.
- **ANTI-PATTERNS** — especially anti-vocabulary (the inbox is where "we're excited to announce" goes to die).

## Step 2: Apply medium-specific constraints

Email is the most constrained medium. The constraints make better emails:

- **Inline styles only**: No `<style>` blocks (some clients strip them). Every CSS rule lives on the element.
- **Max width 600px**: Rendered in a narrow inbox column. Don't fight it.
- **Tables for layout**: Some major clients still don't support flexbox. Use tables for structural layout. (This isn't 1999 fashion — it's email reality.)
- **Mobile-first sizing**: 14-16pt body minimum. 22-32pt headlines. Tap-friendly buttons (44pt height).
- **Dark mode**: Test how your colors render against dark backgrounds — some clients invert. Use explicit colors on text containers.
- **One CTA per email**: Multiple CTAs split attention. If two CTAs are necessary, demote one to a text link.
- **Subject lines are part of the brand**: Pass through Voice & Tone like any other copy. No clickbait. No emoji unless the brand register calls for it.
- **Preview text matters**: The first ~90 chars after the subject. Treat it as a second subject line.

## Step 3: Persona handoff

```
Brief in
   ↓
the-voice        → drafts subject + preview + body voice-first
                   (email is voice-led, not visual-led)
   ↓
the-architect    → wraps voice in email-safe HTML structure
                   (tables, inline styles, 600px frame)
   ↓
the-critic       → subject line check, vocabulary check, single-CTA check,
                   render-test mindset (this email looks right in Gmail dark mode?)
   ↓
output
```

For sequences: the Conductor designs the timing + branching plan first, then per-email handoff runs as above.

## Step 4: Connector / tool usage

**Default:** Write `/output/emails/{name}.html`. Inline-styled.

**Gmail draft (optional):**
```
mcp__cff6865d-...__create_draft
  - to: optional
  - subject: from voice pass
  - body: HTML output
```

User reviews draft in Gmail before sending. Never send directly — drafts only.

**Sequence plan format:**

```markdown
# Sequence: [name]

## Trigger
[What kicks this off — signup, purchase, etc.]

## Emails
1. **email-01-welcome.html** — sent T+0
2. **email-02-context.html** — sent T+2 days
3. **email-03-cta.html** — sent T+5 days IF no conversion
4. **email-04-final.html** — sent T+10 days IF still no conversion

## Exit conditions
- User converts → exit sequence
- User unsubscribes → exit
- 30 days elapsed → exit
```

## Step 5: Quality gates

- [ ] Subject line passes Voice & Tone (no anti-vocabulary)
- [ ] Preview text is intentional, not auto-generated from body
- [ ] Inline styles only (no `<style>` block)
- [ ] Max 600px width
- [ ] Single primary CTA
- [ ] Mobile sizes (body 14-16pt, headlines 22-32pt, button 44pt height)
- [ ] Dark mode compatible (explicit text colors on containers)
- [ ] Plaintext fallback drafted (in `<plaintext>` doc or as a separate file)
- [ ] Unsubscribe link present (legal)
- [ ] No anti-pattern phrases in body

## Anti-patterns

- "We're excited to announce..." (just announce)
- "Hi {first_name}!" without sounding human (use first names sparingly, like a real person would)
- More than one primary CTA
- All-image emails (image-only blocks render badly when images are blocked)
- Subject lines >50 chars (truncated in most clients)
- Subject lines that lead with [BRANDED]: prefixes
- Emoji in subject if the brand register doesn't use emoji
- Unsubscribe link buried in 8pt gray text — the brand should be confident about its unsubscribe footer
- Auto-renewal walls of fine print (hide nothing)

## Examples

### Example 1: Launch email for a new product

**Subject:** *"The file every serious builder should have."*
**Preview:** *"One markdown file. Every medium. Same designer. designdna v1 is live."*

**Body structure:**
- Display headline (28pt): *"Your AI agent is inventing your brand every prompt."*
- 3 short paragraphs in Body font (15pt) — the problem, the file, the link
- Single CTA button: *"Read the spec"* (44pt height, accent color, ink text)
- Editorial card with bracket corners around a 2-line summary
- Sign-off in Voice (writer's name, no boilerplate)
- Footer: tiny mark + unsubscribe + brand handle

### Example 2: 4-email welcome sequence

```
T+0:  email-01-welcome.html
        Subject: "What you signed up for."
        Body: confirms signup, sets expectation, one tiny ask.

T+2:   email-02-context.html
        Subject: "Why we built this."
        Body: the soul behind the product, voice-led, no CTA.

T+5:   email-03-the-ask.html  (only if no convert)
        Subject: "[First name], one thing."
        Body: the single question that should drive action.
        Single CTA.

T+10:  email-04-graceful-exit.html  (only if still no convert)
        Subject: "Last note from us."
        Body: short, warm, no pressure. Door stays open.
```

---

*Skill version: 1.0. Email is voice in a tight room. Speak well.*
