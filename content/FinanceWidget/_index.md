+++
title = "FinanceWidget"
type = "docdock"
weight = 20
+++

<p align="center">
  <img src="/wiki/images/financewidget-logo.png" alt="FinanceWidget Logo" width="120" />
</p>

# FinanceWidget (`v1.0.0`) Documentation Hub

Welcome to the **FinanceWidget** documentation space. Built on **WPF (.NET 10)** and **Microsoft Edge WebView2** under the **MIT License**, FinanceWidget is a lightweight desktop utility for Windows 10 and 11 that renders clean, borderless market charts directly on your desktop.

---

## 💡 What is FinanceWidget?

FinanceWidget embeds isolated Microsoft Edge WebView2 containers pointed at Google Finance quote pages. By injecting custom CSS and JavaScript cleanup routines, the app strips away headers, search bars, AI panels, footers, sidebars, and persistent watchlist follow buttons — leaving clean, interactive charts floating borderless on your screen.

---

## 🌟 Why Use FinanceWidget? (Value Proposition)

Keeping multiple browser tabs open just to monitor ticker prices is resource-heavy and visually cluttered. FinanceWidget `v1.0.0` delivers a focused desktop HUD:

*   🖥️ **Distraction-Free Visuals & Aggressive Watchlist Stripping**: Strips Google Finance chrome and hides persistent checkmark/plus watchlist buttons using recursive Shadow DOM traversal and coordinate bounds detection.
*   🔍 **Popular Ticker Lookup**: Browse and add curated top Stocks, ETFs, and Crypto symbols from a modern one-tap ticker lookup dialog without memorizing exchange suffixes.
*   🔄 **Instant Refresh & Tray Foregrounding**: Refresh individual widgets from their title bar or context menu, trigger **Refresh All** from the System Tray, or double-click the tray icon to bring all active widgets to the foreground.
*   📐 **Dynamic Backgrounds & Scroll Correction**: Automatically matches Google's Dark Mode (`#131314`) on Beta or White on Classic, while stabilizing After Hours scroll offsets so X-axis time labels never clip.
*   🔑 **Google Account Sign-In & Persistent Layout**: Sign in inside any WebView2 widget to stabilize Google Finance Beta rendering, and persist tickers, positions, **Keep on Top**, and **Hide Title Bars** state in `%APPDATA%\FinanceWidget\appsettings.json`.
*   🔔 **In-App Release Notes & Update Checker**: Inspect version release notes or check for newer GitHub Releases (`github.com/Genghis1227/FinanceWidget`) straight from any widget or the tray menu.

---

> 💡 **Tip**: Read the [Getting Started with FinanceWidget](/wiki/financewidget/getting-started/) guide to deploy your first widget module onto your desktop in minutes.
