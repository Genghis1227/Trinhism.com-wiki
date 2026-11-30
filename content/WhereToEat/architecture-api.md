+++
title = "Architecture & Google Places API"
weight = 30
+++

# Architecture & Google Places API Integration

`eat.trinhism.com` is engineered around client-side speed, strict **Google Cloud Places Pro SKU** cost controls, offline Service Worker resilience, security headers, and automated CI guardrails (`npm test`).

---

## 🛠️ Technology Stack Overview

| Layer | Implementation | Details |
| :--- | :--- | :--- |
| **Frontend Runtime** | Vanilla ES Modules / Single-File App | Zero framework runtime overhead; HTML5, Web Audio, DeviceMotion, and `localStorage` (`readSetting` / `saveSetting` safe fallback). |
| **Styling** | Tailwind CSS & Custom Dark-Slate Theme | Dark theme (`#020617` / `#0f172a`), neon accents, accessible focus rings, and responsive short-viewport dialogs. |
| **Maps & Places SDK** | Google Maps JavaScript API (New) | Dynamically imports `places`, `maps` (`colorScheme: DARK`, `AdvancedMarkerElement`), and `marker`, waiting up to 8s if a spin starts during SDK init. |
| **Service Worker (`sw.js`)** | Version-Synced Precache & Offline Shell | Precaches critical shell assets, strips query strings on navigation cache hits, and serves `/index.html` cleanly under Cloudflare's `/` redirect. |
| **Hosting & Guardrails** | [Cloudflare Pages](https://pages.cloudflare.com/) + Node `npm test` | Build-time key injection (`sed`), `_headers` CSP/caching policy, JSON-LD `FAQPage` parity checks, and automated Places SKU verification. |

---

## 💰 Zero-Cost Pro-Tier Field Masking & Fail-Safe Errors

`eat.trinhism.com` prohibits Enterprise and Atmosphere fields (`rating`, `userRatingCount`, `priceLevel`, `openingHours`, `reviews`, `photos`, `websiteUri`) and detail/text calls (`.fetchFields()`, `.getDetails()`). Every `Place.searchNearby()` query strictly uses the **Pro / Essentials** allowlist:

```javascript
const req = {
  fields: ['displayName', 'location', 'id', 'formattedAddress', 'types', 'primaryType', 'businessStatus'],
  locationRestriction: {
    center: { lat: region.lat, lng: region.lng },
    radius: region.radius
  },
  includedTypes: chunkTypes,
  maxResultCount: 20
};
```

1. **5,000 Free Monthly Pro Requests**: Keeping masks restricted to foundational fields (with **30-minute in-memory caching** across up to 20 searches plus in-flight request sharing) minimizes API calls to zero cost for typical traffic.
2. **Honest Production Error Handling**: Dynamic geo-anchored mock restaurants only activate in keyless local previews (when `__GOOGLE_MAPS_API_KEY__` is unreplaced). On the live site—or when a local dev override (`localStorage.eat_gmaps_key`) is set—upstream Maps failures or timeouts surface an explicit error notice rather than silent mock data.
3. **Suburban Query Widening**: If specialized sub-categories (e.g., *Vietnamese* or *Ramen*) return zero spots in suburbs, `fetchPlaces()` automatically broadens to the parent cuisine (`asian_restaurant`) and matches venue keywords locally.

---

## 📱 Service Worker (`sw.js`) & Edge Security Headers (`_headers`)

*   **Proactive Updates & Cache Busting**: `reg.update()` runs on initial load and `visibilitychange` foreground resume. Each new release fetches precached files fresh from the network so icons and QR images (served with a **7-day `immutable`** cache header) never get stuck in stale browser caches.
*   **Query-Stripped Navigation Cache**: Deep links such as `/?cuisine=sushi` store and resolve against the base page cleanly offline, and `/index.html` routes cleanly to the cached home shell despite Cloudflare's `/` canonical redirect.
*   **Strict Edge Security & SEO (`_headers`)**: Enforces `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, and `Content-Security-Policy`, plus `X-Robots-Tag: noindex` on repo markdown files, `package.json`, and `tests/` (without blocking them in `robots.txt` so crawlers observe `noindex`).

---

## 🧪 Automated Guardrail Verification (`npm test`)

Running `npm test` (`tests/validate-guardrails.js`, enforced by GitHub Actions on PRs to `main`) verifies five mandatory invariants before every merge:
1. All Google Places `fields` arrays contain only approved **Pro / Essentials** attributes.
2. `__GOOGLE_MAPS_API_KEY__` build placeholder remains intact with zero live keys committed.
3. Release versions match identically across `package.json`, `sw.js`, `index.html` (JSON-LD `softwareVersion`), and `CHANGELOG.md`.
4. Embedded Schema.org `FAQPage` questions and answers match the visible FAQ section on `index.html`.
5. All `manifest.json` and `sw.js` asset paths exist on disk and **Trinhism Labs** attribution stays intact.

---

## 🏷️ Category Mapping to Google Places Table A Types

| Cuisine Category | Sub-Category | Google Places Table A Types |
| :--- | :--- | :--- |
| **🎲 Any** | *None* | 20 dining types across 4 chunks (excludes fast food / cafes / bars) |
| **🥩 Steakhouse** | *None* | `steak_house` |
| **🍝 Italian** | *None* | `italian_restaurant` |
| **🍕 Pizza** | *None* | `pizza_restaurant` |
| **🥢 Asian** | **All Asian** | `asian_restaurant`, `chinese_restaurant`, `japanese_restaurant`, `vietnamese_restaurant`, `thai_restaurant`, `korean_restaurant`, `ramen_restaurant` |
| | **🍜 Vietnamese / 🥩 Korean / 🍱 Japanese / 🍜 Ramen / 🥟 Chinese / 🍛 Thai / 🥘 Indian** | Mapped to respective `*_restaurant` Table A types (`vietnamese_restaurant` + `asian_restaurant` for Vietnamese) |
| **🍔 Burgers / 🍳 Diner / 🍣 Sushi** | *None* | `hamburger_restaurant` / `diner` / `sushi_restaurant` |
| **🌮 Latin** | **Mexican / Brazilian / Spanish** | `mexican_restaurant`, `latin_american_restaurant`, `brazilian_restaurant`, `spanish_restaurant` |
| **🥙 Mediterranean** | **Halal / Greek / Middle Eastern / Lebanese / Turkish** | `halal_restaurant`, `greek_restaurant`, `middle_eastern_restaurant`, `lebanese_restaurant`, `turkish_restaurant`, `mediterranean_restaurant` |
| **🍖 BBQ** | *None* | `barbecue_restaurant` |
| **🥞 Breakfast** | **Diner & Brunch / Crepes & Waffles / Bakery / Coffee & Cafe** | `breakfast_restaurant`, `brunch_restaurant`, `diner`, `dessert_restaurant`, `bakery`, `bagel_shop`, `donut_shop`, `cafe`, `coffee_shop` |
| **🥪 American / 🍺 Bar / 🍷 Fine Dining / 🍟 Fast Food / 🦞 Seafood / 🥗 Healthy** | *None* | `american_restaurant` / `bar`, `pub` / `fine_dining_restaurant` / `fast_food_restaurant` / `seafood_restaurant` / `vegetarian_restaurant`, `vegan_restaurant` |

---

## 🚀 Cloudflare Pages Deployment

```bash
# Cloudflare Pages Build Command
sed -i "s/__GOOGLE_MAPS_API_KEY__/$GOOGLE_MAPS_API_KEY/g" index.html
```

*   **Build Output Directory**: `/`
*   **Local Testing Override**: Run any static server (`npx serve .` or `python -m http.server 8080`) for keyless geo-anchored mocks, or run `localStorage.setItem('eat_gmaps_key', 'AIzaSy...')` in browser DevTools on `localhost` / `127.0.0.1` to test live Places queries locally (automatically ignored in production once replaced at build time).
