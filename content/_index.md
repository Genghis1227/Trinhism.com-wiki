+++
title = "Wiki Main Hub Page"
type = "docdock"
+++

# Trinhism Wiki Hub

Welcome to the central documentation hub for **Trinhism** software applications. This wiki contains comprehensive technical specifications, setup workflows, and operational guides designed to help you configure, integrate, and master your financial utilities, home games, lifestyle platforms, and smart-display applications.

Use the sidebar navigation or the quick links below to explore the documentation.

---

<p align="center">
  <img src="/wiki/images/quickcatch-logo.png" alt="QuickCatch Logo" width="100" />
</p>

## QuickCatch
**QuickCatch** is an automated Android companion application that bridges the gap between transaction swiping and budgeting. By listening to incoming push notifications and emails from major financial institutions, it parses transaction details locally and instantly updates your You Need A Budget (YNAB) ledger via the official YNAB API.

*   🚀 **[Getting Started](/wiki/quickcatch/getting-started/)**: Prerequisites, notification access configuration, and YNAB OAuth authorization steps.
*   ⚙️ **[Core Concepts & Integrations](/wiki/quickcatch/core-concepts/)**: The background sync workflow, Room DB design, and YNAB connectivity specifications.
*   🧠 **[Key Features & Settings](/wiki/quickcatch/features-settings/)**: Sanitizing payee names, setting up Venmo/Zelle filters, and background battery bypass optimization.
*   🔍 **[Troubleshooting & FAQ](/wiki/quickcatch/troubleshooting-faq/)**: Quick fixes for API authentication errors, missed notification alerts, and general FAQs.

---

<p align="center">
  <img src="/wiki/images/financewidget-logo.png" alt="FinanceWidget Logo" width="100" />
</p>

## FinanceWidget (`v1.1.1`)
**FinanceWidget** is a lightweight, borderless Windows desktop widget runtime built on `.NET 10` WPF and Microsoft Edge WebView2 (MIT License). By injecting a debounced `MutationObserver` cleanup script into a hardened shared WebView2 container, it strips away clutter and persistent watchlist buttons from Google Finance to render clean stock, ETF, index, and crypto charts right on your desktop.

*   🚀 **[Getting Started](/wiki/financewidget/getting-started/)**: WebView2 prerequisites, system tray controls, Popular Ticker Lookup, and the dedicated **Sign in to Google** window.
*   ⚙️ **[Core Concepts & Layouts](/wiki/financewidget/core-concepts/)**: Hardened WebView2 sandbox, `MutationObserver` DOM cleanup & watchlist stripping, After Hours scroll correction, and atomic persistence (`appsettings.json`).
*   🎨 **[Customization & Modules](/wiki/financewidget/customization-modules/)**: Borderless HUD mode (`Hide Title Bars`), theme-synced backgrounds, dedicated Google sign-in window, and in-app release notes / updates.
*   🔍 **[Troubleshooting & FAQ](/wiki/financewidget/troubleshooting-faq/)**: Recovery steps for frozen widgets, invalid ticker formats, hidden title bars, and startup launch setup.

---

## 401(k) Optimizer
**401(k) Optimizer** is a high-precision, client-side financial calibration engine designed to help employees max out their annual IRS elective deferral limits without forfeiting per-paycheck company match under non-true-up employer plans.

*   🚀 **[Getting Started](/wiki/401k/getting-started/)**: Parameter setup, IRS federal limits, SECURE 2.0 catch-ups, and running calibrations.
*   ⚙️ **[Core Mathematical Concepts](/wiki/401k/core-concepts/)**: Match forfeiture mechanics, the 4-Phase Strategy, and zero-shortfall whole-integer step-up math.
*   🧠 **[Features & Strategy Options](/wiki/401k/features-strategies/)**: Option 1 Match Protector vs Option 2 Exact Decimal Glide, Custom Pace benchmarks, and JSON export/import.
*   🔍 **[Troubleshooting & FAQ](/wiki/401k/troubleshooting-faq/)**: Handling mid-year raises, bonus timing windows, true-up rules, and data privacy.

---

## 💰 Bonus Calculator
**Bonus & 401(k) Take-Home Calculator** (`/app/bonus/`) is a 100% client-side financial modeling app built to project exact net bonus cash, payroll tax withholdings, Traditional and Roth 401(k) deferrals, and corporate matching before payout day.

*   🚀 **[Getting Started](/wiki/bonus/getting-started/)**: Configuring the 6 core salary/modifier/401(k) fields, expanding Tax & Match assumptions, and acting on Unclaimed Match alerts.
*   ⚙️ **[Payroll Waterfall & Tax Math](/wiki/bonus/core-concepts/)**: Formulas for Eligible Bonus Salary, two-tier `22%` / `37% > $1M` Federal + State withholding, FICA (`6.2%` SS / `1.45%` Medicare, 2026 cap notes) on gross bonus, high Traditional 401(k) FICA clamping, and Roth clamping.
*   🧠 **[Features, Matrix & FAQ](/wiki/bonus/features-workflows/)**: Interactive `0%–25%` 401(k) Comparison Matrix, hover formula popovers, `Show Math` inline mode, JSON scenario backups, and pairing with the 401(k) Optimizer.

---

## 🃏 Poker Tournament Director
**Poker Tournament Director** (`/app/poker/tournament/`) is a 100% client-side home game dashboard for managing buy-ins, rebuys, add-ons, real-time prize pools, custom blind schedules with Web Audio / text-to-speech announcements, and full-screen TV Theater Mode.

*   🚀 **[Getting Started](/wiki/pokertournament/getting-started/)**: Launching the dashboard, setting up player rosters and chip stacks, and starting the tournament clock.
*   🧠 **[Features & Capabilities](/wiki/pokertournament/features/)**: Dynamic blind timers, automated audio warnings, payout balancing, Theater Mode casting, and portable JSON configs.

---

## 💵 Cash Game Bank Engine
**Cash Game Bank Engine** (`/app/poker/cash/`) is a client-side zero-cash-upfront IOU ledger and settlement calculator for home cash games—tracking buy-ins, reloads, real-time table audits, and peer-to-peer or host-centric clearing with Venmo and PayPal QR links.

*   🚀 **[Getting Started](/wiki/pokercash/getting-started/)**: Managing player pools, recording buy-ins and cash-outs, and computing end-of-night payouts.
*   🧠 **[Features & Capabilities](/wiki/pokercash/features/)**: IOU credit ledger, optimal settlement routing, pre-filled Venmo/PayPal links & QRs, and chip value matrices.

---

<p align="center">
  <img src="/wiki/images/curatedlists-logo.png" alt="CuratedLists Logo" width="100" />
</p>

## CuratedLists
**CuratedLists** is an opinionated, high-performance web platform designed for connoisseurs to methodically evaluate, rank, and archive artisanal items—from specialty coffee and single-malt whiskies to craft hot sauces, wines, and EDC gear.

*   🚀 **[Getting Started](/wiki/curatedlists/getting-started/)**: Account setup, vanity handles (`@username`), choosing roster archetypes (Curated Showcases vs Ranked Tier Boards), and item ingestion.
*   🧠 **[Features & Sensory Capabilities](/wiki/curatedlists/features-rosters/)**: Sensory spider radar geometry, collaborative blind tasting rooms (weighted consensus & guest seats), community commons, barcode scanner, and IPv4/IPv6 SSRF-guarded URL scrapers.
*   ⚙️ **[Architecture & Technology Stack](/wiki/curatedlists/architecture-tech/)**: Next.js 16 App Router, React 19, **Cloudflare Workers via `vinext`** (`src/proxy.ts`), Supabase PostgreSQL with RLS & private-profile gating, Upstash Redis caching, and Tailwind CSS 4 dual themes.

---

## 🎮 Trivia Arena
**Trivia Arena** is a broadcast-grade, self-contained Trivia Gameshow Arena for living-room TV casting, corporate events, and competitive game nights. Live questions are generated automatically via hardened Trinhism Cloud AI powered by **Google Gemini** (no API key required) with strict schema validation, answer matching, and deck deduplication, backed by an extensive **300+ question verified offline deck** and enforced Jeopardy negative scoring in Grid Board mode.

*   🚀 **[Getting Started](/wiki/triviaarena/getting-started/)**: Setup walkthrough, configuring 2–6 team rosters, selecting board modes (Jeopardy Grid vs Gauntlet), and calibrating match duration.
*   🧠 **[Gameplay Mechanics & Host Guide](/wiki/triviaarena/gameplay-mechanics/)**: Hot Seat Turn Spotlights, enforced `+pts / -pts` Jeopardy scoring, the 50% steal window (`S` pass), streaks, synthesized Web Audio FX, and hotkeys.
*   🤖 **[AI Integration & Architecture](/wiki/triviaarena/ai-providers/)**: How `/api/trivia` automatically powers Gemini out of the box, the 300+ question offline deck, and optional BYOK key setup (Groq, OpenAI, Ollama).

---

<p align="center">
  <img src="/wiki/images/where-to-eat-logo.png" alt="Where to Eat Logo" width="100" />
</p>

## Where to Eat (`eat.trinhism.com`)
**Where to Eat** (`v0.2.3`) is a mobile-first Progressive Web App (PWA) food roulette designed to cure dining indecision. Powered by Google Places (New) API with a zero-cost Pro-tier field masking architecture, 18 cuisine categories, persistent **No Fast Food** filtering, **Starred Places** with **20-pin Google Maps Shortlist export**, shake detection, and 1-tap navigation deep links.

*   🚀 **[Getting Started](/wiki/wheretoeat/getting-started/)**: PWA home screen/Dock installation, GPS vs manual locations, `5/10/15 mi` radius, 18 cuisine filters, `No Fast Food`, Starred Places, and URL deep links.
*   🧠 **[Features & Roulette Mechanics](/wiki/wheretoeat/features-mechanics/)**: Slot-reel candidate cycling & 30-min cache, Starred Places `.csv`/`.md` & Maps Shortlist exports, Fine Dining combos, accelerometer shake, accessibility, and deep links.
*   ⚙️ **[Architecture & Google Places API](/wiki/wheretoeat/architecture-api/)**: Zero-cost Pro-tier field masking, Service Worker query-stripped offline caching, `_headers` security policies, and `npm test` CI SKU guardrails.

---

<p align="center">
  <img src="/wiki/images/ambiently-logo.png" alt="Ambiently Logo" width="100" />
</p>

## Ambiently (`dashboard.trinhism.com`)
**Ambiently** (`v0.8.19`) is an open-source (AGPLv3), self-hosted, offline-first smart display and family command center PWA built as a privacy-first alternative to commercial wall displays. Combine multi-canvas freeform corkboards (with True `9:16` Portrait layouts, Canvas Swipes, `Ctrl+Z` Layout Undo, Time-of-Day Scheduling, Per-Room Filtering, Idle Photo/Canvas Screensavers, and **4- or 6-Digit Parent PIN**), **Multi-Board Kanban**, **Home Lab / Home Assistant / Now Playing**, smart sticky notes, multi-iCal + Local Family Events calendars, family chores & rewards, 7-day meal planning, Kitchen Multi-Timers, Markets/Sports, and multi-source photo frames across tablets, hardened Docker servers, and Raspberry Pi kiosks.

*   🚀 **[Getting Started](/wiki/ambiently/getting-started/)**: PWA installation & Starter Blueprints, `9:16` Portrait mode, Canvas Swipes & Scheduling, Per-Room Filtering, Idle Screensaver, **4/6-Digit PBKDF2 PIN Lock**, `Viewer`/`Editor` sharing, opt-in Turnstile, OLED Night Mode, and 3-tier persistence.
*   🧠 **[Widgets, Kanban, Chores & Meals](/wiki/ambiently/widgets-household/)**: Smart notes, `POST`-proxied Photo Frames & Calendars (+ Family Events), Weather (`12h` precip + NOAA/NWS alerts), AQI/Sun/Moon, Markets, Sports, Daily Discovery, Home Lab & PIN-enforced HA, Now Playing, Kitchen Multi-Timer, Check-Ins, Guest Wi-Fi QR, Chalkboard, Soundscapes, Project Board (Kanban), Chore Engine, Meal Planner, and Mobile Companion.
*   🐳 **[Docker & Raspberry Pi Kiosk](/wiki/ambiently/docker-raspberry-pi/)**: Self-hosting the hardened read-only ~55 MB multi-arch (`amd64`/`arm64`) container (`AMBIENTLY_ALLOW_PRIVATE_FEEDS`, `AMBIENTLY_ALLOWED_HOSTS`, `AMBIENTLY_API_KEY`, `AMBIENTLY_TRUST_PROXY`, `AMBIENTLY_FRAME_ANCESTORS`, `TURNSTILE_SITE_KEY`) with DNS-rebinding LAN gating and rotated portrait Pi kiosks.
*   ⚙️ **[Architecture & Tech Stack](/wiki/ambiently/architecture-tech/)**: Local-first Dexie.js (`13` stores), Supabase 19-table PKCE/RLS (`25 MB` quota) with incremental sync, GPU `translate3d` drag, `11` unified `/api/*` proxies (`POST` secret feeds, concurrency semaphore), and `addressGuard` SSRF protection.

---

## ✉️ Support & Inquiries
For technical support, reporting bug behaviors, or requesting feature whitelists, please reach out to the appropriate contact:
*   **QuickCatch Inquiries**: contact **quickcatch [at] trinhism.com** or join the [QuickCatch Google Group](https://groups.google.com/g/quickcatch) for discussions and support.
*   **General Support & Inquiries**: **support [at] trinhism.com**
