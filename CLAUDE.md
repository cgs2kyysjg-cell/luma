# CLAUDE.md — session context for luma

This file is read automatically by Claude Code / Conductor at the start of every session in this repo. Do not delete or rename it.

---

## What luma is

An exploration-stage project: **AI for community health in sub-Saharan Africa**. The thesis is that AI can take over the operational work that foreign-aid-funded INGOs used to do (protocol decision support, supervision, M&E reporting, supply-chain signals), so ministries of health can run their own community health worker (CHW) programs without depending on donor cycles.

Business model we're exploring: governments contract the service (multi-year MoH master service agreements); pharma Fortune 100 buys de-identified real-world evidence from the same data; the pharma revenue subsidises the ministry tier.

The product today: a WhatsApp companion for CHWs, built as a working prototype. A nurse texts a question in plain language, gets back a response grounded in indexed Ministry of Health protocols via RAG + Claude + Whisper. Audit log + ministry dashboards populate from the same data.

## Current status (as of 2026-12-10)

- **Pre-launch**. No signed contracts, no MoUs, no LOIs, no paying customers, no live deployments, no real CHW usage.
- Founder had a research trip to Lesotho; conversations are underway with ministry officials.
- Hosted site: **meetluma.org** (Render, free tier, auto-deploy from `main` on push).
- Repo: **cgs2kyysjg-cell/luma** on GitHub.
- Co-founders: **Sebastian Buck** (CEO, Africa CDC background, HKS MPP McCloy Fellow) and **Vrinda Sood** (COO/GTM, ex-Unravel Carbon YC W22, ex-IFC Climate, ex-KPMG Singapore, HKS MPP).
- Current application: **South Park Commons** (hence the honesty rules below; also Y Combinator S26 application is drafted).

## Critical ground rules — do not violate without being asked

### 1. SPC/YC honesty mode

Nothing on meetluma.org may claim or imply any of these unless the user explicitly tells you they're now true:
- A live pilot, deployment, partnership, MoU, LOI, paid pilot, or paying customer.
- "Lesotho is live", "live network", "real CHWs are using it", "ACTIVE PILOT", "is live", "measured fact", "deployed".

Instead, use honest framing: "not yet deployed", "in discovery", "demo data", "simulated", "would", "aims to", "planned", "target". The `.demo-banner` component (styled in `public/assets/luma-fx.css`) is used on every data page to make this explicit.

### 2. No AI copy tells

Do NOT introduce:
- **Em-dashes** (`—`) or en-dashes (`–`) in prose. En-dashes are OK only in number ranges like `$1,500–$7,500/yr`. For sentence connectors, use a period, comma, colon, parens, or semicolon.
- AI vocabulary: *leverage, robust, unlock, harness, seamless, elevate, comprehensive, foster, pivotal, intricate, holistic, dynamic, utilize, streamline, empower, revolutionize, cutting-edge, ever-evolving, game-changer, bespoke, tapestry, delve, craft/crafted, transforms, enables*.
- AI phrases: *"it's not just X, it's Y", "in today's fast-paced world", "at the intersection of X and Y", "unlock the power of", "at its core", "simply put", "in essence", "here's why/how"*.
- Tricolons of short sentence fragments (e.g. `"Versioned. Authenticated. Rate-limited."`).
- Anaphora triples (e.g. `"Built for X. Built for Y. Built for Z."`).
- The pattern "Not X. Not Y. Z." for emphasis.

### 3. No AI visual tells

Do NOT add:
- Colored left-border stripes on content cards (research called this out as "as reliable as em-dashes").
- Count-up number animations (`data-count-target=...`).
- Fade-up-on-scroll animations (the `initFadeIn()` function in `luma-fx.js` is intentionally no-op'd — leave it that way).
- Perpetual pulsing green "LIVE" dots (one defensible exception exists on `/try` as WhatsApp product mimicry).
- Hover-tilt / 3D rotation on cards or the phone.
- Radial glow behind the hero / "glowing orb" aesthetic.
- Gradient text on headlines (`-webkit-background-clip: text`).
- Scrolling marquees.
- Arrow-after-text (`→`) on inline links or button text. Arrows are OK only for flow diagrams (`testing → diagnosis → ART`) and primary CTAs.
- Three-across feature-card grids (the homepage WHAT IS LUMA was intentionally restructured into an asymmetric prose+aside layout — do not revert).
- Default Lucide/Heroicons iconography, Inter/Geist/SF Pro fonts, or shadcn-style radius tokens.

The brand aesthetic is intentionally **Bloomberg-terminal editorial**: Helvetica Neue ALL-CAPS, cream (#EAE7DD) + forest green (#425442) + amber (#C68B3F), tight letter-spacing on headlines, numbered modules with eyebrow labels. That's a choice, not AI slop — leave it alone.

### 4. Independence framing (not "aid collapse")

Current narrative: *"Aid comes and goes. Capability stays."* / *"Whether or not aid comes back, ministries need this layer."* Do not revert to the earlier "USAID collapsed, INGOs are gone, we're what replaces it" framing — it's more fragile and less respectful. Current language emphasises that ministries want independence regardless of aid status.

### 5. The `/investors` page is intentionally unreachable

- The file is in `_archive/investors.html`, not `public/`.
- The `/investors` route in `server.js` is commented out.
- Middleware returns 404 on `/investors` and `/investors.html`.
- See `_archive/README.md` for how to revive (requires rewriting all claims as plans first).

## Tech stack

- **Backend:** Node.js (pinned to 22.x in `package.json` engines + `.nvmrc`), Express, SQLite via better-sqlite3.
- **AI:** Anthropic Claude for responses (via `@anthropic-ai/sdk`), OpenAI Whisper for voice transcription.
- **Messaging:** Twilio WhatsApp Business API.
- **RAG:** OpenAI `text-embedding-3-small` over `corpus/*.md` protocols (11 protocols: HIV, TB, MNCH, PrEP, PMTCT, HIV testing, family planning, immunization, SAM, STI, ART defaulter).
- **Front-end:** Hand-written HTML/CSS/JS in `public/`, no framework. Shared `assets/luma-fx.css` + `assets/luma-fx.js` for site-wide styling and small FX. No React, no Tailwind.
- **Deploy:** Render (free tier), auto-deploys from `main`. `render.yaml` is the source of truth. **No persistent disk** — the `data/` dir repopulates on each boot via `start:prod` which runs `scripts/seed-demo-data.js` + `scripts/seed-historical-data.js` before `node server.js`.

### Deploy quirks

- Node **must be pinned to 22.x**. Node 26 breaks better-sqlite3 11.x (V8 API changes).
- `npm run ingest` runs during build and requires `OPENAI_API_KEY` in Render env vars.
- Free tier sleeps after ~15 min of inactivity; first load after idle takes ~30s cold-start.
- When bumping shared `luma-fx.css` or `luma-fx.js`, bump the `?v=N` cache-bust query across all HTML files. Current version: check `grep -oE 'luma-fx\.css\?v=[0-9]+' public/index.html`.

## Twilio / WhatsApp integration status

- `src/twilio.js` is a real integration (not a stub): it reads `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_WHATSAPP_FROM`, instantiates the SDK, sends messages, and verifies inbound signatures.
- `server.js` exposes `POST /webhooks/twilio/whatsapp` with signature check, Whisper transcription of voice notes, RAG retrieval, Claude reply, and `sendWhatsApp()` back out.
- Local `.env` exists with the four Twilio/Anthropic/OpenAI/PUBLIC_BASE_URL keys (git-ignored). Render env vars need to be set the same way for the hosted site to serve inbound WhatsApp.
- Sandbox test: text `join <keyword>` to `+1 415 523 8886`, then any message. Prod needs a Twilio WhatsApp Business sender approval (1–2 weeks).
- If `USE_MOCK_APIS=true` is set, the whole chain mocks out — useful for local dev without keys.

## Repo layout

```
luma-prototype/
├── server.js                  # Express app
├── package.json               # engines.node = 22.x
├── .nvmrc                     # 22.11.0
├── render.yaml                # deploy config (no disk)
├── CLAUDE.md                  # this file
├── README.md
├── public/                    # static site (10 pages)
│   ├── index.html             # homepage (hero + WHAT IS LUMA + EXPLORE grid)
│   ├── why-now.html           # thesis page with aid-cut news ticker
│   ├── pharma.html            # commercial wedge pitch
│   ├── scale.html             # 26-week simulated dashboards
│   ├── global.html            # four-country Bayesian comparison
│   ├── insights.html          # ministry + public-health + pharma data views
│   ├── try.html               # live WhatsApp-style chatbot demo
│   ├── log.html               # audit log
│   ├── api-docs.html          # JSON API reference
│   ├── methodology.html       # Bayesian math writeup
│   └── assets/
│       ├── luma-fx.css        # shared styles incl. .demo-banner
│       ├── luma-fx.js         # shared JS (fade-in is no-op'd)
│       └── lesotho-districts.json
├── _archive/
│   ├── README.md              # how to revive
│   └── investors.html         # UNROUTED — do not restore to /public
├── src/                       # backend libraries
├── corpus/                    # 11 indexed ministry protocol markdown files
├── data/                      # ephemeral; reseeded on each boot
└── scripts/
    ├── seed-demo-data.js
    └── seed-historical-data.js
```

## Historical context — what's been done in prior sessions

Recent major passes (see `git log` for details):

1. **SPC honesty pass** — removed all pilot/MoU/LOI/live claims, labeled every data page as demo, hid `/investors`.
2. **De-AI round 1** — killed 198 em-dashes in prose, reframed tricolons and anaphora, softened hedges.
3. **De-AI round 2** — killed count-up animations, gradient-text wordmark, phone hover-tilt, section fade-up-on-scroll, hover-lift on cards, three-up WHAT IS LUMA grid.
4. **De-AI round 3** — killed colored left-border stripes on content, perpetual pulse dots, radial hero glow, scrolling marquee, inline-link arrows.
5. **Independence framing pass** — moved from "aid is gone, we replace" to "aid or no aid, capability stays".

The pitch deck (built by `build_variantB_v2.js` in the parent `YC/` folder, not this repo) is the companion artifact — its narrative matches the website's narrative.

## Communication style

The repo owner works best with:
- Tight, direct answers; no preamble, no apologies, no "Let me..."
- Specific file paths and line numbers over abstract descriptions
- Honest flagging of blockers rather than optimistic guesses

## Related files to read for deeper context

- `../ROADMAP.md` (in the parent `YC/` folder, if cloned alongside): the W26 roadmap written for Sebastian's YC prep
- `../build_variantB_v2.js`: the pitch deck builder (mirrors the website's narrative beats)
- `_archive/README.md`: why the investors page is unreachable

## What to do on a fresh session

1. Read this file.
2. `git log --oneline -20` to see recent commits.
3. `git status` to see any uncommitted work.
4. If asked to change copy or visuals, check the ground rules above before acting.
