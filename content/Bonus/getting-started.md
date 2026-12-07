+++
title = "Getting Started"
weight = 10
+++

# Getting Started with the Bonus Calculator

This guide walks through configuring your salary, bonus target, performance modifiers, 401(k) elections, and payroll assumptions in the **Bonus & 401(k) Take-Home Calculator**.

---

## 1. Launching & Local Privacy

1. Open **[https://trinhism.com/app/bonus/](https://trinhism.com/app/bonus/)** in any desktop or mobile browser.
2. There are **no accounts, logins, or server calls**. Your active numbers save automatically to browser `localStorage` under `trinhism_bonus_calc_v2`.
3. Every change updates the Take-Home hero card, Bonus Breakdown waterfall, and Comparison Matrix instantaneously in real time.

---

## 2. The 6 Core Variables

In the **Variables** card, enter the 6 primary inputs matching your compensation statement and 401(k) election portal:

| Field | Range | Default | Purpose |
| :--- | :--- | :--- | :--- |
| **Annual Salary ($)** | `$0` – `$5,000,000` | `$50,000` | Your annual gross base salary prior to bonus multipliers. |
| **Bonus Target (%)** | `0%` – `300%` | `8.0%` | Your target bonus percentage multiplied against **Eligible Bonus Salary**. |
| **IBP / Company (%)** | `0%` – `500%` | `100%` | Company / Incentive Bonus Plan (IBP) funding multiplier (e.g., `120%` for above-plan corporate performance). |
| **Personal (%)** | `0%` – `500%` | `100%` | Individual performance rating or mid-year proration multiplier. |
| **Traditional 401(k) (%)** | `0%` – `100%` | `6.0%` | Pre-tax Traditional 401(k) percentage withheld from your gross bonus. |
| **Roth 401(k) (%)** | `0%` – `100%` | `0.0%` | Post-tax Roth 401(k) percentage computed on your gross bonus and deducted after taxes. |

In the top-right header of the **Variables** card, **Eligible Salary** updates live (`$50,000` at default `100% × 100%` modifiers). Hovering or focusing that indicator opens its formula popover.

---

## 3. Customizing the Tax & Match Assumptions Drawer

Below the 6 core fields sits a collapsible **Assumptions** bar (`Assumptions: 6% Match • 0% State • Locked: 22% Fed, 6.2% SS, 1.45% Med`). Click **Customize** to expand it:

*   **Corp Match (%)** (`0%` – `100%`, default `6%`): Maximum percentage of your gross bonus that your employer matches based on your combined Traditional + Roth 401(k) deferral rate.
*   **State Tax (%)** (`0%` – `50%`, default `0%`): Optional flat state supplemental income tax rate withheld on taxable bonus wages (after Traditional 401(k) deferrals).
*   **Reset**: Restores `Corp Match` (`6%`) and `State Tax` (`0%`) back to defaults without wiping your salary or bonus variables.
*   **Locked Statutory Federal & FICA Rates**: Read-only reminder that Federal supplemental withholding (`22%` up to `$1,000,000` / `37%` above `$1,000,000`), Social Security (`6.2%`, 2026 wage base `$184,500`), and Medicare (`1.45%`, plus `0.9%` Additional Medicare above `$200,000`) follow IRS payroll rules.

---

## 4. Reading the Take-Home Card & Smart Alerts

The **Take-Home Figures** card highlights your key outcomes at a glance:

*   **Bonus Take-Home**: Net cash deposited to your bank account after Traditional 401(k), Federal/State/FICA taxes, and post-tax Roth 401(k).
*   **Gross Bonus & `% retained`**: Total earned bonus before deductions (`Eligible Bonus Salary × Bonus Target %`) alongside the percentage retained as take-home cash.
*   **Corp 401(k) Match**: Employer matching dollars earned on the bonus.
*   **Your 401(k)**: Combined employee Traditional + Roth 401(k) contribution from this bonus check.
*   **Total Value Retained**: `Bonus Take-Home + Your 401(k) + Corp Match` — your total economic wealth kept across cash and retirement accounts.

### Built-In Guardrail Alerts
*   ⚠️ **Unclaimed Match Alert**: Appears automatically whenever `Gross Bonus > 0`, `Corp Match > 0`, and your combined Traditional + Roth deferral is below the corporate match ceiling. Click **Capture Full Match** to automatically adjust Traditional 401(k) `%` to `max(0, Corp Match % − Roth %)`.
*   🛡️ **Net-Pay Floor Alerts (`401(k) Clamped` & `Roth Clamped`)**:
    *   **401(k) Clamped**: If an ultra-high Traditional 401(k) percentage leaves too little taxable pay to cover mandatory FICA (`6.2%` SS + `1.45%` Medicare) and supplemental income taxes, the engine clamps `Traditional 401(k)` to `maxTradDollars` and explains the capped dollar/percentage amount.
    *   **Roth Clamped**: If your requested post-tax Roth 401(k) dollar amount exceeds your remaining **After Taxes** cash, the engine clamps Roth dollars to prevent negative take-home pay.
