+++
title = "Architecture & Tech Stack"
weight = 30
+++

# Architecture & Technology Stack

CuratedLists (`v0.15.13`) is built on modern web standards with a globally distributed **Cloudflare Workers** architecture via **`vinext`**, prioritizing sub-millisecond cache hits, database-enforced privacy, and responsive sensory graphics.

---

## 🛠️ Technology Stack Overview

| Layer | Technology | Role & Implementation |
| :--- | :--- | :--- |
| **Framework** | [Next.js 16](https://nextjs.org/) (`16.5` App Router) + [React 19](https://react.dev/) | React Server Components (RSC), Server Actions for mutation workflows, and dynamic client islands for sensory radars (Node.js `22+` runtime prerequisite). |
| **Hosting & Runtime** | [Cloudflare Workers](https://workers.cloudflare.com/) via [`vinext`](https://github.com/cloudflare/vinext) + `@vinext/cloudflare` | Migrated from `@cloudflare/next-on-pages` / Cloudflare Pages (`export const runtime = 'edge'` removed); request session refresh and `/@username` vanity rewrites execute in `src/proxy.ts`. |
| **Database & Auth** | [Supabase](https://supabase.com/) | Managed PostgreSQL with Row-Level Security (RLS) policies, atomic RPCs, `@supabase/ssr` authentication, and Supabase Storage buckets for avatar & contender photos. |
| **Distributed Caching** | [Upstash Redis](https://upstash.com/) | Serverless Redis over HTTP REST API powering L1 barcode resolution cache, OpenGraph URL caches, and sub-millisecond leaderboard aggregations. |
| **Styling & Design System** | [Tailwind CSS 4](https://tailwindcss.com/) + `next-themes` | Semantic CSS token architecture supporting dual themes: **Editorial Light** (warm Michelin parchment) and **Sommelier Dark** (warm espresso charcoal + amber honey). |
| **Platform Bridges** | Custom Web APIs | Universal HTML5 camera barcode scanner (`BarcodeDetector` API with polyfill), canvas image compression, and device vibration haptics bridge. |

---

## 🛡️ Security & Edge Resilience

### 1. IPv4 & IPv6 SSRF Mitigation & Streaming Image Proxy
*   When scraping external metadata URLs (`/api/metadata/parse-url`), outbound fetches enforce strict IPv4 and IPv6 boundary checks—rejecting RFC 1918 private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), IPv6 ULA/link-local ranges, loopbacks (`127.0.0.1`, `::1`), and cloud metadata endpoints (`169.254.169.254`).
*   External product images stream safely through `/cdn/item-images` on Workers with third-party quota protections and CSP/response headers.

### 2. Private-Profile Gating, PostgREST Lockdown & Guardrails
*   **Row-Level Security & Database Privacy**: PostgreSQL tables and atomic RPCs enforce `auth.uid()` ownership isolation, anti-vote-stuffing guards, direct PostgREST table lockdown, and **private-profile gating**—hiding private profiles' bio and avatar directly at the database level rather than relying solely on UI filtering.
*   **Edge Rate-Limit Resilience & Client Image Compression**: Worker endpoints enforce resilient rate-limit controls while contender and profile avatar uploads resize client-side onto an offscreen `<canvas>` (max `512×512` WebP) before uploading to Supabase Storage.
*   **Automated Guardrail Verification (`npm run guardrails` / `npm test`)**: Enforces architectural invariants in `tests/validate-guardrails.mjs` before deployment.

---

## 📂 Source Code Repository Structure

The full source repository is maintained at [`github.com/Genghis1227/curatedlists`](https://github.com/Genghis1227/curatedlists):

```text
curatedlists/
├── src/
│   ├── app/
│   │   ├── (dashboard)/
│   │   │   ├── roster/               # Roster management & rating views
│   │   │   ├── settings/profile/     # User profile customization & email settings
│   │   │   └── u/[username]/         # Vanity profile & roster routes (@username)
│   │   ├── api/barcode/[code]/       # 3-tier barcode resolution endpoint
│   │   ├── api/metadata/parse-url/   # SSRF-guarded OpenGraph scraper
│   │   ├── api/leaderboard/          # Redis-cached leaderboard aggregations
│   │   ├── tasting/[code]/           # Collaborative tasting room & blind reveal arena
│   │   ├── community/[slug]/         # Crowdsourced Community Commons boards
│   │   ├── auth/callback/            # Supabase OAuth & magic link callback handler
│   │   ├── login/                    # Authentication page
│   │   └── page.tsx                  # Public landing showcase
│   ├── components/
│   │   ├── items/                    # Contender drawers, radar polygons, & rating cards
│   │   ├── navigation/               # Top header, branding, and UserNav menu
│   │   ├── profile/                  # Avatar upload & canvas compression
│   │   ├── rosters/                  # Roster creation modals & tier boards
│   │   └── scanner/                  # Camera barcode scanner & resolution modals
│   ├── lib/
│   │   ├── actions/                  # Server Actions (items, rosters, profile)
│   │   ├── supabase/                 # Supabase client and server helpers
│   │   └── upstash/                  # Redis client connection
│   ├── platform/
│   │   ├── haptics/                  # Device vibration & haptics bridge
│   │   └── scanner/                  # Universal barcode camera controller
│   └── proxy.ts                      # Request proxy (auth session refresh & /@username rewrites)
```
