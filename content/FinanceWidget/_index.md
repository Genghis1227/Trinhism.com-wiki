+++
title = "FinanceWidget"
type = "docdock"
weight = 20
+++

<p align="center">
  <img src="/wiki/images/financewidget-logo.png" alt="FinanceWidget Logo" width="120" />
</p>

# FinanceWidget (`v1.1.1`) Documentation Hub

Welcome to the **FinanceWidget** documentation space. Built on **WPF (.NET 10)** and **Microsoft Edge WebView2** under the **MIT License**, FinanceWidget is a lightweight desktop utility for Windows 10 and 11 that renders clean, borderless market charts directly on your desktop.

---

## 💡 What is FinanceWidget?

FinanceWidget embeds hardened Microsoft Edge WebView2 containers pointed at Google Finance (`https://www.google.com/finance`) quote pages. Using a **debounced `MutationObserver`** (zero continuous 300ms DOM polling), the app strips away headers, search bars, AI panels, footers, sidebars, and persistent watchlist follow buttons — leaving clean, interactive charts floating borderless on your screen.

---

## 🌟 Why Use FinanceWidget? (Value Proposition)

Keeping multiple browser tabs open just to monitor ticker prices is resource-heavy and visually cluttered. FinanceWidget `v1.1.1` delivers a focused, secure desktop HUD:

*   🖥️ **Clean Standard Finance UI & Aggressive Watchlist Stripping**: Replaces legacy Classic/Beta splits with unified cleanup of "Overview", "Financials", sidebars, AI Insights, and checkmark/plus watchlist buttons using recursive Shadow DOM traversal and coordinate bounds detection.
*   🔍 **Popular Ticker Lookup**: Browse and add curated top Stocks, ETFs, and Crypto symbols from a modern one-tap ticker lookup dialog without memorizing exchange suffixes.
*   🔐 **Dedicated Google Sign-In Window & Hardened WebView2 (`v1.1.1`)**: Authenticate via a clean **Sign in to Google** popup accessible from any widget or the tray icon (which closes automatically and refreshes all charts), protected by strict `www.google.com/finance` navigation checks, popup blocking, and disabled DevTools/autofill.
*   🔄 **Instant Refresh & Tray Foregrounding**: Refresh individual widgets from their title bar or context menu, trigger **Refresh All** from the System Tray, or double-click the tray icon to bring all active widgets to the foreground.
*   📐 **Theme-Synced Backgrounds & Scroll Correction**: Automatically matches widget backgrounds and drag handles to Google Finance's active Dark Mode (`#131314`) or Light Mode (`#ffffff`), while stabilizing After Hours scroll offsets so X-axis time labels never clip.
*   💾 **Atomic State Persistence & Release Updater**: Saves tickers, positions, **Keep on Top**, and **Hide Title Bars** state atomically to `%APPDATA%\FinanceWidget\appsettings.json`, with built-in release notes and GitHub update checks (`github.com/Genghis1227/FinanceWidget`).

---

> 💡 **Tip**: Read the [Getting Started with FinanceWidget](/wiki/financewidget/getting-started/) guide to deploy your first widget module onto your desktop in minutes.
