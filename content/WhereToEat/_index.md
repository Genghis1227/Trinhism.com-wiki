+++
title = "Where to Eat (eat.trinhism.com)"
type = "docdock"
weight = 70
+++

<p align="center">
  <img src="/wiki/images/where-to-eat-logo.png" alt="Where to Eat Logo" width="120" />
</p>

# Where to Eat (`eat.trinhism.com`) Documentation Hub

Welcome to the **Where to Eat** (`eat.trinhism.com`) documentation space. "Where to eat..." is a fast, mobile-first Progressive Web App (PWA) food roulette designed to eliminate dining indecision by spinning through nearby operational restaurants, food trucks, and eateries—now with **Starred Places**, **Google Maps Shortlist export**, and a persistent **🚫 No Fast Food** header filter (`v0.2.3`).

---

## 💡 What is `eat.trinhism.com`?

Hosted at [eat.trinhism.com](https://eat.trinhism.com), the app turns *"What do you want to eat?"* into an instant gameshow spin. Powered by the modern **Google Places (New) API** and native device sensors, it scans a configurable **5, 10, or 15-mile** radius, filters by 18 cuisine categories and regional sub-drawers, excludes closed venues and optional fast-food chains, and cycles dynamically through real contenders before locking onto a winner.

Crucially, the application operates on a **Zero-Cost Pro-Tier API Architecture**: strict field masking avoids expensive Enterprise and Atmosphere billing tiers while providing free native deep-links to Google Maps for menus, photos, reviews, turn-by-turn GPS navigation, and **20-pin Google Maps Shortlist exports**.

---

## 🌟 Why Use `eat.trinhism.com`? (Value Proposition)

Browsing generic review platforms leads to decision fatigue, ads, and endless scrolling. `eat.trinhism.com` delivers:

*   🎰 **Instant Food Roulette Engine**: Rapid ~1.2s slot-reel animation cycles through nearby spots with micro-haptics, session anti-repeat memory (sitting out the current spot when history resets), and automatic winner restoration if a follow-up spin is cancelled or fails.
*   ⭐ **Starred Places & `$0` Google Maps Shortlist**: Tap `☆ Star` on any winner to save up to **100 spots** locally (`wte_starred_places`, synced live across browser tabs), share lists, download Excel-safe `.csv` or `.md` files, or launch **20-pin Google Maps Shortlist (`map_action=shortlist`)** links at zero API cost.
*   🧭 **Spatial Quadrant Search (80–150+ Candidates)**: Breaks Google's 20-place ceiling by querying the center circle by both `POPULARITY` and `DISTANCE` alongside 4 N/S/E/W offset quadrants, paired with a 30-minute in-memory search cache and in-flight query reuse.
*   🚫 **Always-Visible Header "No Fast Food" Filter**: Combines Google's `excludedPrimaryTypes: ['fast_food_restaurant']` with a whole-name `FAST_FOOD_CHAINS` brand dictionary (`?nofastfood=1` / `?fastfood=0`) right in the cuisine card header.
*   📏 **Configurable Search Radius (`5 mi` / `10 mi` / `15 mi`) & Deep Links**: Remember your local radius in `localStorage`, or share visit-scoped links (`?cuisine=...&radius=...&nofastfood=1`) without overwriting saved preferences.
*   🟢 **Operational Status & Smart Fine Dining Combos**: Filters out `CLOSED_PERMANENTLY` / `CLOSED_TEMPORARILY` venues and preserves casual cuisines when combining **🍷 Fine Dining** with categories like Pizza or Latin.
*   📳 **Shake Detection & Accessible Keyboard Control**: Spin via button tap, multi-axis accelerometer shake (`devicemotion`, iOS early permission request), or Desktop `Spacebar` (with full focus management, `Esc` dismissal, `role="status"` live announcements, and screen reader labels).
*   🍽️ **18 Cuisines, 4 Sub-Category Drawers & Balanced Odds**: Tap **Asian**, **Mediterranean**, **Latin**, or **Breakfast** for multi-select regional drawers with equal `1/N` category weighting.
*   💜 **Header Support Pill & Collapsible Ecosystem Drawer**: Open the focus-trapped **💜 Support** header modal or bottom drawer for Venmo, PayPal, and Zelle QR codes plus Trinhism Labs links.
*   📱 **Offline-Ready PWA & Install Guides**: Calibrated maskable icons, iOS/iPadOS/macOS Sonoma Safari install steps, proactive service worker update checks, and query-stripped offline page caching.

---

## 📚 Documentation Sections

*   🚀 **[Getting Started](/wiki/wheretoeat/getting-started/)**: Installing the PWA (iOS, iPadOS, macOS Sonoma Safari, Android, Chrome), GPS/manual locations, `5/10/15 mi` radius, 18 cuisines, `No Fast Food`, Starred Places, and URL deep links.
*   🧠 **[Features & Roulette Mechanics](/wiki/wheretoeat/features-mechanics/)**: Slot-reel spin resilience, 30-minute caching, spatial quadrant geometry, Starred Places exports & Google Maps Shortlist, Fine Dining combo logic, shake detection, accessibility, and native deep links.
*   ⚙️ **[Architecture & Google Places API](/wiki/wheretoeat/architecture-api/)**: Zero-cost Pro/Essentials SKU field masking, Table A type mapping, Service Worker offline caching & update guarantees, `_headers` security/CSP rules, and `npm test` CI SKU guardrails.

---

## ✉️ Support & Inquiries
Have feedback, cuisine requests, or questions? Contact us at **support [at] trinhism.com** or take a spin right now at [eat.trinhism.com](https://eat.trinhism.com).
