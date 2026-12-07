+++
title = "Core Concepts & Layouts"
type = "docdock"
weight = 20
+++

# Core Concepts & Layouts

Discover how FinanceWidget renders clean widgets and leverages Google Finance's native layout structure.

---

## ⚙️ How It Works

FinanceWidget uses an optimized rendering cycle to display borderless, overlay-free stock charts on your Windows desktop:

```
[FinanceWidget EXE] ──> [WebView2 Runtime Container]
                                 │
                                 ▼
                     [Loads Google Finance URL]
                                 │
                                 ▼
                   [Injects Cleanup CSS & JS DOM Script]
                                 │ (Removes Headers, Sidebars, AI overlays)
                                 ▼
                 [Isolates Chart, Price, and Tabs]
                                 │
                                 ▼
               [Renders Transparent Borderless HUD]
```

### 1. Hardened Shared WebView2 Environment
All widget instances share a single Microsoft Edge WebView2 environment under `%LOCALAPPDATA%\FinanceWidget\WebView2` (allowing execution even from read-only install directories) and are properly disposed when closed. Navigation is strictly locked to HTTPS `www.google.com/finance`, unexpected popups and third-party navigations are blocked, unused WebView2 features (DevTools, host objects, web messages, and autofill) are disabled, and ticker inputs are strictly validated and URL-encoded.

### 2. Debounced `MutationObserver` Cleanup & Watchlist Stripping
Once navigation completes, FinanceWidget injects a debounced **`MutationObserver`** cleanup pass (`v1.1.1`) that eliminates continuous 300ms DOM polling and batches layout reads/writes to minimize idle CPU usage:
*   **Aggressive Watchlist Stripping**: Recursively traverses Shadow DOM trees alongside coordinate bounds detection to strip Google Finance's checkmark/plus watchlist buttons cleanly.
*   **Standard Finance UI Cleanup**: Removes search bars, `#gb` headers, navigation rails, footers, "Overview", "Financials", sidebars, and AI Insights panels, and auto-dismisses persistent overlays on startup.
*   **Dynamic Scroll Correction & Theme-Synced Backgrounds**: Stabilizes layout scroll positioning so After Hours X-axis time labels are never clipped, and automatically syncs widget backgrounds and drag handles to Google Finance's Dark Mode (`#131314`) or Light Mode (`#ffffff`).
*   **Isolates Essential Nodes**: Retains the asset name, current quote price, percentage movement, timeframe controls, and responsive chart canvas.

### 3. Data Refresh, Foregrounding & Atomic Persistence
*   **Manual & Bulk Refresh**: Click the title-bar refresh button on any widget, right-click → **Refresh**, or choose **Refresh All** from the System Tray context menu to reload every widget simultaneously. Double-clicking the tray icon brings all active widgets to the foreground.
*   **Crash-Safe State Persistence**: Tickers, window coordinates, dimensions, **Keep on Top**, and **Hide Title Bars** settings persist via crash-safe atomic writes to:
    `%AppData%\FinanceWidget\appsettings.json`

---

## 📖 Glossary

*   **Layout Container**: The visual container border in WPF that holds the WebView2 element, managed by standard sizing grip components (`ResizeMode="CanResizeWithGrip"`).
*   **Chrome Window Styling**: A WPF mechanism (`WindowStyle="None"`) that replaces standard Windows title bars and borders with transparent, borderless, custom drag handles.
*   **Edge WebView2**: A developer control that allows embedding web technologies (HTML, CSS, and JavaScript) into native applications using the Microsoft Edge Chromium rendering engine.
