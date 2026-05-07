# Skills

Each skill is a markdown directive package an AI agent loads before generating in a specific medium. Every skill loads `/design.md` first, then layers medium-specific constraints on top.

## Available skills

| Skill | Produces | Key connectors |
|---|---|---|
| [`landing-page`](./landing-page/SKILL.md) | Single-page web hero / marketing | Vercel, local HTML/Tailwind |
| [`slide-deck`](./slide-deck/SKILL.md) | Pitch / product / talk decks | PPTX MCP, Canva, HTML deck |
| [`mobile-app-screen`](./mobile-app-screen/SKILL.md) | App screen mockups | React Native, static HTML/SVG |
| [`motion-piece`](./motion-piece/SKILL.md) | Loops, sizzle reels, video | Adobe Quick Cut, AE spec |
| [`social-asset`](./social-asset/SKILL.md) | Feed-ready images for IG/X/LinkedIn | Adobe Express, Canva |
| [`email-campaign`](./email-campaign/SKILL.md) | HTML emails + sequences | Gmail, exported HTML |

## How to use

1. Drop the skill's `SKILL.md` into your project at `/skills/{name}/SKILL.md`.
2. Tell your AI agent: *"Read `/design.md`, then load `/skills/{name}/SKILL.md`, then build me [thing]."*
3. The agent now has the brand soul + the medium constraints + the persona handoff plan.

## How to add a new skill

1. Copy any existing `SKILL.md` to a new folder.
2. Change the frontmatter (`name`, `description`, `outputs`).
3. Rewrite the **medium-specific constraints** — what does *this* medium demand that's different from the others?
4. Cite which `/design.md` sections you consume.
5. Add 1-2 worked examples.

That's it. No build step. No registry. Just a file the agent reads.

## Anatomy of a SKILL.md

Every skill follows the same shape:

```markdown
---
name: skill-name
description: One paragraph, frontloaded with triggers.
inputs:
  - design.md
  - brief
outputs:
  - file paths
connectors_used:
  - MCP names
personas_invoked:
  - persona names
---

# Skill name

## When to use
## What you'll produce
## Step 1: Load design.md
## Step 2: Apply medium-specific constraints
## Step 3: Persona handoff
## Step 4: Connector / tool usage
## Step 5: Quality gates
## Anti-patterns
## Examples
```

The shape is the contract. Stick to it and the skills compose.

## Skills are markdown. They're meant to be edited.

If a skill produces something that doesn't fit your brand, open the SKILL.md and tighten the constraints. The whole system is a few markdown files. Editable, forkable, yours.
