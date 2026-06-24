# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Scellia Connect is a peer-to-peer parcel delivery platform for the Congolese diaspora (Europe → Kinshasa corridor). The product is currently in pre-launch/waitlist phase targeting April 2026. Business model: €13/kg flat rate, with €11.50/kg going to the traveler who carries the parcel in their luggage.

## Architecture

This is a **zero-build static HTML site** — no package.json, no bundler, no framework. Every file is a self-contained HTML page with inline CSS and vanilla JavaScript. There is no compilation step.

### Page Map

| File | Route | Purpose |
|---|---|---|
| `index.html` | `/` | FR landing page — waitlist signup for senders (envoyeurs) |
| `index-en.html` | (no route, direct file) | EN mirror of the landing page |
| `voyageur.html` | (direct file) | FR page recruiting travelers (voyageurs) |
| `traveller.html` | (direct file) | EN mirror of the traveler page |
| `questionnaire.html` | `/questionnaire` or `/sondage` | 20-question price-validation survey (FR) |
| `dashboard.html` | `/dashboard` or `/admin` | Internal admin dashboard — waitlist KPIs and survey results |
| `email-confirmation-envoyeur.html` | — | Email template for sender signup confirmation |
| `email-confirmation-voyageur.html` | — | Email template for traveler signup confirmation |

Routes are defined in `vercel.json`. The EN pages (`index-en.html`, `traveller.html`) have no Vercel route — they are accessed by direct file URL.

### Supabase Backend

All dynamic data goes through Supabase (project ID: `fgmoqfkvhetxuxgmqhvm`). The anon key is embedded in each HTML file.

**Two database tables:**

- `waitlist` — columns: `id`, `created_at`, `email`, `type` (`envoyeur` | `voyageur`), `source` (`FR` | `EN`), `ville_depart`, `prenom`, `nom`
- `questionnaire_responses` — columns: `id`, `created_at`, `responses` (JSONB containing all 20 question answers)

**Two Supabase integration patterns coexist in this codebase:**

1. **Supabase JS SDK via CDN** — used in `index.html`, `index-en.html`, `questionnaire.html`. Loaded with `<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2">` and accessed via `window.supabase.createClient(...)`. The SDK init is wrapped in try/catch because the script is loaded async.

2. **Raw REST fetch** — used in `voyageur.html`, `traveller.html`, `dashboard.html`. Calls `SUPABASE_URL + '/rest/v1/waitlist'` directly with `apikey` and `Authorization: Bearer` headers. No SDK dependency.

The `dashboard.html` uses a **different (older) anon key** than the other pages. Both keys are valid but are distinct JWT tokens — do not mix them up when modifying files.

### Design System

CSS custom properties are defined in `:root` blocks within each HTML file (no shared stylesheet). All pages use the same token set:

- `--navy: #1B2A4A` — primary brand color, headings, backgrounds
- `--coral: #E8624A` — primary CTA, accents, traveler-focused elements
- `--orange: #F5943B` — secondary warm accent
- `--gold: #D4A843` — tertiary premium accent
- `--green: #22A559` — success states, confirmation, availability indicators
- `--cream: #FFF9F5` — warm off-white background

**Fonts:** `Plus Jakarta Sans` (Google Fonts) on all pages except `voyageur.html` and `traveller.html` which use `Inter`.

### Real-time Features

`index.html` and `index-en.html` subscribe to Supabase Realtime to update the waitlist count live:
```js
supabase.channel('waitlist-changes').on('postgres_changes', { event: 'INSERT', schema: 'public', table: 'waitlist' }, ...)
```

## Development

**Local preview** — any static HTTP server works:
```bash
python3 -m http.server 8080
# or
npx serve .
```

**Deploy** — push to the connected Git branch; Vercel auto-deploys. The production URL is `https://scellia-connect-1gln.vercel.app`.

There are no tests, linters, or build scripts.

## Key Conventions

- **FR/EN parity**: changes to sender-facing content in `index.html` should be mirrored in `index-en.html`. Same for `voyageur.html` ↔ `traveller.html`.
- **CSS is per-file**: there is no shared stylesheet. Color tokens and utility classes are duplicated across files by design.
- **Supabase anon key**: the key is intentionally public (anon/public role, Row Level Security controls access). Do not replace it with a service role key.
- **Dashboard pilot target**: hardcoded as `const PILOT_TARGET = 500` and `const PILOT_DATE = new Date('2026-04-01')` in `dashboard.html`.
- **Revenue split**: travelers earn 88% of the €13/kg rate (€11.50/kg); Scellia retains 12%.
