# designdna

> One file. Every medium. Same designer.

**designdna** is an opinionated, agent-native upgrade to the open-source `design.md` convention. It encodes the *soul* of a brand — typography, color, spacing, voice, signature motifs, anti-patterns, and the felt experience the brand is trying to deliver — into a single markdown file your AI agents read before doing any creative work.

Pair it with the included **skill constellation** (landing pages, slide decks, mobile screens, motion pieces, social assets, email campaigns) and the **persona cast** (the Painter, the Architect, the Critic, the Voice, the Conductor), and every artifact you ship — from your hero page to your pitch deck to your launch tweet — looks like it came from the same designer.

That's the whole pitch. Brand consistency as a forcing function for clarity.

---

## Why this exists

Most small teams don't have brand debt from too much design. They have brand debt from too little.

You ship a landing page that looks great. Then you make a deck for a pitch and it looks like a different company. Then you ship a launch video and it's a third company. Then you make a social card and now it's four. By the time a customer sees three of your touchpoints they're not sure what you're actually selling.

The fix isn't more design. The fix is *encoding the design soul once*, then making every AI output inherit from it.

That's what `design.md` does. That's what designdna takes further.

---

## What's in here

```
designdna/
├── design.md              ← Canonical template. Copy this. Fill it in.
├── spec/
│   ├── SPEC.md            ← The full schema spec.
│   └── RATIONALE.md       ← Why we built it this way.
├── skills/
│   ├── README.md          ← How to use skills.
│   ├── landing-page/
│   ├── slide-deck/
│   ├── mobile-app-screen/
│   ├── motion-piece/
│   ├── social-asset/
│   └── email-campaign/
├── personas/
│   ├── README.md
│   ├── the-painter.md
│   ├── the-architect.md
│   ├── the-critic.md
│   ├── the-voice.md
│   └── the-conductor.md
├── docs/
│   ├── multi-agent-flows.md
│   ├── connector-guide.md
│   └── how-to-extract-from-a-brand.md
├── examples/
│   └── editorial-light.design.md
└── launch/
    └── x-post.md
```

---

## Quickstart (5 minutes)

1. **Copy `design.md`** to the root of any project.
2. **Fill it in** — Soul/Philosophy section first (prose, evocative). Tokens second. Rules third.
3. **Drop a `/skills/` folder** in your project. Copy the skill files for the mediums you ship.
4. **Tell your AI agent**: "Read `design.md` first, then load `/skills/landing-page/SKILL.md`, then build me [thing]."
5. The agent now has the soul, the structure, and the constraints. It produces something coherent on the first try.

That's it. The trick isn't complexity — it's *forcing the agent to consume the soul before it picks up the brush*.

---

## The mental model

> The HTML is the dish. The `design.md` is the recipe. The skills are the ingredients. The personas are the cooks.

When you're building anything — a landing page, a deck, a video — there are four jobs happening:

1. **Sketching** (someone has to make the messy, alive first move)
2. **Locking** (someone has to enforce the grid, the tokens, the structure)
3. **Voicing** (someone has to make the words sound like *us*, not like a model)
4. **Reviewing** (someone has to catch the rule break before it ships)

The personas in `/personas/` are those four jobs, named and given soul. The skills in `/skills/` orchestrate them for each medium. The `design.md` is the source of truth they all answer to.

---

## What's different from a basic design.md

A basic `design.md` is a token list. Colors, fonts, spacing.

designdna adds:

- **A Soul / Philosophy section** — prose that captures the felt experience. Why does the brand feel the way it feels? What traditions does it pull from? What's the register? Without this, agents produce technically-correct slop.
- **Signature motifs** — the recurring marks that make a brand recognizable at a glance. (Bracket corners. A specific accent. A pixel cursor. The thing that, if you removed it, the brand evaporates.)
- **Anti-patterns** — explicit list of what the brand does NOT do. Critical for agent constraint.
- **Voice & tone with vocabulary** — register, things-we-say / things-we-don't, sample phrases.
- **Motion language** — easing curves, timing, what motion *feels* like in this brand.
- **Cross-medium constraints** — how the brand expresses across web / mobile / slides / motion / social / print.
- **Agent Notes per section** — explicit guidance for what an LLM should literally do with this section.
- **References / second-brain** — the taste antecedents. Where the soul came from.

If you only encode tokens, you get a brand that's technically consistent and emotionally dead. Encode the soul and the agents make alive things.

---

## The skill constellation

| Skill | Produces | Connectors |
|---|---|---|
| `landing-page` | Single-page web hero/marketing | Vercel, local HTML |
| `slide-deck` | Pitch / product decks | PPTX MCP, Canva, HTML deck |
| `mobile-app-screen` | App screen mockups | React Native, static HTML/SVG |
| `motion-piece` | Short loops, video | Adobe Quick Cut, AE spec |
| `social-asset` | Feed-ready images | Adobe Express, Canva |
| `email-campaign` | HTML emails, sequences | Gmail, exported HTML |

Every skill loads `design.md` first. Every skill cites which sections it consumes. Every skill has an anti-pattern check before output.

Add your own skill in 10 minutes — copy any `SKILL.md`, change the medium, write the medium-specific constraints. It still inherits the soul because it still loads `design.md`.

---

## The persona cast

| Persona | Job | When invoked |
|---|---|---|
| **The Painter** | First sketch. Messy, alive, intuitive. | At the start. Always. |
| **The Architect** | Locks the grid, tokens, composition. | After Painter. Always. |
| **The Voice** | Owns copy register and vocabulary. | When words appear. |
| **The Critic** | Enforces design.md. Rejects rule-breaks. | Last. Final gate. |
| **The Conductor** | Calls the others in the right order. Decides loops. | Always running. |

Read `/personas/` to meet them. They have voice. They argue. They produce better work because they push each other.

---

## Real talk: who this is for

- **Solo builders** shipping multiple touchpoints (landing, app, deck, social, email) and bleeding consistency between them.
- **Small teams** without a full-time designer who need every output to look like the same brand.
- **AI-native operators** building with Claude / GPT / Cursor / etc. and wanting their AI outputs to inherit taste, not invent it each time.
- **Anyone** who's looked at their own product surface and thought "I have a typography problem, and a color problem, and the logo on the deck doesn't match the logo on the site, and the email signature is its own thing."

This is the file that fixes that.

---

## Inspired by

- Google's open-source `design.md` convention
- The original `CLAUDE.md` and `AGENTS.md` patterns
- The skill / SKILL.md pattern from Claude Code
- Years of small teams losing the plot on consistency between their landing page and their pitch deck

## License

MIT. Take it. Fork it. Ship better things with it. If you do, I'd love to see — tag the repo or DM.

## Author

Built by [Jene](https://github.com/) — solo builder, brand-soul obsessive. Part of a broader bet that taste is the moat.

---

> Taste is developed, not downloaded. But the file that holds your taste — that you can write down, version, and share. That's what designdna is.
