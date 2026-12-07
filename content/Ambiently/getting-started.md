+++
title = "Getting Started"
weight = 10
+++

# Getting Started with Ambiently

This guide covers launching Ambiently as an instant Progressive Web App (PWA), choosing starter blueprints and portrait layouts, navigating via swipes and schedules, configuring household profiles and kiosk security, and setting up reliable local or cloud backups.

---

## 1. Launching or Installing Ambiently

Choose whichever setup model fits your hardware:

### Option A: Instant Web PWA (Zero Setup)
1. Open **[https://dashboard.trinhism.com](https://dashboard.trinhism.com)** on an iPad, Android tablet, Fire HD, vertical wall monitor, smart display, or desktop browser.
2. Select **Install App** or **Add to Home Screen** in your browser menu.
3. Ambiently launches in fullscreen kiosk mode and boots in `0ms` directly from browser storage (`IndexedDB`)—even if home Wi-Fi temporarily drops.

### Option B: Self-Hosted Docker or Raspberry Pi Kiosk
Prefer hosting everything on your home server, Synology/Unraid NAS, or a wall-mounted Raspberry Pi 4/5?
* Pull `ghcr.io/genghis1227/ambiently:latest` (`linux/amd64` and `linux/arm64`) or run `scripts/pi-kiosk-setup.sh`.
* Follow the full setup manual in **[Docker & Raspberry Pi Kiosk](/wiki/ambiently/docker-raspberry-pi/)**.

---

## 2. Navigating, Scheduling & Customizing Your Canvases

Every board in Ambiently operates as a freeform interactive corkboard where Live Widgets and Sticky Notes share normalized coordinates (`xRatio`, `yRatio`, `wRatio`, `hRatio`).

### Starter Canvas Blueprints & Multi-Board Dock
*   **Up to 10 Independent Canvases**: Create boards via `+` in the Navigation Dock or Settings with **29 Lucide icons**, `▲`/`▼` tab reordering, and a **Default Home Board** badge.
*   **1-Tap Starter Blueprints**: Launch either a **Blank Canvas** or a pre-arranged blueprint—**Family Command**, **Kitchen & Meals**, or **Ambient Photo Gallery** (also shown directly on empty canvases across Desktop and Mobile Companion)—automatically inheriting your household Weather location and Calendar `.ics` feeds.
*   **4-Edge Dock Placement & Shortcuts**: Anchor the glassmorphic Navigation Dock to the **Left, Right, Top, or Bottom** edge of your display. Press **`1`–`9`** or **`0`** to jump directly to Canvases 1–10, and **`\`** (Backslash) to hide or show the toolbar.
*   **Compact Horizontal Pop-Out Panels**:
    *   **`+` Add Menu**: Create a **New Sticky Note**, **Add Widget Tile**, or **Create New Canvas**.
    *   **Auto-Organize (`Wand2`)**: Reflow overlapping items cleanly using **Smart Bento Grid**, **Keep Sizes & Pack**, or **Split Zones** (including multi-step **Undo**).
    *   **Quick Utilities (`SlidersHorizontal`)**: Trigger **Night Mode**, **Fullscreen**, **Refresh / Apply Update**, or **Hide Toolbar** right above the always-visible **Settings / Lock** gear.

### True Portrait (`9:16`) Wall Display Support
Desktop portrait monitors (`>= 768px` with `height > width`, or rotated `720×1280` displays with persisted device-local Desktop View) automatically adapt:
*   Starter blueprints, newly spawned tiles, **Smart Bento Grid**, and **Split Zones** (`68%` widgets above `26%` sticky notes) reflow for vertical `9:16` screens.
*   Full-screen **Chore Hub**, **Project Board (Kanban)**, **Calendar**, **Meal Planner**, and **Markets** automatically adjust columns using container width observers (`ResizeObserver`).

### Freeform Controls, `Ctrl+Z` Undo & Moving Widgets
*   **Move, Resize, Rotate & Outside Floating Action Bar**: Drag tiles freely, resize via the bottom-right grip (`↘`), and spin smoothly to `360°` via the top-center handle (`↻`, magnetic snap within `±2.5°`, double-click to straighten). Each widget's hover action bar (`Rotate`, `Settings`, `Layers`, `Maximize`, `Remove`) floats **strictly outside the card bounds** so top-right in-widget buttons are never blocked.
*   **Multi-Step Layout Undo (`Ctrl+Z` / `Cmd+Z`)**: Press `Ctrl+Z` (`⌘Z` on macOS) or click **Undo** in the floating toast or Dock menu to step back up to **20 layout changes** (moves, resizes, rotations, maximizes, or Auto-Organize reflows) on the active canvas.
*   **Move Widget to Another Canvas**: Right-click a tile (or open **Layers (`Layers`)** / **Tile Settings**) and move it to an existing board—or choose **`+ Move to New Canvas…`**—preserving its widget ID and local `db.vault` secrets while placing it in open space with a quick-jump **`Go to <Canvas>`** toast.
*   **Safe Delete Confirmation & Trash Recovery**: **Confirm Before Deleting Widgets** (on by default in **Settings → Display & Kiosk**) guards against accidental taps, and deleted notes or widgets remain recoverable for **30 days** in **Trash & Recovery (`Archive`)** (device-local Wi-Fi passwords in `db.vault` are cleared on delete).
*   **Frameless Sticker Mode**: Toggle **Sticker / No Outline Mode** individually across **20 compatible widgets** (*Clock*, *World Clock*, *Clock & Weather*, *Weather*, *Air Quality*, *Sun & Moon*, *Countdown*, *Kitchen Timer*, *Check-In & Home Rhythms*, *Guest Wi-Fi QR*, *Decision Wheel*, *Live Sports*, *Daily Discovery*, *Chalkboard*, *Soundscape Mixer*, *Home Lab & HA*, *Now Playing*, *Daily Quotes*, *Markets & Watchlist*, *Photo Frame*, and *Text Box*), or set a global **Default Widget Style** (*Auto*, *Sticker / No Outline*, or *With Borders*).

### Swipe Navigation, Carousel, Scheduling & Per-Room Filtering
*   **Canvas-to-Canvas Swipe Gestures** (`Settings → Display & Kiosk`, enabled by default): Swipe horizontally across empty space, fullscreen widgets, multi-widget boards, Mobile Companion feeds, via two-finger trackpad scroll, or inward from a **`36px` dock-aware edge zone**. When swipe is enabled on an unlocked board, press and hold a tile still for **`~230ms`** to pick up and drag it so horizontal swipes never accidentally nudge widgets.
*   **Automated Tab Carousel**: Auto-rotate across canvases every `15s`, `30s`, `45s`, `1m`, or `2m` (touching or clicking pauses rotation for 20 seconds).
*   **Time-of-Day Canvas Scheduling** (`Settings → Display & Kiosk`): Define up to **12 local time windows** (supporting overnight ranges and weekday filters) to surface boards automatically (e.g., *Morning Briefing* at 07:00, *Kitchen & Meals* at 17:00), automatically yielding to Night Mode/screensaver/dialogs and snoozing (`5m`–`60m` or until window ends) when manually switched.
*   **Per-Display / Per-Room Filtering** (`Settings → Canvases`): Keep every wall tablet signed into one shared household board while configuring a device-local **Room Label**, **This Display's Home Canvas**, and **Visible Canvases** toggles strictly on that physical screen.

---

## 3. Household Profiles, PBKDF2 PIN Lock & Display Polish

### Global Household Profiles
Under **Settings → Household**, create `Parent` and `Kid` profiles shared across Chores, Check-Ins, Calendar Family Events, Decision Wheel, and Meal Planner:
*   Pick from calm low-arousal colors and preset icons or custom keyboard emojis.
*   Upload photos—including iOS 17/18 **`.HEIC` / `.HEIF`** images decoded client-side via `libheif-js`—and frame them with the interactive circular **Avatar Cropper** (`1×`–`3×` zoom, `90°` rotation) into lightweight `256×256` WebP avatars.

### Kid-Proof 4- or 6-Digit Parent PIN Lock
*   Secured with salted **PBKDF2-SHA-256 (`120,000` iterations)** (`pinLength?: 4 | 6`, backward-compatible with existing 4-digit PINs) and exponential brute-force cooldowns starting on the 5th wrong entry (with double-entry confirmation when setting or changing PINs).
*   Locks widget dragging/editing cleanly across Desktop Corkboards and Mobile Companion feeds (blocking locked kiosk config writes, note/timer spawns, and deletions), gates the **`\`** dock-visibility toggle behind Parent PIN verification, and prompts before opening **Settings**, **Household Sharing**, **Widget/Plex Settings**, **Photo Sources**, **Carousel/Snap**, **Parent Chore Drawer**, or sensitive Home Assistant entities (`lock.*`, `cover.*`, `alarm_control_panel.*`, where Parent PIN is always enforced), keeping the Settings gear visible with a **corner lock badge**.
*   Device-local PIN hashes never leave your device (`pinHash` is stripped from Cloud Sync and `.json` exports, and backup restores preserve local PIN locks). If signed into Cloud Sync and locked out, use **Forgot PIN?** on the PIN pad for an email recovery code (protected by opt-in Cloudflare Turnstile when enabled).

### Idle Screensaver, Night Mode, GPU Mode & External Links Policy
*   **Idle Photo / Canvas Screensaver Mode** (`Settings → Display & Kiosk`): Choose an inactivity timeout (`Off`, `5m`, `10m`, `15m`, `30m`) and pick between:
    *   **Photo Slideshow**: Displays your Shared Board Library in *Single Photo Ken Burns*, *4-Photo Mosaic Collage*, *Scattered Polaroids*, or *Cinematic Filmstrip* with optional pixel-shifting **Floating Clock** and **Local Weather Pill** overlays.
    *   **Use a Canvas**: Mirrors any configured board edge-to-edge (even canvases hidden from the dock) with the toolbar hidden. Wakes cleanly on any tap or keypress without clicking through to tiles underneath.
*   **Scheduled Night Mode & Burn-In Protection**: Configure evening sleep and wake schedules (`22:00` – `07:00`) or manual triggers across **OLED Clock Mode** (pitch-black `#000000` with a dim red clock shifting `±15px` every 60s while pausing background polling/video loops) or **Dim Overlay Mode** (`40%`–`95%`).
*   **Screen Wake Lock & Canvas Density**: Keeps wall screens awake and scales canvas density independently (`75%`, `100%`, `125%`, `150%`) while pinning the Navigation Dock and Settings modals at `100%`.
*   **Low-Power Kiosk GPU Mode**: Toggle **Reduce Blur & GPU Effects** in **Settings → Display & Kiosk** to disable `backdrop-filter` glass blurs across cards and bars for cool 60fps performance on Raspberry Pi and 4K TVs.
*   **External Browser Links Policy**: Choose *Auto (Kiosk-Safe)* (hides browser escape links on fullscreen/PIN-locked kiosks in favor of **Open on Phone (QR)**), *Always Allow* (yields cleanly when Kiosk PIN Lock is active), or *Kiosk QR Only*.

---

## 4. 3-Tier Persistence, PC Auto-Sync & Cloud Sync

1.  **Tier 1 — Primary Browser Storage (`IndexedDB` via Dexie.js)**: Saves all 13 object stores immediately inside `AmbientlyDB`. Zero network or account required.
2.  **Tier 2 — Real-Time PC Auto-Sync & `.json` Backups**:
    *   On Chromium desktop browsers, connect an `ambiently-data.json` file via **Settings → Backup & System** (**File System Access API**) for debounced automatic file snapshots—ideal inside **Dropbox, Google Drive, OneDrive, Nextcloud, or Synology Drive** folders.
    *   On any OS/browser, use 1-click **Export Backup** and **Restore from File** (including `vault://local-media:*` uploaded images, while excluding sensitive `pinHash` and Wi-Fi/HA credentials).
3.  **Tier 3 — Optional Cloud Sync (`Supabase`)**: Sign in via passwordless email code/magic link (**PKCE flow**, with optional **Cloudflare Turnstile** bot verification when `TURNSTILE_SITE_KEY` is configured) for live WebSocket multi-device sync, incremental dirty-scope pushes, **Household Email Invitations** (`ShareBoardModal` featuring a **`Viewer (Read-Only)` vs. `Editor`** role selector and explicit board-switch confirmation dialog), and authoritative **Restore from Cloud** semantics (while keeping device-local PINs, Display Room filters, and `db.vault` Wi-Fi/Home Assistant secrets isolated on each device).
