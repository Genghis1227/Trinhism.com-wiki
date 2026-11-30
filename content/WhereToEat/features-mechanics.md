+++
title = "Features & Mechanics"
weight = 20
+++

# Features & Roulette Mechanics

This document covers the slot-reel spin engine, 30-minute search cache, spatial quadrant discovery, **Starred Places & Google Maps Shortlist**, Fine Dining combo scoping, shake detection, keyboard accessibility, and native deep links in `eat.trinhism.com`.

---

## 🎰 Roulette Spin Engine, Resilience & Caching

*   **Slot-Reel Animation & Winner Preservation**: Rapidly cycles candidate names and icons for ~1.2 seconds with micro-haptics before locking onto a winner. If a follow-up spin is **cancelled**, times out, or returns zero matches, the app **restores your previous winning card** so its *Let's Go*, *Star*, and *Share* controls remain available.
*   **In-Memory 30-Minute Search Cache & Request Reuse**: Keeps Google Places results in memory for **30 minutes (up to 20 queries)** keyed by coordinates, radius, cuisines, and `No Fast Food`, so toggling filters back and forth incurs **zero duplicate Places API calls**. If you tap **Cancel** and immediately spin again with the same parameters, the in-flight query promise is reused instead of re-billed. (Mock demo places are never cached.)
*   **Balanced `1/N` Category Odds (`selectBalancedWinner`)**: Multi-selecting cuisines gives each selected category equal `1/N` chance before picking an unvisited spot inside that category.
*   **Session History & Safe Auto-Reset**: Tracks visited places so recommendations never repeat until all candidates in range are exhausted or manually cleared via **Reset History**. When history resets automatically, the restaurant currently on screen sits out that spin so the next winner is always different unless only one spot exists nearby.
*   **Fast Food Brand Dictionary (`FAST_FOOD_CHAINS`)**: When **🚫 No Fast Food** is enabled, excludes `excludedPrimaryTypes: ['fast_food_restaurant']` alongside whole-name chain matching (e.g., matching *"Domino's"* / *"Dominos"* without falsely excluding *"Domino Park Diner"*).

---

## ⭐ Starred Places, Exports & `$0` Google Maps Shortlist

Tap `☆ Star` on any winning establishment to manage a personal shortlist completely offline (`wte_starred_places` in `localStorage`, with automatic in-memory fallback when browser site data is blocked):

*   **100-Spot Ring & Cross-Tab Synchronization**: Stores up to **100 Starred Places**. Adding spot #101 automatically retires the oldest saved restaurant and names it in the notification banner. Any edit syncs immediately across multiple browser tabs and installed PWA windows via `storage` events (re-reading fresh state on every mutation), and the entire modal scrolls smoothly on short/landscape phone screens.
*   **Copy, Web Share, CSV (Excel-Ready) & Markdown**:
    *   **Copy / Web Share**: Numbered text list with direct Google Maps links.
    *   **Export `.csv`**: Formula-injection sanitized and prefixed with a **UTF-8 BOM** so Microsoft Excel renders accented café and restaurant names cleanly.
    *   **Export `.md`**: Portable Markdown table/list ready for Notes, Notion, or Obsidian.
*   **Google Maps Shortlist (`map_action=shortlist`)**: Reuses existing Pro-tier `place.id` fields to open up to **20 real pins** together inside Google Maps at **$0.00 extra API cost** (automatically chunking lists larger than 20 into consecutive 20-pin links), plus per-row **Save in Maps** deep links.

---

## 🧭 Adaptive Spatial Quadrant Search (80–150+ Candidates)

Because `Place.searchNearby` caps each call at **20 places**, `eat.trinhism.com` queries a 5-part geometric footprint on each uncached search:

```
                  [ North Quadrant ]
               lat +offset, r=QUAD_RADIUS
                           ▲
                           │
[ West Quadrant ]   ◄── [ Center ] ──►   [ East Quadrant ]
lng -offset, r=QUAD    Pop + Dist       lng +offset, r=QUAD
         Full radius (5 mi, 10 mi, or 15 mi)
                           │
                           ▼
                  [ South Quadrant ]
               lat -offset, r=QUAD_RADIUS
```

1. **Dual-Ranking Center Circle (`FULL_RADIUS`)**: Queries both `POPULARITY` and `DISTANCE` across `radiusMiles * 1,609.344` meters.
2. **Four Offset Quadrants (`QUAD_RADIUS = FULL_RADIUS * 0.56`)**: Shifted `0.44 * radiusMiles` North, South, East, and West so `44% offset + 56% radius = 100%` stays tangent inside the outer circle.
3. **Deduplication & Haversine Guard**: Merges by `place.id`, filters out `CLOSED_PERMANENTLY` / `CLOSED_TEMPORARILY` venues, and rejects outliers beyond `radiusMiles + 0.25`.

---

## 🍷 Fine Dining Solo vs. Combo Scoping

*   **Solo Fine Dining**: When **🍷 Fine Dining** is the only selected cuisine, casual spots (cafes, bars, bakeries, taco shops, fast food) are excluded directly from Google's search query.
*   **Fine Dining + Other Cuisines**: When combined with another category (e.g., *Fine Dining + Pizza* or *Fine Dining + Latin*), those casual exclusions are omitted from the Places API request so Pizza/Latin places still appear, while internal candidate checks strictly enforce `FINE_DINING_EXCLUDED_TYPES` on Fine Dining picks.

---

## 📳 Shake Detection, Accessibility & Native Deep Links

*   **Multi-Axis Accelerometer**: Listens to `devicemotion` (`deltaX + deltaY + deltaZ > 19`, 2-second cooldown) and activates iOS Safari motion permission early on first interaction.
*   **Full Keyboard & Screen Reader Support**: Cuisine chips announce `aria-pressed` and `aria-expanded`; status banners and spin results announce via `role="status"`; modals trap `Tab`, close on `Esc`, and return focus cleanly; pressing *Spin Again* or *Cancel* returns focus to the main Spin button instead of dropping focus when secondary buttons hide.
*   **Zero-Cost Deep Links & Food Truck Heuristics**: Classifies winners as `🚚 Food Truck / Stand` or `🍽️ Dine-In / Restaurant`, then links directly to **Google Maps Navigation (`Let's Go`)**, **Place Overview (`View Details`)** for free menus/hours/reviews, and **Web Share / Clipboard (`Share`)**, alongside an interactive dark-theme (`colorScheme: DARK`) Google Map with `AdvancedMarkerElement`.

---

## 💜 Header Support Pill & Collapsible Bottom Drawer

Both the quiet **`💜 Support`** header button (opening a focus-trapped dialog modal) and the bottom drawer provide scannable Venmo (`@TonyLTrinh`), PayPal (`paypal.me/Genghis1227`), and Zelle QR codes, Trinhism Labs companion links, and **support [at] trinhism.com**.
