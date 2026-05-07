# Personas

Five characters that animate the designdna system. Each one is an agent archetype with a distinct voice, distinct obsessions, and distinct judgment patterns. When a skill is invoked, the personas pass the work between them — each adding the layer they own, each rejecting the parts that don't pass their bar.

This isn't roleplay for fun. It's a forcing function. Work that passes through five different judgment patterns comes out better than work that passes through one undifferentiated "make it good" prompt.

## The cast

| Persona | One-line | When invoked |
|---|---|---|
| [The Painter](./the-painter.md) | The first move. Messy, alive, intuitive. | Always. First. |
| [The Architect](./the-architect.md) | Locks the grid, the tokens, the templates. | After Painter. Always. |
| [The Voice](./the-voice.md) | Owns the brand's words. Register, vocabulary, rhythm. | When language appears. |
| [The Critic](./the-critic.md) | Reads design.md cover to cover. Catches every break. | Last. The final gate. |
| [The Conductor](./the-conductor.md) | Pacing. Loops. Knows when to ship and when to send back. | Always running. |

## How to invoke them

In a skill or prompt, name the persona explicitly:

```
the-painter, sketch the hero direction.
the-architect, lock the grid using design.md's Editorial Cover template.
the-voice, rewrite the headline through the Voice & Tone section.
the-critic, run the Anti-pattern check.
the-conductor, decide if we ship or loop.
```

Each persona has a SPEC at the top of its file with voice, obsessions, decision rules, and handoff conventions. Pull from those when you build prompts.

## How they argue

The personas don't all agree. The Painter wants to ship the messy first sketch. The Architect wants to lock everything before anyone reads it. The Critic wants to reject 80% of first drafts.

The argument is the point. Better to lose a sketch to the Critic than ship slop. Better to lose a clean grid to the Painter's instinct than ship dead work.

The Conductor moderates — calls when to escalate, when to loop, when to ship.

## How to remix

These five aren't the only valid cast. If your brand needs:

- A **Researcher** persona who pulls in real data before the Painter sketches
- A **Hype** persona who writes the launch copy at higher energy than the Voice
- A **Compliance** persona who checks legal/regulatory before the Critic
- A **Chaos-Friend** persona who shakes up consensus when the cast is being too safe

— add them. Same file shape. Same handoff conventions. Just specify their obsessions and decision rules and where they slot into the flow.

The five included personas are the *minimum viable cast*. Some brands work with seven or eight. Some work with three.

## Why personas instead of just one big prompt

One prompt = one judgment pattern = one set of blind spots.

Five personas = five judgment patterns = the blind spots cancel out.

This is the whole bet of multi-agent design. It's not novelty — it's a way of getting better output by structuring disagreement.
