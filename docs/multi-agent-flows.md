# Multi-Agent Flows

How the persona cast collaborates when a skill is invoked. Five named flows + the meta-flow.

---

## Standard flow (default)

The default order most skills use:

```
   ┌─────────┐
   │  brief  │
   └────┬────┘
        │
        ▼
   ┌─────────┐
   │ Painter │  ← 2-3 sketches, register-first
   └────┬────┘
        │
        ▼
   ┌───────────┐
   │ Architect │  ← lock grid, tokens, templates
   └─────┬─────┘
         │
         ▼
   ┌─────────┐
   │  Voice  │  ← rewrite copy through Voice & Tone
   └────┬────┘
        │
        ▼
   ┌─────────┐
   │ Critic  │  ← anti-patterns, token compliance
   └────┬────┘
        │
        ├── reject ──▶ route to responsible persona, loop
        │
        ▼
   ┌────────────┐
   │ Conductor  │  ← cross-artifact check, ship call
   └─────┬──────┘
         │
         ▼
       ship
```

Used by: landing-page, social-asset, email-campaign (all default to this order).

---

## Slide deck flow (per-slide critic loop)

Decks need per-slide review, not whole-deck review. Errors at slide 3 propagate to slides 4-10 if you wait.

```
brief
  │
  ▼
Painter → narrative arc + cover sketch
  │
  ▼
Architect → assigns Composition Template per slide
  │
  ▼
Voice → drafts headlines + speaker notes
  │
  ▼
[ for each slide ]
  ┌──────────────────────────────┐
  │ Architect renders slide N    │
  │       │                      │
  │       ▼                      │
  │ Critic reviews slide N       │
  │       │                      │
  │       ├── reject ──▶ loop    │
  │       │                      │
  │       ▼                      │
  │ next slide                   │
  └──────────────────────────────┘
  │
  ▼
Conductor → whole-deck consistency check
  │
  ▼
ship
```

Used by: slide-deck.

---

## Motion flow (Painter-heavy)

Motion is fluid. The Architect still locks timing/easing, but the Painter has more room than usual.

```
brief
  │
  ▼
Painter → 3-beat motion concept (setup, move, land)
       AND identifies which design.md motif animates
  │
  ▼
Architect → maps timing + easing tokens to each beat
  │
  ▼
Critic → motion register check
       + anti-pattern check
       (does this MOVE the way the brand moves?)
  │
  ▼
output (Quick Cut / motion spec / Lottie)
```

Note: no Voice in this flow unless overlay text appears.

Used by: motion-piece.

---

## Iteration flow (rejection routing)

When the Critic rejects, the Conductor routes the work back to the responsible persona. The other personas don't redo their work — only the responsible one re-enters.

```
Critic rejects
  │
  ▼
Conductor reads rejection
  │
  ├── token / structure violation ──▶ Architect re-renders
  │
  ├── copy / register violation ────▶ Voice rewrites
  │
  ├── register-level violation ─────▶ Painter re-sketches
  │   (the whole sketch is wrong, not a token issue)
  │
  ├── system-level rejection ───────▶ escalate to human
  │   (we've hit this 3+ times — design.md may need updating)
  │
  ▼
re-enter standard flow at the routed persona's stage
  │
  ▼
Critic re-reviews
```

The iteration budget (set by the Conductor) caps this loop. If three iterations don't pass, the Conductor escalates to the human.

---

## Cross-medium consistency check

When multiple artifacts ship as a package (launch with landing + deck + carousel + email + tweet thread), the Conductor runs a final pass *after* every individual artifact has passed the Critic.

```
[ each artifact has passed individual Critic review ]
  │
  ▼
Conductor lays them out side-by-side
  │
  ▼
Checks:
  • Same color palette in use across all? (no drift)
  • Same fonts in use? (no drift)
  • Signature motifs consistent in placement?
  • Voice register holds across mediums?
  • Cover slide of deck visually consistent with landing hero?
  • Email subject line voice matches landing headline voice?
  • Carousel cover and landing hero share register?
  │
  ▼
If yes ──▶ Conductor calls ship for the whole package
  │
If no  ──▶ artifact that drifted goes back
           (Architect or Voice fixes; re-Critic; re-Conductor)
```

This is the test design.md exists to pass. If the package ships and the artifacts don't look like they're from the same designer, design.md failed — and the Conductor flags that for the human to update the source.

---

## The meta-flow (when does design.md itself need updating?)

design.md isn't a static file. It evolves. The Conductor watches for signals that the file itself needs work:

- **Recurring rejections of the same type across artifacts.** If the Critic rejects three different artifacts for "color drift" and the drift is to the same un-tabled color, the color probably needs to be added to design.md.
- **Missing template.** If multiple Painters keep sketching layouts that don't match any named Composition Template AND those sketches are good, a new template should be added.
- **Anti-vocabulary gaps.** If the Voice keeps catching the same banned word in agent output and that word isn't on the things-we-don't-say list, add it.
- **Motif ambiguity.** If the Architect keeps placing a motif inconsistently, the SIGNATURE MOTIFS section needs sharper placement rules.

The Conductor surfaces these to the human at the end of a session. The human updates design.md. The CHANGELOG section notes what changed and why.

This is how the file stays alive instead of going stale.

---

## Persona invocation cheat sheet

| Task | Personas (in order) |
|---|---|
| New landing page | Painter → Architect → Voice → Critic → Conductor |
| New deck | Painter → Architect → Voice → [per-slide Architect+Critic] → Conductor |
| New mobile screen | Painter → Architect → Voice → Critic |
| Motion piece | Painter → Architect → Critic |
| Social carousel | Painter → Architect → Voice → [per-slide Critic] → Conductor |
| Email | Voice (lead) → Architect → Critic |
| Email sequence | Conductor (plans) → Voice → Architect → Critic per email |
| Subject line only | Voice → Critic |
| Token check on existing artifact | Critic only |
| Copy rewrite on existing artifact | Voice → Critic |
| Multi-artifact launch | Conductor (orchestrates whole package), then standard per-artifact |

---

*Multi-agent isn't novelty. It's structured disagreement. The persona cast exists so the work passes through five different judgment patterns and comes out coherent.*
