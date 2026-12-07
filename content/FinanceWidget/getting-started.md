+++
title = "Getting Started with FinanceWidget"
type = "docdock"
weight = 10
+++

# Getting Started with FinanceWidget

**FinanceWidget** is a lightweight, borderless Windows desktop widget manager that displays clean, real-time stock, ETF, and market index charts powered by Google Finance. It provides a visual, at-a-glance dashboard directly on your home screen to track your favorite financial assets and market trends.

---

## 🛠️ Prerequisites

To run FinanceWidget and configure your visual trackers, ensure you have:

*   **Operating System**: Windows 10 or Windows 11 (x64 architecture).
*   **System WebView2**: [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) installed (pre-installed on Windows 11 and up-to-date Windows 10 devices).
*   **Google Account (Optional)**: Use **Sign in to Google** from any widget or the system tray to open the dedicated sign-in window and persist your authenticated session.
*   **Google Finance Format Tickers**: Tickers must be entered in the exchange-prepended format (e.g. `SCHD:NYSEARCA` or `JEPQ:NASDAQ`).

---

## 🚀 Quick Start Guide

Follow these four steps to deploy your first widget module onto your desktop and begin tracking your metrics:

### Step 1: Install and Launch
1.  Download the latest release ZIP from the **[GitHub Releases](https://github.com/Genghis1227/FinanceWidget/releases)** page.
2.  Extract the archive to a local folder (e.g., `C:\Users\<Username>\FinanceWidget\`).
3.  Double-click `FinanceWidget.exe` to launch the `.NET 10` / WPF desktop app.

> [!NOTE]
> **Windows SmartScreen warning**: Since this application is an open-source MIT project and is not signed with a commercial developer certificate, click **"More info"** and then **"Run anyway"** on the Windows alert dialog.

### Step 2: Access the System Tray Controller
FinanceWidget runs quietly in the background to keep your taskbar clean:
1.  Locate the FinanceWidget icon in your **Windows System Tray** (bottom right, near the clock).
2.  Right-click the tray icon to **Add New Widget**, **Refresh All**, toggle **Hide Title Bars**, view **Release Notes**, or **Check for Updates**. Double-click the tray icon anytime to bring all open widgets to the foreground.

### Step 3: Deploy Your First Ticker Widget
1.  Right-click the system tray icon and select **Add New Widget**.
2.  Pick from the **Popular Ticker Lookup** (clickable curated Stocks, Crypto, and ETF suggestions) or enter any ticker symbol manually:
    *   *Example (Stocks)*: `AAPL:NASDAQ` (Apple Inc.)
    *   *Example (ETFs)*: `SPY:NYSEARCA` (SPDR S&P 500 ETF Trust)
    *   *Example (Indices)*: `.INX:INDEXSP` (S&P 500 Index)
    *   *Example (Crypto)*: `ETH-USD` (Ethereum to USD)
3.  Click **Add** or press **Enter** to spawn your chart widget.

### Step 4: Position and Configure the View
1.  **Move & Resize**: Drag the widget by the gray top handle (or the top 20px interactive strip when title bars are hidden) and resize from any edge or the bottom-right corner.
2.  **Keep on Top & Borderless HUD**: Right-click any widget to pin **Keep on Top**, select **Refresh** (or use the title-bar refresh button), or check **Hide Title Bars** from the tray menu for a clean, graph-only overlay.
3.  **Sign in to Google**: Right-click any widget or the system tray icon and choose **Sign in to Google** to authenticate in a clean, dedicated sign-in window. Once sign-in completes, the window closes automatically and refreshes all open widgets with your session.

> [!TIP]
> All widget configurations (window position, dimensions, ticker target, and layout options) are saved automatically to your local state files.
