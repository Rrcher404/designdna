# Connector Guide

Practical guidance for which MCP connectors / tools to use with each skill. Most of these are available in Cowork and Claude Code environments. The list is opinionated — when more than one connector could do the job, this guide picks the one that ships fastest.

---

## Adobe Creative Cloud MCP

**Tools:** `mcp__c336040e-...__*` (Adobe Express, Photoshop, Lightroom integrations)

**Use when:**
- Rendering social assets at exact platform dimensions (`document_render_layout`)
- Batch photo retouching (`image_apply_preset`, `image_apply_auto_tone`)
- Generative expand for hero images (`image_generative_expand`)
- Vectorizing logos / motifs (`image_vectorize`)
- Adobe Stock licensing (`asset_license_and_download_stock`)
- Quick Cut highlight reels (`video_create_quick_cut`)
- Animating designs (`animate_design`)

**design.md sections consumed:**
- COLOR (palette overrides)
- TYPOGRAPHY (font assignments)
- SIGNATURE MOTIFS (overlay layers)

**Gotchas:**
- Requires Adobe sign-in. If not authenticated, skill falls back to local rendering.
- Stock images count against license quota — confirm with user before licensing.

---

## Canva MCP

**Tools:** `mcp__e656f13c-...__*`

**Use when:**
- User wants editability after generation (Canva = ongoing edits in their UI)
- Generating from Canva templates (`generate-design`, `generate-design-structured`)
- User has brand kits in Canva (`list-brand-kits`)
- Multi-page designs that need outline review (`request-outline-review`)

**design.md sections consumed:**
- COLOR
- TYPOGRAPHY
- COMPOSITION TEMPLATES (mapped to Canva template selection)

**Gotchas:**
- Canva-exclusive fonts (e.g., Jayagiri Sans) only render correctly inside Canva.
- Editing transactions need explicit commit (`commit-editing-transaction`).

---

## PowerPoint MCP

**Tools:** `mcp__PowerPoint__By_Anthropic___*`

**Use when:**
- Generating decks for users who live in PowerPoint
- Decks that will be edited downstream by a non-technical stakeholder
- PDF export (`export_pdf`)

**design.md sections consumed:**
- COMPOSITION TEMPLATES (each maps to a slide layout)
- TYPOGRAPHY
- COLOR
- SIGNATURE MOTIFS (rendered as slide-level images)

**Gotchas:**
- One presentation open at a time per session. Close before opening next.
- Speaker notes are a separate field from slide body — populate both.
- Custom font rendering depends on font availability on the open machine.

---

## Word MCP

**Tools:** `mcp__Word__By_Anthropic___*`

**Use when:**
- Long-form documents (briefs, white papers, internal docs)
- PDF export from Word
- When the user explicitly wants .docx output

**design.md sections consumed:**
- TYPOGRAPHY
- COLOR (heading colors, accent runs)
- VOICE & TONE (the document's whole copy passes through Voice)

**Gotchas:**
- Less granular layout control than HTML or PPTX.
- Best for content-heavy artifacts where typography is doing most of the work.

---

## Vercel MCP

**Tools:** `mcp__56697543-...__deploy_to_vercel`, `list_projects`, `get_deployment`

**Use when:**
- Landing-page skill needs a live URL
- Static deck / portfolio site deploy
- Edge runtime considerations (deploy_to_vercel handles this)

**design.md sections consumed:**
- (Not directly — Vercel handles the deploy. The artifact already has design.md baked in.)

**Gotchas:**
- Requires Vercel auth. First-time setup needs `gh` or token flow.
- Deploys are public unless configured private. Confirm with user before going live.

---

## Gmail MCP

**Tools:** `mcp__cff6865d-...__create_draft`, `list_drafts`, `search_threads`

**Use when:**
- Email-campaign skill produces a single email or sequence
- User wants the email landed in Gmail drafts for review-before-send

**design.md sections consumed:**
- VOICE & TONE (whole email passes through)
- COLOR (inline styles)
- TYPOGRAPHY (email-safe font fallbacks)
- ANTI-PATTERNS (vocabulary checks)

**Gotchas:**
- ALWAYS create_draft. Never send directly. User reviews in Gmail before sending.
- HTML emails render differently in different clients — test plan: Gmail desktop, Gmail iOS, Apple Mail, Outlook desktop.

---

## Notion MCP

**Tools:** `mcp__b5d85ee9-...__notion-create-pages`, `notion-update-page`, `notion-search`

**Use when:**
- Brand documentation lives in Notion (the design.md may also live in Notion)
- Client-facing brand hub pages
- Editorial publishing flows where the source-of-truth is Notion

**design.md sections consumed:**
- VOICE & TONE
- COLOR (Notion supports limited color customization — use ink + accent only)
- TYPOGRAPHY (Notion font choices are limited — pick the closest match)

**Gotchas:**
- Notion's design surface is constrained. Don't fight it. Use Notion for content, link out to richer assets.
- Page hierarchy matters — confirm parent page before creating children.

---

## ElevenLabs MCP (audio)

**Tools:** `mcp__ElevenLabs_Player__*` — generate_music, generate_sound_effect, generate_tts

**Use when:**
- Motion-piece skill needs an audio bed
- Brand jingle / sonic identity work
- Voice-overs for video content

**design.md sections consumed:**
- SOUND / SONIC (if the brand has this optional section)
- SOUL (register sets the audio mood — calm vs. urgent)

**Gotchas:**
- Generated music may have licensing constraints — confirm the use case (commercial vs. internal).
- Voice clones require additional setup.

---

## GitHub MCP

**Tools:** `mcp__plugin_engineering_github__authenticate`, plus standard GitHub operations

**Use when:**
- Pushing the design.md repo to GitHub
- Reading reference implementations from public repos
- Versioning the design.md file with commits

**design.md sections consumed:**
- (Not directly — GitHub stores the file)

**Gotchas:**
- Auth flow on first use. Subsequent calls reuse the token.
- Pushing public repos is irreversible — confirm with user before public push.

---

## Postiz (social scheduling)

**Tools:** `mcp__plugin_postiz_postiz`

**Use when:**
- Scheduling launch posts across X / LinkedIn / IG / etc.
- The carousel built by social-asset is ready to publish on a schedule
- Multi-platform launch coordination

**design.md sections consumed:**
- (Not directly — the assets are already built)
- VOICE & TONE (caption / post-body copy passes through Voice)

**Gotchas:**
- Requires per-channel auth.
- Scheduled time should respect the user's timezone explicitly.

---

## When NO connector is needed

Plenty of skill outputs don't need a connector at all. Just write the file. The skill outputs:

- HTML to `/output/index.html` — drop into any static host
- PPTX to `/output/{name}.pptx` — open in PowerPoint or import to Google Slides
- PNG to `/output/social/*.png` — upload manually to scheduling tool
- Markdown spec to `/output/motion-spec.md` — hand to a motion designer

If the user wants automation (deploy, schedule, draft in Gmail), reach for connectors. If they want files, just write files.

---

## Connector availability check

Before using any connector, confirm it's authenticated:

1. Try the operation
2. If it errors with auth required, run the connector's `authenticate` tool
3. Wait for user to complete OAuth in their browser
4. Run `complete_authentication` to confirm
5. Retry the original operation

Don't bother the user about connector setup if you don't actually need that connector for this task.

---

*The right tool ships fast. The wrong tool spins. Pick once.*
