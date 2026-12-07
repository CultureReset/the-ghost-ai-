# the-ghost-ai-

**What it is:** the landing page for **Ghost AI**, "Your Private AI You Can Call or Text", dated January 24, 2026. It is one static HTML page with a hero video, two explainer images and a waitlist form.

**What it does:** it pitches a private AI that you reach by phone call or text, priced at $20/month for about 10,000 tokens. You choose ChatGPT (the default), Grok, Gemini or Perplexity. The waitlist form posts to an external backend that is not in this repo.

**Status:** placeholder or abandoned marketing page. `main` is the single January commit plus two README commits from 2026-11-11. The product it describes is not implemented here. A much larger, unmerged prototype of the later Ghost OS / A NEXT GENT idea sits on the branch `claude/redhat-model-hardware-sales-iejnvo` (see below).

## Where it fits

This was the first public page for the "Ghost" idea: an AI you reach through a phone number. That idea later became the Ghost box and A NEXT GENT, where a customer-owned box has its own phone and SIM. The page shares the Ghost OS theme with `ghost-concierge`. The waitlist backend is probably the `ghost-ai` repo, hosted on Railway. That was not verified.

## How it works

- `index.html` (about 500 lines, roughly 29 KB) is the whole site: nav, hero, problem and solution, "Choose your AI" cards, a 4-step "Dead simple" section, use cases, pricing, FAQ and a waitlist modal.
- The inline script does three things:
  - It saves the chosen AI provider card in `localStorage` (`selectedAI`) and pre-fills the form.
  - It opens and closes the modal.
  - It submits `#waitlistForm` with `fetch` to `https://ghost-ai-production.up.railway.app/api/waitlist/form`. The fields are name, phone, email, AI preference and SMS consent. Whether that endpoint is still live is unknown.
- Provider logos are loaded from third-party URLs (x.ai, Wikimedia, uxwing, gstatic). A contact link uses an `sms:` URI with a hard-coded phone number.

## What's inside

| File | What it is |
|---|---|
| `index.html` | The landing page: HTML, inline CSS and JS |
| `hero-video.mp4` | Hero video (most of the repo's ~14 MB) |
| `how-ghost-os-works.png`, `ghost-os-feature.png` | Explainer images |
| `favicon.svg` | Icon |
| `README.md` | This file |

### Branches

| Branch | What it holds |
|---|---|
| `claude/redhat-model-hardware-sales-iejnvo` (2026-09-13, 22 commits, about 149 files and 28k lines, **not merged**) | A full prototype of the box. It has `ghost/`, a CLI that records an app flow on a real Android phone over adb through the accessibility tree and replays it as a YAML flow with fingerprint and verify steps. Other folders: `contracts/` (capability, action and VAPP JSON schemas with a validator); `schema/` (SQLite migrations for the entity graph); `appliance/` (a bootable OS image built with a Containerfile, podman quadlets and greenboot health checks); `node/api.py`; `executor/` (android, browser and mock drivers, app maps, evidence screenshots); `ingest/` (vendor-email parsing into bookings and leads); `resolve/` (source ranking into canonical data); `fleet/` (heartbeat); `admin/` (console, with a demo seed); `interface/` (box shell UI); `sdk/`. Docs include `FOUNDATION.md`, `FOUNDATION-STATUS.md` (which states plainly which tables have real writers), a 226-repo catalog (`REPO-LIST.md`), "The Whole Project" in 21 chapters, and nine sell sheets as HTML, PDF and Word in `documents/` |
| `claude/repo-code-analysis-y4n1k7` (2026-09-30) | README-only rewrite: a verified description with a mermaid "where it fits" diagram |
| `claude/linux-build-cleanup-dfpu0e` (2026-09-15) | README-only rewrite: "a static landing page, not a working product" |

## Run / deploy

```bash
python3 -m http.server     # or just open index.html
```

There is no build step, package manifest or env var. The waitlist submission works only if the external Railway backend responds. No deploy config is included.

## Last month

- **2026-11-11:** two commits, both "docs: add a clear README of what this repo is and how it works". The code has not changed since 2026-01-24.

## Gaps and risks

- **No product is behind the page.** The pricing ("patent pending" privacy promise, $20/month) and the waitlist rely on a backend that is not in this repo. Its status is unverified.
- **Hard-coded external dependencies:** the Railway backend URL and the third-party logo URLs.
- **The real engineering work is stranded** on the unmerged `claude/redhat-model-hardware-sales-iejnvo` branch. It overlaps with the later Ghost / A NEXT GENT repos (`ghost`, `nextgent-flows`, `node-door`, the approval spine). Decide whether to move it into the right repo or archive it.
- **Personal data:** `index.html` contains a hard-coded contact phone number in an `sms:` link. The prototype branch's `admin/seed-demo.py` contains demo phone numbers. No API keys or tokens were found.
