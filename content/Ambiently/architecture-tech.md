+++
title = "Architecture & Tech Stack"
weight = 40
+++

# Architecture & Technology Stack

Ambiently is engineered as a **Local-First Progressive Web App (PWA)** deployed on **Cloudflare Pages** (`dashboard.trinhism.com`) and packaged for parity self-hosting inside a **zero-dependency Node 22 multi-architecture Docker container** (`linux/amd64` + `linux/arm64`). Core boards boot instantaneously offline while sharing identical `/api/*` edge/server handlers and optional Supabase cloud sync.

---

## 1. System Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Browser / Kiosk Client (React 19 + Vite PWA)"]
        UI["UI Layer (Canvases, Portrait 9:16, Kanban, Chore Hub, Meal Planner, Mobile Companion)"]
        Store["Zustand Stores (dashboardStore, choreStore, useMealStore, useKanbanStore, useCalendarEventsStore, useProfileStore)"]
        IDB[("IndexedDB (Dexie.js v6 AmbientlyDB — 13 Stores)")]
        Cache[("CacheStorage API (Offline Photos, Media & Lazy Chunks)")]
        FSA["File System Access API (ambiently-data.json Auto-Backup)"]
    end

    subgraph Edge["Proxy & Runtime Layer (Cloudflare Pages Functions OR Docker server/index.ts)"]
        ConfigEndpoint["/config.js and /api/health (Runtime Config & Readiness Probe)"]
        FeedProxies["/api/ical and /api/rss (RFC 5545 + RSS/Atom XML)"]
        LiveDataProxies["/api/finance, /api/sports, /api/discovery (Zero-Key Quotes, Scores & On This Day)"]
        HomelabProxy["/api/homelab (LAN-Gated Service Health, HA Controls & Camera Snapshots)"]
        ReaderProxy["/api/reader, /api/web-proxy, /api/metadata (Readability, Sandboxed Iframe, Recipe/Wishlist)"]
        PhotoProxies["/api/gphotos and /api/gdrive (Album & Folder Ingestion)"]
    end

    subgraph Cloud["Optional Cloud Sync (Supabase)"]
        Auth["Supabase Auth (Magic Link)"]
        PG[("19-Table Postgres + RLS (Incremental Dirty-Scope Realtime Sync)")]
    end

    UI <--> Store
    Store <--> IDB
    Store --> FSA
    UI <--> Cache
    UI --> ConfigEndpoint
    UI --> FeedProxies
    UI --> LiveDataProxies
    UI --> HomelabProxy
    UI --> ReaderProxy
    UI --> PhotoProxies
    Store <--> Auth
    Store <--> PG
```

---

## 2. Technology Stack Overview

| Layer | Technologies | Role & Implementation |
| :--- | :--- | :--- |
| **Frontend & Build** | [React 19](https://react.dev/), [Vite](https://vitejs.dev/), [TypeScript](https://www.typescriptlang.org/) | Declarative modular UI, `React.lazy` code-splitting with idle preloading (`widgetPreloader.ts`), and responsive landscape/`9:16` portrait canvases. |
| **PWA & Offline Caching** | `vite-plugin-pwa` (Workbox) | Precached shell plus bounded runtime caches (`ambiently-photo-cache-v1`, `ambiently-media-cache-v1`, `ambiently-lazy-chunks-v1`) and `NetworkFirst` `/config.js`. |
| **Styling & Motion** | [Tailwind CSS v4](https://tailwindcss.com/), CSS GPU Transitions, [Lucide React](https://lucide.dev/) | Glassmorphic kiosk UI (with *Reduce Blur & GPU Effects* option), GPU-composited animations, and 29 canvas icons. |
| **Local State & Storage** | [Dexie.js](https://dexie.org/) (`IndexedDB`) + [Zustand](https://github.com/pmndrs/zustand) | Client-first reactivity and durable structured IndexedDB tables (`AmbientlyDB` v6, **13 stores**). |
| **Media, Security & Parsing** | `libheif-js`, `@mozilla/readability`, `linkedom`, `DOMPurify`, `ical.js`, `fast-xml-parser` | Client-side iOS `.HEIC`/`.HEIF` decoding, sanitized article extraction, and RFC 5545 recurrence parsing. |
| **Serverless & Docker Runtime** | Cloudflare Pages Functions + Node 22 ESM (`server/index.ts`, `server/addressGuard.ts`) | Identical TypeScript handlers across Cloudflare Edge and the hardened read-only `node:22-alpine` (`dist-server/index.mjs`) container. |
| **Optional Cloud Sync** | [Supabase](https://supabase.com/) (Auth & Realtime Postgres) | Magic-link sign-in, incremental dirty-scope WebSocket sync, **19 RLS-protected tables**, and 100 MB per-board quota triggers. |

---

## 3. Local-First Data Layer (`AmbientlyDB` v6 — 13 Stores)

`src/services/db.ts` manages **13 IndexedDB object stores** via Dexie.js:

1.  **`settings`**: Global kiosk settings (`dockPosition`, `carouselEnabled`, `canvasScheduleEnabled`, `canvasSchedules`, `canvasSwipeEnabled`, `idleScreensaverTimeoutMin`, `idleScreensaverMode`, `nightModeStyle`, `nightModeStart`, `nightModeEnd`, `reduceVisualEffects`, `externalBrowserLinksPolicy`, `wakeLockEnabled`, `pinHash` via `120,000`-iteration PBKDF2-SHA-256, `lockSettingsAccess`, `defaultWidgetStyle`, `confirmWidgetDelete`, `photoAutoSyncInterval`), paired with device-local `localStorage` room filtering (`ambiently_display_room_prefs_v1`).
2.  **`tabs`**: Ordered canvas definitions (`id`, `name`, `icon`, `order`, `autoRotateDurationSec`, `isHome`, `enabled`).
3.  **`widgets`**: Canvas tiles storing normalized viewport coordinates (`xRatio`, `yRatio`, `wRatio`, `hRatio`, `zIndex`, `rotation`, `isFullScreen`), `mobileOrder`, and widget configs. Soft-deleted tiles stay recoverable for 30 days (`deletedWidgets`), while bulky photo arrays, inline `data:` URLs, and Wi-Fi/HA credentials are stripped before Cloud Sync pushes.
4.  **`notes`**: Sticky notes, checklists, and aisle-grouped shopping lists (`isShoppingList: true`) scoped per board or globally, with monotonic `updatedAt` timestamps and delete/archive precedence tombstones (`deletedNoteTimestamps`).
5.  **`localDeviceVault`**: Device-only storage for Chrome/Edge `FileSystemFileHandle` persistence, Guest Wi-Fi QR credentials (`wifi-cred:<widgetId>`), origin-bound Home Assistant tokens (`homelab-cred:<widgetId>` / `__shared_ha__`), and raster-validated `ImageWidget` uploads (`vault://local-media:*`)—never synced to Supabase.
6.  **`choreEngineState`**: Singleton household chore snapshot (`household_chores`) with templates, instances (`pending`, `awaiting_approval`, `completed`, `skipped`, `expired`), pending reward deductions, Trophy Case records, append-only ledger entries, and tombstones.
7.  **`householdProfiles`**: Shared `Parent` and `Kid` profiles with avatars and colors.
8.  **`meals`**: Singleton household meal planner snapshot (`household_meals`) storing saved recipes, scheduled calendar meals (auto-pruned 21 days in the past), checked grocery keys, and sync tombstones.
9.  **`kanbanBoards`**: Normalized local table storing multi-board definitions (`id`, `name`, `autoArchiveDays`, `sortOrder`, `updatedAt`).
10. **`kanbanCards`**: Normalized local table indexed by `[boardId+columnId+isArchived+sortOrder]` with fractional `sortOrder` (`1000`-step bisect reindexing), assignees, JSON checklists, `completedAt`, and `archivedAt`.
11. **`kanban`**: Singleton household Kanban snapshot (`household_kanban`) coordinating tombstones and LWW merges with relational Supabase tables (`kanban_boards`, `kanban_cards`).
12. **`routines`**: Singleton household Check-In & Home Rhythms snapshot (`household_routines`) merging concurrent per-device additions and check-in/uncheck timestamps cleanly across Cloud Sync.
13. **`calendarEvents`**: Singleton local Family Events snapshot (`household_calendar_events`, up to `250` events) tagged by household profile ID with tombstone-aware concurrent merges.

*   **Incremental Dirty-Scope Cloud Sync (`syncMerge.ts`)**: Routine edits tag changed entity scopes (`DirtySyncScopes`) so Cloud auto-pushes reconcile only affected tables, while **Sync Now** and **Restore from Cloud** perform full reconciliation with `mergeConcurrentCloudSettings`.

---

## 4. Proportional Canvas & 24/7 Kiosk Performance

*   **Native `1:1` Landscape & `9:16` Portrait Rendering**: Renders crisp `w-full h-full` geometry using normalized viewport ratios, automatically adapting `autoLayout.ts` and `canvasBlueprints.ts` for portrait wall displays (`useDisplayOrientation.ts`).
*   **Zero-Reflow `translate3d` Drag & `O(1)` Memoization**: Cards use `MemoizedCanvasWidgetCard` / `MemoizedCanvasWidgetBody`, ref-backed callbacks, and GPU `translate3d` drag translation with `Ctrl+Z` (20-step) layout undo and `230ms` press-and-hold swipe arbitration (`useCanvasSwipe.ts`).
*   **Shared Clock Ticker & Occlusion Suspension**: `useSharedClock` aligns ticking widgets to wall-clock boundaries, while `useDisplayActivity` pauses background network polling, animated GIF `<video>` loops, tickers, and photo rotation whenever OLED Night Mode or **Idle Photo / Canvas Screensaver** occludes the board.

---

## 5. Unified `/api/*` Proxy Layer & SSRF Protections

Both Cloudflare Pages (`functions/api/`) and the self-hosted Node 22 server (`server/index.ts` via `vite.server.config.ts`) execute the same **11 TypeScript route handlers**:

| Endpoint | Function |
| :--- | :--- |
| **`/api/health`** & **`/config.js`** | Container readiness probe (`{ status: "ok", version, uptimeSec }`) and Workbox-safe runtime Supabase config injection (`Cache-Control: no-store`). |
| **`/api/ical`** | Normalizes `webcal://`, parses `VEVENT` & `RRULE` recurrences via `ical.js`, 15-minute edge/server cache. |
| **`/api/rss`** | Parses RSS 2.0 & Atom XML feeds cleanly with private `Cache-Control` caching (`processEntities: false`). |
| **`/api/finance`** | Zero-key Yahoo Finance stock/ETF/index/crypto quotes, `1d`/`5d`/`1mo` sparklines, and ticker search (`allowedHosts`, 60s cache). |
| **`/api/sports`** | Zero-key ESPN live scoreboards & team lookup across 8 leagues (`45s` scoreboard / `6h` teams cache). |
| **`/api/discovery`** | Wikimedia "On This Day" milestones (`6h` cache) paired with an offline monthly fallback pack. |
| **`/api/homelab`** | `POST` LAN-gated service health checks, HA entity states, opt-in allowlisted HA service controls (`30/min` limit, `maxRedirects: 0`), HA `media_player.*`, and `<= 1.5 MB` raster LAN camera snapshots. |
| **`/api/reader`** & **`/api/web-proxy`** | Extracts article HTML (`@mozilla/readability` + `linkedom` + browser `DOMPurify`), or serves `sandbox allow-scripts allow-forms allow-popups; frame-ancestors 'self'` web previews (`415` on non-HTML, `60/min` limit). |
| **`/api/metadata`** | Extracts OpenGraph product metadata/pricing and Schema.org `Recipe` JSON-LD (recursion depth `<= 16`). |
| **`/api/gphotos`** & **`/api/gdrive`** | Resolves Google Photos shared albums (`snAcKc` RPC pagination, `?rescan=1` cache-bypass) and Google Drive shared folders. |

*   **SSRF Security & `server/addressGuard.ts`**: All outbound fetches route through `functions/_shared/fetchExternal.ts`—allowing public HTTPS only by default, checking every redirect hop, enforcing `Origin` + `Sec-Fetch-Site` guards on `POST` routes, and inspecting resolved IPs (`addressGuard.ts` `undici` dispatcher) so even DNS names pointing at private/loopback/metadata IPs (`127.0.0.1.nip.io`) are blocked cleanly.

---

## 6. License & Self-Hosting Attribution (AGPLv3)

Ambiently is open-source under the **GNU Affero General Public License v3.0 (AGPLv3)**. To prevent OLED burn-in and visual clutter, attribution lives inside the top-left **Ambiently Quick Hub popover** and **Settings & Changelog modal footers** (`Powered by Ambiently • trinhism.com • Source (AGPLv3)`).

Per **AGPLv3 Sections 7(b) and 13**, any self-hosted or modified network deployment must preserve those attribution notices and source links and make modified source code available under AGPLv3.
