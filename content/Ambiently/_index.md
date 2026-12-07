+++
title = "Ambiently"
type = "docdock"
weight = 80
+++

<p align="center">
  <img src="/wiki/images/ambiently-logo.png" alt="Ambiently Logo" width="120" />
</p>

# Ambiently (`dashboard.trinhism.com`) Documentation Hub

Welcome to the **Ambiently** documentation space. Ambiently is a modern, open-source, self-hosted smart-display and family command center Progressive Web App (PWA) under the Trinhism ecosystem, designed as a privacy-first alternative to commercial display services (**Skylight Calendar**, **Hearth Display**, **DAKboard**, **Mango Display**, and DIY dashboards like **Home Assistant**).

---

## 💡 What is Ambiently?

Hosted at [dashboard.trinhism.com](https://dashboard.trinhism.com) (and showcased in Trinhism Labs at [`/app/ambiently/`](https://trinhism.com/app/ambiently/)), Ambiently transforms idle tablets, vertical (`9:16`) wall monitors, Raspberry Pi displays, smart TVs, and desktop browsers into an interactive, zero-clutter family hub and personal dashboard. Its complete source code is licensed under **AGPLv3** at [github.com/Genghis1227/ambiently](https://github.com/Genghis1227/ambiently).

Unlike commercial wall displays that lock basic calendars, chores, or layouts behind monthly paywalls and go blank whenever Wi-Fi blips, Ambiently runs directly out of client-side IndexedDB storage (`Dexie.js`) with **0ms offline-first boot**, **13 local stores**, **11 unified `/api/*` proxies**, and full self-hosting parity via Docker and Raspberry Pi.

---

## ⚖️ How Ambiently Compares

| Capability | Ambiently (`v0.8.19`) | Commercial Displays (Skylight / Hearth / DAKboard / Mango) | Home Assistant |
| :--- | :--- | :--- | :--- |
| **Pricing & License** | **$0 / Open-Source (AGPLv3)** | $299–$699 hardware or ~$60–$96/yr subscriptions | $0 self-hosted (+ optional Nabu Casa) |
| **Hardware & Hosting** | Any browser, tablet, vertical `9:16` monitor, Pi kiosk, or Docker (`amd64`/`arm64`) | Proprietary wall screens or paid cloud tiers | Self-hosted server + any browser/tablet |
| **Offline Boot & Vault Privacy** | **0ms IndexedDB boot**, device-local `db.vault` secrets & local `ambiently-data.json` sync | Cloud-dependent rendering | Local LAN execution |
| **Freeform Corkboard & Kanban** | Up to 10 canvases (`360°` tilt, Bento/Pack/Split auto-layout, swipe, `Ctrl+Z` undo, Sticker Mode, Time-of-Day Scheduling, Per-Room Filtering) + multi-board **Kanban** | Fixed tabbed calendar or block layouts | Lovelace YAML/UI cards |
| **Family Chores & Meals** | Append-only audit ledger, point splits, skip/grace/vacation policies, Wishlist URL scraper, PIN lock, Trophy Case, 7-day Meal Planner & Cooking Mode (+ step timers) | Split across Plus/Pro plans or basic to-do lists | DIY community cards |
| **Smart Home, Feeds & Photos** | Home Lab probes, opt-in allowlisted HA controls, LAN Camera Snapshots, Now Playing Media, zero-key Weather (12h precip + NOAA/NWS alerts), AQI/UV/Sun/Moon, Markets, Sports, Daily Discovery & 7,500+ Google Photos / Plex / NAS frames | Varies widely by vendor tier and plan | Deep IoT/camera control (no built-in family suite) |

---

## 🌟 Why Use Ambiently? (Value Proposition)

*   ⚡ **0ms Offline-First Boot & 3-Tier Persistence**: Boots instantaneously from browser IndexedDB (`AmbientlyDB` v6 across **13 stores**), mirrors live snapshots to a local `ambiently-data.json` file via the Chromium File System Access API (ideal inside Dropbox, Google Drive, OneDrive, Nextcloud, or Synology Drive folders), and supports optional Supabase Realtime multi-device sync with incremental dirty-scope pushes.
*   📌 **Multi-Canvas Corkboard, True Portrait (`9:16`) & Smart Scheduling**: Run up to **10 independent boards** with 1-tap **Starter Blueprints**, freeform drag (`↘` resize, `↻` `360°` tilt), **Auto-Organize** (*Smart Bento Grid*, *Keep Sizes & Pack*, *Split Zones*), **20-step Layout Undo (`Ctrl+Z` / `Cmd+Z`)**, horizontal **Canvas Swiping**, **Move Widget to Canvas**, frameless **Sticker / No Outline Mode** across 20 widgets, **Time-of-Day Canvas Scheduling**, **Per-Room Display Filtering**, and an **Idle Photo / Canvas Screensaver**.
*   📋 **Multi-Board Project Board (Kanban) & Smart Notes**: Organize household projects, 3D print queues, and packing lists on 3-column (`To Do`, `In Progress`, `Done`) **Kanban boards** with adaptive width swimlanes and searchable auto-archiving, alongside **Text**, **Checklist**, and 8-aisle **🛒 Shopping List** sticky notes.
*   🏠 **Home Lab, Interactive Home Assistant, LAN Cameras & Now Playing**: Monitor NAS/self-hosted uptime, toggle allowlisted Home Assistant entities (`light`, `switch`, `fan`, `scene`, PIN-protected `lock`/`cover`/`alarm_control_panel`), view LAN camera snapshots behind `AMBIENTLY_ALLOW_PRIVATE_FEEDS=true`, and display live **Now Playing** artwork from Home Assistant `media_player.*` or Plex sessions—while keeping all HA tokens and Guest Wi-Fi QR passwords strictly inside device-local `db.vault`.
*   🏆 **Family Chores, Kitchen Multi-Timer, Meal Planner & Glanceable Feeds**: Run append-only household chore ledgers and Wishlist rewards protected by an optional **4- or 6-digit Parent PIN**, plan 7-day meals with Schema.org recipe scraping and Screen Wake-Lock **Cooking Mode** step timers, track **Open-Meteo 12h hourly precip + NOAA/NWS weather alerts**, **EPA AQI/Pollen/UV**, offline **Sun/Moon ephemeris**, **Markets & Watchlist**, **Live Sports**, **Daily Discovery**, **26 RSS feeds + Readability Reader**, **Check-In Rhythms**, **Chalkboard**, **Offline Soundscapes**, and **Multi-Source Photo Frames** (using privacy-preserving `POST` feed/album proxies and opt-in Cloudflare Turnstile).
*   🐳 **1-Command Docker & 🍓 Raspberry Pi Wall Kiosk**: Self-host the hardened (`read_only`, `cap_drop: [ALL]`, non-root, `512m` memory cap) ~55 MB multi-arch (`linux/amd64` + `linux/arm64`) container (`ghcr.io/genghis1227/ambiently:latest`) with all **11 `/api/*` proxies** and DNS-rebinding `AMBIENTLY_ALLOWED_HOSTS` protection, or automate a landscape/portrait Raspberry Pi 4/5 kiosk with `scripts/pi-kiosk-setup.sh`.

---

## 📚 Documentation Sections

*   🚀 **[Getting Started](/wiki/ambiently/getting-started/)**: Instant PWA & Starter Blueprints, `9:16` Portrait & Auto-Organize, Canvas Swiping & `Ctrl+Z` Layout Undo, Time-of-Day Scheduling, Per-Room Filtering, Idle Screensaver, **4- or 6-Digit PBKDF2 PIN Lock**, **Viewer vs. Editor Household Sharing**, opt-in Turnstile, Low-Power GPU Mode, and 3-tier backups.
*   🧠 **[Widgets, Kanban, Chores & Meal Planner](/wiki/ambiently/widgets-household/)**: Smart Sticky Notes, `POST`-proxied Photo Frames & Calendars (+ Synced Local Family Events), Markets, Sports, Daily Discovery, Home Lab / PIN-enforced Home Assistant / Now Playing, Kitchen Multi-Timer, AQI/Sun/Moon, Check-Ins, Guest Wi-Fi QR, Chalkboard, Soundscapes, Project Board (Kanban), Chore Engine, Meal Planner, and Mobile Companion.
*   🐳 **[Docker & Raspberry Pi Kiosk](/wiki/ambiently/docker-raspberry-pi/)**: Hardened multi-arch container deployment, `.env` reference (`AMBIENTLY_ALLOW_PRIVATE_FEEDS`, `AMBIENTLY_ALLOWED_HOSTS`, `AMBIENTLY_API_KEY`, `AMBIENTLY_TRUST_PROXY`, `AMBIENTLY_TRUSTED_PROXY_IPS`, `AMBIENTLY_FRAME_ANCESTORS`, `TURNSTILE_SITE_KEY`), DNS-rebinding home-network gating, `/config.js` runtime injection, and Pi landscape/portrait (`--rotate`) kiosk setup.
*   ⚙️ **[Architecture & Tech Stack](/wiki/ambiently/architecture-tech/)**: Local-first Dexie.js (`13` stores) & Supabase 19-table PKCE/RLS (`25 MB` quota) architecture, GPU-composited `translate3d` drag & lazy widget loading, all `11` `/api/*` Edge & Node 22 proxy endpoints (`POST` secret feeds, `addressGuard`, concurrency semaphore), and AGPLv3 attribution.

---

## ✉️ Support & Community
Have questions, feedback, or self-hosting tips? Contact us at **support [at] trinhism.com**, launch the hosted web app at [dashboard.trinhism.com](https://dashboard.trinhism.com), or inspect the source repository at [github.com/Genghis1227/ambiently](https://github.com/Genghis1227/ambiently).
