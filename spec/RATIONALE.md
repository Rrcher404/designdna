# Why designdna

> *Why this exists, why now, why this shape.*

---

## The problem

Most small teams don't have brand debt from too much design. They have brand debt from too little.

You ship a landing page that looks great. You make a deck and it looks like a different company. You launch a video that's a third company. By the time a customer has seen three of your touchpoints, they're not sure what you're actually selling.

This isn't a designer-availability problem. It's a *consistency problem*. And in 2026, with AI agents producing the bulk of small-team creative output, it's a problem with a specific shape: every time you start a new generation session, the agent invents the brand from scratch unless you give it something to inherit from.

## The basic fix

Google's open-source `design.md` convention is a real fix. One file. Tokens for color, typography, spacing. Attach it to the prompt. The agent generates with at least the surface-level palette intact.

It works. It's also incomplete.

## What's missing from a basic design.md

A token list gets you *technical* consistency — same colors, same fonts. It doesn't get you *aesthetic* consistency. Two pages can use the same colors and still feel like they came from different designers.

The missing layer is the **soul**. The reasons behind the tokens. The traditions the brand pulls from. The motion register. The voice. The recurring motifs that make the brand recognizable when the colors are stripped away. The anti-patterns that catch the moment the work goes generic.

When the soul is encoded, the agents inherit *taste*, not just tokens.

## designdna's bet

The bet is that **prose belongs in the design system**, not in a separate brand book PDF that nobody reads.

Tokens tell an agent what to use. Prose tells an agent *why*. The Soul section, the Voice register, the References — these are the parts of a brand book that have always lived in deck slides or 40-page PDFs. Put them in the same file as the color tables, and they actually influence output.

This is the central move: stop separating "brand" from "design tokens." They're the same thing. They've always been the same thing. We just used to keep them in different files because PDFs were where prose lived and JSON was where tokens lived.

In a markdown-native, AI-consuming world, neither is true anymore. Markdown handles both. So put both in one file.

## Why the persona cast

A design system without a workflow is a museum. designdna ships with a default workflow — the Painter, the Architect, the Voice, the Critic, the Conductor — because the alternative is every team inventing their own ad-hoc agent prompts.

The personas are characters. They have voice. They argue with each other. They produce better work because the Critic catches what the Painter wouldn't notice and the Voice catches what the Architect doesn't care about.

If you don't like the cast, swap it. The point is that there *is* a cast — that the work passes through specific judgment patterns instead of through one undifferentiated "make it good" prompt.

## Why the skill constellation

A landing page and a slide deck have different constraints. Same brand, but the medium changes what's allowed and what's required. A skill is the medium-specific layer that sits between the brand soul (design.md) and the artifact.

Without skills, every prompt re-invents the medium. With skills, the medium is encoded once, and the brand inherits into every artifact via the same design.md.

That's the whole stack:

```
design.md (soul + tokens + rules)
   ↓
skill (medium-specific constraints + flow)
   ↓
persona cast (judgment patterns)
   ↓
artifact (the thing you ship)
```

Same DNA, every time, every medium.

## Why markdown

Three reasons:

1. **LLMs read markdown natively.** It's the lowest-friction format for an agent to parse.
2. **Humans read markdown natively.** A designer can edit `design.md` in any text editor and see what they're doing.
3. **Git diffs are readable.** When the brand soul shifts, the diff tells you exactly what changed.

JSON tokens are great for build pipelines. Markdown is great for the source of truth. We can always export markdown to whatever format your build system needs. We can't reverse-engineer soul from JSON.

## Why "designdna"

Because "design.md" is the file format. designdna is the *system* — the spec, the skills, the personas, the conventions, the launch repo.

DNA because it's the thing every artifact inherits from. The same instructions producing every cell of the organism. Strip out the DNA and the organism doesn't know what it's building.

That's the model. The artifact is the organism. The design.md is the DNA.

## What this is not

- **Not a replacement for designers.** Designers write the soul. designdna gives them a file to write it *into*. The agents are the executors, not the originators of taste.
- **Not a one-size-fits-all template.** The included `design.md` is a *template*. Real brands fork it and rewrite the Soul section in their voice.
- **Not a closed ecosystem.** Skills are markdown. Personas are markdown. You can read them, fork them, replace them. There's no proprietary runtime.
- **Not a finished thing.** v1 is opinionated but humble. The schema will evolve. The references section will get a community-contributed library. The skill set will grow.

## Who this is for

- Solo builders shipping multiple touchpoints (landing, app, deck, social, email) who keep losing consistency between them.
- Small teams without a full-time designer who need every output to look like the same brand.
- AI-native operators building with Claude / GPT / Cursor / Cowork / etc. and wanting their AI outputs to inherit taste.
- Anyone who's looked at their own product surface and thought *I have a typography problem AND a color problem AND the deck doesn't match the site AND the email signature is its own thing*.

If that's you, this file fixes that. Slowly, and once.

## The thesis in one line

> The constraint is the shortcut. Encode the brand soul once, and every AI output starts from coherence instead of having to fix incoherence after the fact.

That's the bet.

---

*Written 2026-05-07 by Jene Maybury. MIT licensed. Open to PRs that sharpen the thinking.*
