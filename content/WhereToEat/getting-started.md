+++
title = "Getting Started"
weight = 10
+++

# Getting Started with `eat.trinhism.com`

This guide covers installing `eat.trinhism.com` as a mobile or desktop PWA, managing GPS and manual locations, using the **No Fast Food** toggle and URL deep links, selecting cuisines, spinning, and bookmarking **Starred Places**.

---

## 1. Accessing & Installing the App

`eat.trinhism.com` is a Progressive Web App (PWA) that runs immediately in any browser with zero account setup:

1. Open **[https://eat.trinhism.com](https://eat.trinhism.com)**.
2. **Install to Home Screen / Dock**:
   * **iPhone & iPad (Safari)**: Tap **Share** and choose **Add to Home Screen (`➕`)**. *(Since iPadOS reports itself as macOS to browsers, the built-in Install Guide detects Mac + touch screen automatically and displays the iOS/iPadOS steps.)*
   * **Mac (Safari on macOS Sonoma+)**: Choose **File → Add to Dock** directly from the menu bar.
   * **Android (Chrome)**: Tap the menu (`⋮`) or install banner and select **Install App**.
   * **Desktop (Chrome/Edge)**: Click the install icon in the address bar for a standalone window.

Installed copies launch fullscreen with maskable icons and proactively check for updates on launch and foreground resume (`visibilitychange`).

---

## 2. Location & Configurable Search Radius

The roulette searches a default **5-mile radius (`8,046 m`)** expandable to **10 mi** or **15 mi**:

### Selecting Your Search Radius (`5 mi` / `10 mi` / `15 mi`)
1. Tap the **📍 Current Location** bar at the top to expand the location drawer.
2. Select **5 mi**, **10 mi**, or **15 mi** (remembered locally in `localStorage` under `wte_radius`, or falls back cleanly in memory if site data is blocked).

### High-Accuracy GPS & Manual City Override
* **GPS Auto-Detection**: Grants coordinates and reverse-geocodes your city/state. A spin triggered while GPS is still resolving waits up to **10 seconds** (or until a manual typed search resolves). If GPS is denied or unavailable, initial load shows **`"Location needed — tap to set city"`** rather than silently guessing another city.
* **Manual Override**: Expand **📍 Current Location**, enter any city, neighborhood, or ZIP code, and tap **Search Address**. A manual search cancels pending GPS overwrite only once found, and **🎯 Reset to GPS** preserves your active place if GPS fails.

---

## 3. Cuisine Categories, Sub-Drawers & "No Fast Food"

1. **🚫 No Fast Food Header Toggle**: Located directly in the top header of the cuisine card (`?nofastfood=1` / `?fastfood=0`). When active, it excludes both Google's `fast_food_restaurant` primary type and major fast-food chains via a whole-name `FAST_FOOD_CHAINS` dictionary. Selecting the **🍟 Fast Food** chip (or visiting `?cuisine=fastfood`) automatically turns **No Fast Food** off.
2. **18 Cuisine Categories**: Select `🎲 Any` (broad dining sweep excluding fast food, coffee shops, bakeries, and bars) or combine chips including `🥩 Steakhouse`, `🍝 Italian`, `🍕 Pizza`, `🥢 Asian ▾`, `🍔 Burgers`, `🍳 Diner`, `🍣 Sushi`, `🌮 Latin ▾`, `🥙 Mediterranean ▾`, `🍖 BBQ`, `🥞 Breakfast ▾`, `🥪 American`, `🍺 Bar`, `🍷 Fine Dining`, `🍟 Fast Food`, `🦞 Seafood`, and `🥗 Healthy`.
3. **4 Hierarchical Sub-Category Drawers**:
   * **🥢 Asian**: *Vietnamese, Korean, Japanese, Ramen, Chinese, Thai, Indian*
   * **🥙 Mediterranean**: *Halal, Greek, Middle Eastern, Lebanese, Turkish*
   * **🌮 Latin**: *Mexican, Brazilian, Spanish*
   * **🥞 Breakfast**: *Diner & Brunch, Crepes & Waffles, Bakery, Coffee & Cafe*

### Visit-Scoped Deep-Link Query Parameters
Share pre-filtered roulette links via query parameters—for example `https://eat.trinhism.com/?cuisine=sushi&radius=10&nofastfood=1`:
* Query settings apply **only to the active visit** without overwriting your saved `localStorage` radius or `No Fast Food` preference.
* Even when visited with URL parameters, the service worker stores the page stripped of `?` so offline launches open cleanly.

---

## 4. Spinning & Starred Places

### 3 Ways to Spin
1. **Tap the Spin Button**: Tap **🎰 Shake or Tap to Spin** (clicking **Cancel** mid-spin—or hitting zero matches—restores your previous winner card cleanly).
2. **Shake Your Phone**: Firm physical shake triggers `devicemotion` acceleration (`> 19 m/s²`, 2s cooldown). Tapping chips or the shake pill requests iOS motion permission early.
3. **Keyboard (`Spacebar` & `Esc`)**: Press `Space` on desktop to spin (safely ignored inside text inputs and on focused buttons/links so `Space` activates the focused control), and press `Esc` to cancel an in-flight search or close dialogs.

### Bookmarking Favorites (`⭐ Starred Places`)
1. Tap **`☆ Star`** on any winning restaurant card to bookmark it locally (`wte_starred_places`, up to **100 spots**, replacing the oldest entry with a toast notice if full).
2. Open **`⭐ Starred (N)`** in the session bar anytime—lists stay synced instantaneously across open browser tabs and installed PWA windows (`storage` event).
3. Copy plain text with Google Maps links, trigger mobile Web Share, download `.csv` (UTF-8 BOM Excel-safe) or `.md`, or tap **Open Google Maps Shortlist** to view up to 20 pins together in Google Maps.

---

## 5. Support Pill & Companion Tools

Tap **`💜 Support`** in the top header (focus-trapped modal) or expand the bottom **Support** drawer for Venmo (`@TonyLTrinh`), PayPal (`paypal.me/Genghis1227`), and Zelle QR codes, Trinhism Labs links, and **support [at] trinhism.com**.
