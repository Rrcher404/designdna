---
name: mobile-app-screen
description: Use when the user asks for a mobile app screen, app mockup, mobile UI, iOS/Android screen, app onboarding flow, or mobile-first interface. Triggers on "mobile screen", "app mockup", "iOS design", "Android UI", "onboarding flow", "mobile app". Produces a React Native component, a static HTML/SVG mockup, or a mobile-sized HTML preview that strictly inherits from design.md.
inputs:
  - /design.md (REQUIRED)
  - brief (REQUIRED — what's the screen, what action does it enable, what state is shown)
outputs:
  - /output/Screen.tsx (React Native component)
  - /output/screen.html (static mockup, 390x844 viewport)
connectors_used:
  - local file output (default)
  - mcp__c336040e-...__document_render_layout (Adobe Express, for static mockup PNG)
personas_invoked:
  - the-painter
  - the-architect (heavy — touch targets, safe areas, scroll behavior)
  - the-voice (microcopy)
  - the-critic
---

# Mobile App Screen

## When to use

User says any of: *"design a mobile screen", "app mockup", "iOS / Android UI", "make a screen for [feature]", "onboarding flow", "settings screen"*.

This skill produces ONE screen at a time. For multi-screen flows, invoke the skill per screen with a flow doc tying them.

## What you'll produce

Default: a static HTML mockup at 390x844 (iPhone 15 viewport) that:
- Pulls colors, type, spacing from `design.md`
- Uses mobile-appropriate scaling (display sizes drop to 32-44pt)
- Respects safe areas (top inset 47px, bottom inset 34px)
- Uses 44x44pt minimum tap targets
- Includes at least one Signature Motif

React Native variant: a `Screen.tsx` with `StyleSheet` values pulled from design.md tokens.

## Step 1: Load design.md

Same parse order as other skills. Special attention to:

- **TYPOGRAPHY** — display sizes scale DOWN on mobile. Hero 32-44pt instead of 48-72pt.
- **SPACING & GRID** — mobile uses tighter spacing. `space-6` (24px) becomes outer margin instead of `space-18`.
- **CROSS-MEDIUM CONSTRAINTS** — read the Mobile sub-section explicitly.

## Step 2: Apply medium-specific constraints

Mobile-specific rules:

- **Safe areas**: Top 47px (status bar), bottom 34px (home indicator). No content in those zones.
- **Tap targets**: 44x44pt minimum. Even tiny chips and tags get padded to 44pt tappable zone.
- **Thumb zones**: Primary actions in the lower 60% of the screen. Top zone is for context, not interaction.
- **One screen, one job**: Each screen does one primary thing. If two primary actions exist, you have two screens.
- **Scroll behavior**: Long content scrolls cleanly with sticky CTA at bottom or sticky header at top — pick one.
- **Loading states**: Skeletons matching final layout. Never spinners as the only state.

## Step 3: Persona handoff

```
Brief in
   ↓
the-painter      → sketches the screen direction, picks the hero element
   ↓
the-architect    → assigns zones (header / content / CTA), enforces safe areas + tap targets
   ↓
the-voice        → writes microcopy: button labels, empty states, error states
   ↓
the-critic       → checks tap targets, anti-patterns, design.md compliance
   ↓
output
```

## Step 4: Connector / tool usage

**Default (HTML mockup):** Write `/output/screen.html` with viewport meta `width=390`. Inline-style with design.md tokens as CSS variables.

**React Native variant:** Generate `Screen.tsx` with `StyleSheet.create` block. Token values pulled from design.md tables.

**Static PNG export:** Use Adobe Express MCP `document_render_layout` to render the screen as a 1:1 PNG for portfolio / mockup decks.

## Step 5: Quality gates

- [ ] Every color from design.md tables
- [ ] Display sizes scaled appropriately (not desktop sizes)
- [ ] Safe areas respected (top 47px, bottom 34px)
- [ ] All tap targets ≥44x44pt
- [ ] Single primary action per screen
- [ ] At least one Signature Motif (scaled appropriately for mobile)
- [ ] Loading state defined
- [ ] Empty state defined (if applicable)

## Anti-patterns

- Navigation bars with 5+ items (too crowded)
- Modals stacked on modals
- Bottom sheets that don't dismiss with backdrop tap
- Text below 13pt (illegible at hand-distance)
- Two-line CTAs
- Off-canvas drawers as the primary nav (people miss them)
- Skeumorphic gradients on buttons
- Animations that block interaction

## Examples

### Example 1: Onboarding screen 2 of 3

**Brief:** *"Second onboarding screen for a focus app. Show the user how the timer works in one concept."*

**Layout:**
- Top safe area zone (47px) empty
- Series label: "STEP 2 OF 3" + tiny progress dots
- Display headline (32pt): "Three sessions. One break."
- Editorial Card with bracketed corners, body in Editorial Serif explaining the protocol
- Bottom-anchored CTA button: "Got it →"
- Bottom safe area zone (34px) empty

### Example 2: Empty state for a notes app

- Display: "Nothing here yet."
- Body: "Your first note will land here."
- Single CTA: "Create note"
- Pixel-cursor signature motif positioned near the CTA, signaling "click here to start"

---

*Skill version: 1.0. Mobile is constraint as gift. Use it.*
