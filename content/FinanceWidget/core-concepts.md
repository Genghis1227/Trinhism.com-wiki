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

### 1. WebView2 Sandbox Environment
Each widget you spawn runs inside an isolated Microsoft Edge WebView2 runtime process. The container loads the official Google Finance page for your target ticker (e.g., `https://www.google.com/finance/quote/AAPL:NASDAQ`).

### 2. DOM Injection, Watchlist Stripping & UI Cleanup
Once page navigation completes, FinanceWidget executes an adaptive cleanup script tuned for both Classic and Beta Google Finance views:
*   **Aggressive Watchlist Stripping**: Recursively traverses Shadow DOM trees alongside coordinate bounds detection to strip Google Finance's checkmark/plus watchlist buttons cleanly.
*   **Structural & Overlay Cleanup**: Removes search bars, `#gb` headers, navigation rails, footers, "Overview", "Financials", and AI Insights panels, and auto-dismisses persistent overlays on startup.
*   **Dynamic Scroll Correction & Theme Sync**: Stabilizes layout scroll positioning so After Hours X-axis time labels are never clipped, and matches widget backgrounds to Google's Dark Mode (`#131314`) for Beta or clean White for Classic.
*   **Isolates Essential Nodes**: Retains the asset name, current quote price, percentage movement, timeframe controls, and responsive chart canvas.

### 3. Data Refresh, Foregrounding & State Persistence
*   **Manual & Bulk Refresh (`v1.0.0`)**: Click the title-bar refresh button on any widget, right-click → **Refresh**, or choose **Refresh All** from the System Tray context menu to reload every widget simultaneously. Double-clicking the tray icon brings all active widgets to the foreground.
*   **State Persistence**: Tickers, window coordinates, dimensions, **Keep on Top**, and **Hide Title Bars** settings write locally to:
    `%AppData%\FinanceWidget\appsettings.json`

---

## 📖 Glossary

*   **Layout Container**: The visual container border in WPF that holds the WebView2 element, managed by standard sizing grip components (`ResizeMode="CanResizeWithGrip"`).
*   **Chrome Window Styling**: A WPF mechanism (`WindowStyle="None"`) that replaces standard Windows title bars and borders with transparent, borderless, custom drag handles.
*   **Edge WebView2**: A developer control that allows embedding web technologies (HTML, CSS, and JavaScript) into native applications using the Microsoft Edge Chromium rendering engine.
