# designdna SPEC v1

> The schema specification for `design.md` files that follow the designdna convention.

A `design.md` file is a single markdown document at the root of a project that encodes a brand's complete visual and verbal soul. It is consumed by both humans (designers, developers) and AI agents (which read it before generating any creative artifact).

This spec defines the required and optional sections, the conventions for each, and the contract an agent can rely on when consuming a design.md.

---

## File contract

A designdna-compliant design.md file:

1. Lives at the **root of the project** (or a clearly-pointed-to location).
2. Begins with **YAML frontmatter** containing: `name`, `version`, `brand`, `last_updated`, `license`, `schema` (e.g., `designdna/v1`).
3. Has **section headings** at H2 level (`##`) for each major area.
4. Includes **Agent Notes** as a blockquote at the bottom of every section that the agent must literally consume.
5. Is **markdown-only**. No JSON, no YAML configs, no separate token files. Tables for tokens. Prose for soul. Code fences only for layout templates and motion specs.

---

## Required sections (in order)

A valid design.md MUST include these sections in this order. Order matters — agents read top-to-bottom and the *register* is set before the tokens.

### 1. SOUL
Prose. Evocative. 100-300 words. Captures the felt experience of the brand. References traditions, antecedents, vibes. Sets the *mood* before any token appears.

**Why:** Without this, agents produce technically-correct, emotionally-dead output. The Soul section is what makes the agent reach for the right colors before it reads the color table.

### 2. COLOR
Markdown tables of color tokens.

Required columns: **Role**, **Color name** (human label), **Hex** (or CSS-valid value), **Usage**.

Two sub-sections required:
- **Primary palette** — canvas, ink, accent, border at minimum.
- **Functional colors** — data positive / negative / neutral (used sparingly).

Followed by a **Color rules** sub-section: prose constraints (e.g., "Pure white is forbidden").

### 3. TYPOGRAPHY
Markdown table of font roles + rules.

Required table columns: **Role**, **Font**, **Weight**, **Size range**.

Required roles: Display/Hero, Headline, Subhead, Body, Label, Stat display.

Followed by **Typography rules** sub-section.

### 4. SPACING & GRID
Token table for spacing values + grid system.

Required: a baseline unit (e.g., 24px). All other spacing should be multiples of the baseline.

### 5. RADIUS, SHADOWS, BORDERS
Tokens for these interaction-affordance values.

### 6. SIGNATURE MOTIFS
The recurring marks that make the brand recognizable at a glance. Numbered list with prose description + spec for each.

**Why:** This is what separates a brand from a token list. Bracket corners. A specific texture. A signature accent move. The motifs are the irreducible identity.

### 7. COMPOSITION TEMPLATES
Named layout templates the brand uses repeatedly. Each template gets:
- A name (e.g., "Editorial Cover", "Hero Stat", "Split Comparison")
- An ASCII diagram showing zones
- A "Used for:" line explaining intent

### 8. VOICE & TONE
Prose register description, plus three lists:
- Things we say (vocabulary, signature phrases)
- Things we don't say (anti-vocabulary)
- Sentence patterns we love / avoid

### 9. MOTION
Easing tokens, timing tokens, and a *motion register* prose statement.

### 10. CROSS-MEDIUM CONSTRAINTS
How the brand expresses across web / mobile / slides / motion / social / email / print.

### 11. ANTI-PATTERNS
Bullet list of explicit don'ts. The most important section for agent constraint.

### 12. REFERENCES / SECOND BRAIN
The taste antecedents. Links and breadcrumbs to the work that informed the brand. When in doubt, look here.

### 13. CHANGELOG
Version history. A new version means the soul moved, not just a token tweak.

---

## Optional sections

- **ICONS** — icon library tokens, stroke widths, sizing conventions
- **ILLUSTRATION** — illustration style guide (line weights, color usage, character treatment)
- **PHOTOGRAPHY** — photographic register, treatment, do's and don'ts
- **SOUND / SONIC** — for brands with audio identity (jingles, UI sounds)
- **A11Y** — accessibility-specific notes (contrast minimums, focus states, motion reduction)

---

## Frontmatter spec

```yaml
---
name: design.md
version: 1.0           # semver — bumps when soul shifts, not when tokens tweak
brand: "Acme Co."      # human-readable brand name
last_updated: YYYY-MM-DD
license: MIT           # how this design.md can be reused
schema: designdna/v1   # schema version this file follows
---
```

---

## Token conventions

### Color tokens
- Use markdown tables, NOT YAML or JSON. LLMs parse markdown tables more reliably than nested config.
- Hex codes in backticks: `` `#0D0D0D` ``
- Role names use Title Case: "Canvas", "Ink Primary".
- Functional colors get their own table.

### Spacing tokens
- Token names follow the pattern `space-{n}` where `n` is the multiple of the baseline unit.
- Always include the pixel value in the table.

### Typography tokens
- Role names map to common typographic vocabulary: Display, Headline, Subhead, Body, Label.
- Font names are exact (Canva-exclusive fonts, paid foundry fonts — name them precisely).
- Always include a fallback or "available where" note for proprietary fonts.

---

## Agent Notes pattern

Every section ends with a blockquote starting `> **Agent Notes:**` — a short, imperative directive for what an LLM should literally do with that section.

Example:
> **Agent Notes:** Every color used in any output MUST appear in the tables above. If you reach for a color that isn't there, STOP and either choose from the list or escalate to ask whether the palette needs a new entry. No invented colors. Ever.

These notes are the contract between the design.md and the agent. They convert prose ("we don't invent colors") into operational instructions ("STOP if you do").

---

## Validation

A valid designdna design.md passes these checks:

- [ ] Frontmatter present with all required keys
- [ ] All 13 required sections present, in order, at H2 level
- [ ] Soul section is prose (not a list), 100-300 words
- [ ] Color section has both Primary and Functional tables, plus rules
- [ ] Anti-patterns section is non-empty
- [ ] At least 3 References listed in second brain
- [ ] Each major section ends with an Agent Notes blockquote

A planned `designdna validate` CLI tool will run these checks. For now, manual review.

---

## Versioning policy

- **MAJOR** version bumps when the schema itself changes (we ship v2 of the spec).
- **MINOR** version bumps when the brand's soul shifts (new typeface, new register, restructured palette).
- **PATCH** bumps for token tweaks, motif refinements, voice updates that don't change the register.

The Changelog section at the bottom tracks all bumps with dates and rationale.

---

## Why these sections, in this order

1. **Soul before tokens** — The Soul section primes the agent's register. If you read the color table first, you generate from the colors. If you read the soul first, you reach for the colors that match the soul.

2. **Tokens before composition** — You can't compose without the materials.

3. **Voice and Motion as their own sections** — These often get rolled into "brand guidelines" PDFs that nobody reads. Putting them in the same file as visual tokens means they actually influence output.

4. **Anti-patterns last** — They're the final filter. The Critic persona consumes this section to enforce.

5. **References at the bottom** — Reference is the taste anchor. When the file doesn't answer a question, the references do.

---

## Comparison: basic design.md vs. designdna

| Section | Google's basic design.md | designdna v1 |
|---------|--------------------------|--------------|
| Frontmatter | Optional | Required |
| Soul / Philosophy | None | Required, prose, 100-300 words |
| Color tokens | Yes | Yes (richer table) |
| Typography | Yes | Yes (richer table) |
| Spacing | Yes | Yes (with baseline rule) |
| Signature motifs | None | Required |
| Composition templates | None | Required |
| Voice & tone | None | Required |
| Motion | None | Required |
| Cross-medium | None | Required |
| Anti-patterns | None | Required |
| References | None | Required |
| Agent Notes | None | Required per section |
| Skill constellation | None | Yes (`/skills/`) |
| Persona cast | None | Yes (`/personas/`) |

The basic version is a token list. designdna is a complete brand operating system in one file.

---

## Extending

To add a new section your brand needs (e.g., DATA VIZ for a chart-heavy brand):

1. Place it in a sensible position relative to required sections (DATA VIZ probably goes between Composition Templates and Voice).
2. Use the same conventions: tables for tokens, prose for soul, end with Agent Notes blockquote.
3. Document the addition in the Changelog.
4. Optional: contribute it back to designdna if it's a section other brands could use.

---

## License

This spec is MIT-licensed. The `design.md` files you write using it are your own — license them however you like.

---

*End of SPEC.*
