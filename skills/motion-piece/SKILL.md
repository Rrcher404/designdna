---
name: motion-piece
description: Use when the user asks for a motion design piece, video, sizzle reel, animated logo, hero animation, loop, GIF, or any time-based artifact. Triggers on "motion", "animation", "video", "loop", "sizzle reel", "GIF", "animated hero", "kinetic". Produces an Adobe Quick Cut output, a motion spec for After Effects, or a CSS/Lottie animation that strictly inherits from design.md's Motion section.
inputs:
  - /design.md (REQUIRED)
  - brief (REQUIRED — duration, intent, source material if cutting from existing footage)
outputs:
  - Adobe Quick Cut video URL (when cutting from source)
  - /output/motion-spec.md (After Effects directives)
  - /output/loop.css or /output/loop.json (Lottie spec)
connectors_used:
  - mcp__c336040e-...__video_create_quick_cut (cut from source video)
  - mcp__c336040e-...__animate_design (animate an Adobe design)
  - mcp__ElevenLabs_Player__generate_music (optional bed)
  - mcp__ElevenLabs_Player__generate_sound_effect (optional)
personas_invoked:
  - the-painter (heavy — motion is fluid, the painter has more room)
  - the-architect (timing + easing as structure)
  - the-critic (motion register check — does this MOVE the way the brand moves?)
---

# Motion Piece

## When to use

User says any of: *"motion design", "animate this", "make a sizzle reel", "loop for the hero", "animated logo", "video for the launch", "30-second teaser"*.

If the user wants slide transitions for a deck, that's the `slide-deck` skill, not this one. Motion-piece is for standalone time-based artifacts.

## What you'll produce

Three possible outputs depending on brief:

1. **Cut from source video** — use Adobe Quick Cut to create a 15-30 second highlight reel from existing footage.
2. **Motion spec for After Effects** — markdown directives a motion designer can execute (or fed into a motion-AI tool).
3. **CSS/Lottie loop** — short loop for a hero section or social GIF.

Every output references design.md's Motion section for easing, timing, and register.

## Step 1: Load design.md

Special attention:

- **MOTION** — easing tokens, timing tokens, motion register prose
- **SOUL** — the register sets the *feel* of motion (calm vs. snappy vs. playful)
- **SIGNATURE MOTIFS** — motifs need motion-friendly versions (a bracket corner can draw on; a pixel cursor can blink)
- **COLOR** — accent colors get motion priority (the moment of accent is often the moment of motion)

## Step 2: Apply medium-specific constraints

Motion has its own laws:

- **Restraint**: If a motion exists only because someone could add it, remove it. Decoration motion is anti-pattern.
- **Easing**: Default to `ease-soft` (cubic-bezier(0.4, 0, 0.2, 1)) at 250ms. Escalate to heroic timing only for narrative beats.
- **Timing layers**: Hero motion 600-900ms. Standard transitions 250-350ms. Micro-interactions 150ms.
- **Loops**: Must be seamless. The loop point is undetectable.
- **Sound**: Motion with sound is heavier than motion without. Default to silent unless brief specifies.
- **Frame rate**: 30fps for casual, 60fps for premium feel. Match the brand register.

## Step 3: Persona handoff

```
Brief in
   ↓
the-painter      → drafts the motion concept (3-beat arc: setup, move, land)
                   AND identifies which design.md motif animates
   ↓
the-architect    → maps timing + easing tokens to each beat
   ↓
the-critic       → checks motion register: does this move the way the brand moves?
                   AND confirms anti-pattern compliance (no decorative motion,
                   no overshoot bounce, no autoplay-with-sound for landing surfaces)
   ↓
output (Quick Cut, motion spec, or Lottie)
```

## Step 4: Connector / tool usage

**Cutting from source video:**
```
mcp__c336040e-...__video_create_quick_cut
  - asset_id: source video
  - duration: 15-30s typical
  - hint: "highlight reel" / "sizzle" / brief specifics
```

**Animating an existing design:**
```
mcp__c336040e-...__animate_design
  - design_id: existing Adobe design
  - motion_type: choose based on register (subtle pan / scale / fade / write-on)
```

**Audio bed (optional):**
```
mcp__ElevenLabs_Player__generate_music
  - prompt: register-matching ("calm minimal piano" / "warm electronic pad")
  - duration: matches video duration
```

## Step 5: Quality gates

- [ ] Motion spec cites specific easing tokens from design.md
- [ ] Timing matches register (calm brand → no snappy 150ms hero motion)
- [ ] Loops are seamless (loop point invisible)
- [ ] No autoplay-with-sound on landing-bound output
- [ ] If text appears: same fonts as design.md (no system fallbacks)
- [ ] Frame rate matches register

## Anti-patterns

- Bouncy overshoot easings on serious brands
- Decorative motion (motion that exists "to feel modern" with no narrative job)
- Text animations where text appears letter-by-letter for >2 words (slow, distracting)
- Spinning logos
- Particle effects that don't carry meaning
- Stinger transitions between cuts (cuts should be clean unless register calls for stinger)
- Autoplay video with sound on landing pages
- Hero motion >3 seconds without a payoff

## Examples

### Example 1: Hero loop for a landing page

**Brief:** *"15-second silent loop for the hero of a calm productivity app's landing page."*

**Motion arc:**
- 0-3s: Bracket corners fade in around a centered card (ease-soft, 600ms each, staggered)
- 3-9s: Card content type writes-on (write-on at 30 chars/sec, ease-soft)
- 9-12s: One word in the headline highlights with accent color (color shift, 350ms, ease-soft)
- 12-15s: Bracket corners pulse subtly (3% scale, 800ms breathing rhythm)
- Loop seam: bracket corners fade out at 14.5s, fade in at 0s. Invisible.

### Example 2: 30-second product sizzle from existing footage

Use Adobe Quick Cut on the source video. Hint: *"highlight reel showing the product in 4 distinct moments — typing, organizing, sharing, exporting. Calm pacing. Match the editorial register of the brand."*

Audio: optional minimal piano bed at -18dB (ducked under ambient room tone).

---

*Skill version: 1.0. Motion is restraint, not decoration.*
