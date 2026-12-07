+++
title = "Widgets, Kanban, Chores & Meals"
weight = 20
+++

# Widgets, Kanban, Sticky Notes, Chores & Meal Planner

Ambiently organizes all wall tiles inside a searchable **4-Category Widget Catalog** (*Household & Planning*, *Time & Weather*, *Media & Ambient*, and *Text & Feeds*) showing live **`On board`** counts and automatic inheritance of your household weather coordinates and `.ics` calendar feeds.

---

## 1. Smart Sticky Notes, Checklists & Shopping Lists

Each canvas owns isolated sticky notes by default, or you can share reminders across every board with **📌 Pin to All Canvases**:

*   **3 Note Formats**: **Text Note** (freeform memo), **Checklist** (interactive strikethrough rows), and **🛒 Shopping List** (auto-grouped across 8 grocery aisles: *Produce*, *Meat & Seafood*, *Dairy & Eggs*, *Bakery & Bread*, *Pantry & Dry Goods*, *Frozen*, *Household*, and *Other*, with inline `+ Add grocery item...` and 1-tap `Clear (X)`).
*   **Visual Styling & Inline Editing**: Double-click (or `✏️`) to customize **6 pastel colors**, **4 font scales (`S` / `M` / `L` / `XL`)**, custom text colors, resize handles (`8%` tags up to `100%` posters), board assignment, and expiration timers.
*   **Smart Close (`✕`), Pinning & Trash**: When a **Sticky Notes Tile** is on the canvas, clicking `✕` unpins the note while keeping it in the tile (with **`📌 Pin to Board`** collision-avoidance and a 2.5s pop-out ring); when no Sticky Notes Tile is present, clicking `✕` archives the note directly to **Trash & Recovery**.
*   **Expirations & Smart Duplication**: Set **Permanent**, **24 Hours**, **3 Days**, or a **Custom Date/Time** (amber border within 12h of expiry), or duplicate timed notes with quick **`+1d`, `+1w`, `Same`, `Edit`** time-shift buttons.

---

## 2. Multi-Source Ambient Photo Frame & Animated Media

Presentation styles and library connections stay neatly inside **Tile Configuration (`⚙️`)** so the frame remains clutter-free on your wall:

*   **4 Visual Display Styles**: **Ken Burns** (smooth pan-and-zoom crossfades), **Mosaic / Collage Grid** (4-quadrant view), **Scattered Polaroids** (configurable density `6`–`32` / *Fill* and *Random* vs. *Uniform* sizing), and **Scrolling Filmstrip**.
*   **5 Photo Sources (`POST` Privacy Proxies)**:
    *   **Google Photos Shared Albums** (`photos.app.goo.gl` / `photos.google.com/share`): Deep `/api/gphotos` `snAcKc` RPC pagination via **`POST` JSON bodies** (keeping shared album links out of GET query strings and server access logs), benchmarked on libraries with **7,500+ photos**.
    *   **Google Drive Shared Folders** (`drive.google.com/drive/folders/...`): Streams high-res (`=w1920-h1080`) images via `/api/gdrive` **`POST` JSON bodies**.
    *   **Local PC & NAS Multi-Folder Stacking**: Chromium File System Access API with 8-level recursive folder scanning (capped at **1,500 photos per frame** for smooth kiosk memory).
    *   **Plex Media Server**: 1-scan QR code / 4-digit PIN pairing (`app.plex.tv/auth`) to auto-discover your Plex server and photo libraries, transmitting `X-Plex-Token` cleanly in request headers rather than query strings.
    *   **128 Curated Photography Presets**: 8 themed offline-cached collections (*National Parks*, *Coasts & Oceans*, *Deep Woods*, *NASA Cosmos*, *Classic Art*, *Urban Nights*, *Cozy Cabin*, *Zen Minimalism*).
*   **Shared vs. Tile-Specific Scope & Auto-Rescan**: Toggle between the **Shared Board Library** or **This Tile Only** (`useCommonSource: false`), with automatic **Daily (24h)** / **Weekly (7d)** background rescans and 15-minute cooldown-protected **Rescan Now**.
*   **Animated GIFs, Stickers & Picture Tiles (`ImageWidget`)**: Pin frameless GIPHY animations, transparent stickers, or local device uploads (`vault://local-media:*`, exported in `.json` backups) with full `360°` tilt—streaming opaque GIFs as hardware-accelerated muted MP4 loops and transparent stickers as animated `.webp`.

---

## 3. Time, Weather, Calendars & Live Data Feeds

*   **Unified Clock & Time (In-Place Mode Switching)**: Switch seamlessly inside **Tile Settings (`⚙️`)** between **Clock + Weather**, **Clock Only**, and **World Cities** (`Digital`, `Minimalist`, and `Analog Dial` faces, universal seconds toggle, single-city or multi-city IANA timezone board with day/night icons and hour offsets).
*   **Zero-Key Weather, 12h Hourly Precip & NOAA/NWS Alerts**: Powered by **Open-Meteo** with 1-click city geocoding, `°F`/`°C`, **5-Day | Hourly** strip toggle showing the next **12 hours** (`precipProb%` precipitation badges + peak 6h precip pill on Clock+Weather), and clickable **NOAA/NWS Severe Weather Alerts** (`api.weather.gov` for US locations).
*   **Air Quality (AQI), Pollen & UV Index**: Open-Meteo US EPA AQI, Tree/Grass/Weed pollen (with `PM2.5` / `PM10` / `O₃` particulate fallback), and daytime UV index strip (`9a`, `12p`, `3p`, `6p`).
*   **Sun Arc, Golden Hour & Moon Phase**: **100% offline NOAA ephemeris math** rendering a horizon sun arc, *Sunrise*, *Solar Noon*, *Sunset*, *Golden Hour* windows, daylight gain/loss delta vs. yesterday, and an SVG lunar phase disc.
*   **Multi-Source Calendar & Synced Family Events**: Toggle **Agenda**, **3-Day**, **Weekly**, and **Monthly** (Card or 24h Timeline) views. Filter with **1-tap header chips** across `.ics`/`webcal://` sources (`/api/ical` fetched via **`POST` JSON bodies** so secret iCal links never leak in URL query logs), **Planned Meals**, **Family Events**, and tagged **Household Members**, or click **`+ Event`** (or any date cell) to add up to `250` synced local Family Events.
*   **Markets & Watchlist (`/api/finance`)**: Zero-key live stocks, ETFs, market indices (`^GSPC`, `^DJI`, `^IXIC`), and crypto (`BTC-USD`, `ETH-USD`) with SVG sparklines, market session badges, `1D`/`5D`/`1M` ranges, adaptive **Watchlist / Grid / Ticker Strip** layouts, and ticker search autocomplete.
*   **Live Sports Scoreboard (`/api/sports`)**: Zero-key live scores, periods/clocks, down/situation details, TV channels, records, and schedules across **NFL, NBA, MLB, NHL, MLS, EPL, NCAA Football, and NCAA Basketball**, with favorite team pinning and *Favorites Only* filtering.
*   **Daily Discovery (`/api/discovery`)**: Tap-to-reveal **Trivia & Riddles**, daily **Word of the Day**, and Wikimedia **"On This Day"** history milestones backed by an offline monthly pack.
*   **RSS News & Kiosk Article Reader (`/api/rss`, `/api/reader`, `/api/web-proxy`)**: Choose from **26 curated feeds** across 6 categories or custom RSS/Atom URLs. Headlines open inside the DOMPurify-sanitized **Mozilla Readability Article Reader** with 1-click **Web Preview** fallback and **Open on Phone (QR)** handoff so kiosks never get stuck outside fullscreen mode.

---

## 4. Home Lab, Interactive Home Assistant & Now Playing

*   **Home Lab Uptime, Home Assistant Glance & LAN Cameras (`/api/homelab`)**:
    *   1-click service presets (*Plex*, *NAS*, *Pi-hole*, *Immich*, *Uptime Kuma*, *Jellyfin*, *Proxmox*, *Home Assistant UI*) displaying `Up`/`Slow`/`Down` badges and response latency (`ms`).
    *   Display **Home Assistant** entity states (`/api/states/<entity_id>`) alongside **opt-in tap controls** restricted strictly to allowlisted domains (`light`, `switch`, `fan`, `input_boolean`, `scene`, `script`, `button`, `lock`, `cover`, `alarm_control_panel`, `media_player`), where **Parent PIN protection** (4- or 6-digit) is **always enforced** on sensitive entities (`lock.*`, `cover.*`, `alarm_control_panel.*`) regardless of synced flags.
    *   Embed **LAN Camera Snapshot** tiles (`/api/camera_proxy/camera.*` or LAN raster URLs) when `AMBIENTLY_ALLOW_PRIVATE_FEEDS=true` is enabled on self-hosted Docker/Pi deployments.
    *   All Home Assistant Long-Lived Access Tokens stay strictly inside **device-local `db.vault`** (`homelab-cred:*`), bound to origin and never uploaded to Cloud Sync.
*   **Now Playing Media**: Displays live album/show artwork, metadata, smooth local progress bars, and optional **Parent PIN**–gated playback controls (`Play`/`Pause`, `Next`, `Previous`, `Mute`) backed by **Home Assistant `media_player.*`** entities or **Plex Active Sessions** (with per-room player filtering).

---

## 5. Kitchen Multi-Timer, Check-Ins, Wi-Fi QR, Chalkboard & Soundscapes

*   **Kitchen Multi-Timer**: Run up to **6 named wall-clock timers** with presets (*Steep Tea*, *Soft Eggs*, *Pasta*, *Rice*, *Oven Bake*, *Roast*), `-1m`/`+1m`/edit controls, a **loud repeating cross-tab Web Audio alarm that rings until dismissed**, and bidirectional sync with Cooking Mode step timers.
*   **Family Chalkboard & Doodle Pad**: Touch/stylus-smoothed **Chalk**, **Ink**, and **Eraser** canvas (8 colors, 3 stroke sizes, Undo, 2-tap Clear, *Slate* / *Cork* / *Whiteboard* / *Sticker* surfaces) syncing compact vector strokes seamlessly from Mobile Companion to the wall.
*   **Offline Ambient Soundscape Mixer**: 100% offline 5-channel procedural Web Audio mixer (**Rain**, **Fireplace**, **Brown Noise**, **Ocean**, **Forest Wind**), presets (*Cozy Hearth*, *Rainy Study*, etc.), Sleep Timer (`15m`–`90m`), and automatic fade-out when Night Mode begins.
*   **"Did Someone Already…?" Check-In & Home Rhythms**: Shared `db.routines` trackers across `daily`, `am_pm`, `weekly`, `alternating_week`, and `every_n_days` cadences with 1-tap avatar stamps and conflict-free multi-device history/undo sync.
*   **Guest Wi-Fi QR & House-Sitter Card**: Scannable iOS/Android `WIFI:` QR card with masked password auto-rehide, paired with toggleable **House-Sitter Mode** (address, emergency contacts, sitter notes). Wi-Fi SSID and password are stored exclusively in device-local `db.vault` and stripped from Cloud Sync.
*   **Family Decision Wheel & Quick Poll**: Interactive radial prize wheel and household avatar poll with tie-breaker spins, optional elimination, and 1-click imports from your Meal Planner Recipe Book or family profiles.

---

## 6. Multi-Board Project Board (Kanban) Engine

Strictly decoupled from Chore points and free of PIN gates so anyone can manage home projects, 3D print queues, or packing templates:

*   **Classic 3-Column Flow (`To Do`, `In Progress`, `Done`)**: Inline `+ Add card` creation, desaturated Calm Science category tags, multi-assignee avatars, and checklist progress (`☑ X/Y`).
*   **Independent Per-Widget Board Selection**: Share a global pool of boards (`useKanbanStore`) across canvases while letting each widget pick its own active board and column.
*   **Adaptive Resizing & Drag-to-Edge**: Compact tiles step between columns cleanly (`←` / `→`) and support unified pointer/touch **Drag-to-Edge** (~350ms column flip); dragging a tile wider automatically reveals **all 3 side-by-side swimlanes** right on the canvas, or click **Maximize** to persist a full-screen 3-column board.
*   **Auto-Archive & Archive Drawer**: Stamps `completedAt` on `Done`, supports per-board `autoArchiveDays` (`Off`, `1`, `3`, `7`, `14`, `30` days), and provides a searchable per-board **Archive Drawer** with 1-tap restore.

---

## 7. Family Chore & Reward Engine

Run from a compact Bento tile or expand to the 3-column **Full-Screen Chore & Reward Hub** (persisted on desktop canvas or opened as a temporary overlay when PIN-locked):

*   **7 Cadences**: *Daily*, *Weekdays*, *Weekends*, *Weekly — Any Day (1× / Week)* (tracks the original scheduled week even across late parent approvals), *Weekly (Specific Days)*, *Interval (Every N Days)*, and *One-Off Bounty*.
*   **Multi-Member Assignment, Parent Auto-Approve & Point Splits**: Duplicate chores with `Copy`, split shared tasks via whole-number sliders, and auto-approve parent-only completions.
*   **Skip, 24h Grace & Vacation Mode**: Tap **Skip** on non-applicable days (`Skipped • 0 pts`, undoable until midnight); unfinished tasks roll over 24h with configurable policies (`100%`, `50%`, `0%`, or custom %) before expiring automatically; freeze all penalties during **Vacation Mode**.
*   **Immutable Audit Ledger, Pending Claims & Trophy Case**: Balances derive strictly from an append-only ledger. Kids propose Wishlist items via `/api/metadata`, claiming an unlocked reward places a **pending point hold** to prevent double-spending (with self-service **Cancel Claim** before Parent PIN fulfillment), and fulfilled prizes move permanently into the **Trophy Case**.

---

## 8. Family Meal Planner, Recipe Scraper & Cooking Mode

*   **Scopes & 1-Tap Cook Assignment**: View **Today**, **Tomorrow**, **3-Day**, or **Full Week (7-Day)** schedules across *Breakfast*, *Lunch*, and *Dinner*, jump via the **Month Calendar Popover**, assign cooks from the **Household Profile Strip**, and rely on automatic 21-day pruning of past calendar slots (while keeping your **Recipe Book** intact).
*   **Quick Autocomplete & Schema.org Scraper**: Schedule recent meal pills in 1 tap or scrape recipe blogs via `/api/metadata` for ingredients, step-by-step directions, servings, prep/cook times, and photos.
*   **Hands-Free Cooking Mode**: Interactive ingredient checkboxes, active step highlighting, **Screen Wake Lock**, and auto-detected 1-tap **`Start <duration> Timer` step chips** synced live with your canvas Kitchen Multi-Timer.
*   **Smart Grocery Aggregator**: Normalizes and sums quantities across your chosen date window, groups by aisle, copies to **Google Keep**, or pushes straight to a **`🛒 Shopping List`** sticky note.

---

## 9. Mobile Companion Mode (`< 768px`)

On smartphones (`< 768px`), Ambiently serves a responsive vertical feed (`100dvh` momentum touch scrolling) with:
*   Live preview cards for every widget on the active board.
*   Persistent filter pills (**`All Tiles` | `Widgets` | `Notes & Tasks`**), remote board tab switching, inline note/checklist/chalkboard editing, `+ Add Tile`, **Trash & Recovery**, **PIN Lock** parity, and independent **`▲` / `▼` mobile ordering** (`mobileOrder`) that never alters your wall display layout.
