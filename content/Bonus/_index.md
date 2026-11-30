+++
title = "Bonus Calculator"
type = "docdock"
weight = 35
aliases = ["/bonuscalculator/"]
+++

# 💰 Bonus & 401(k) Take-Home Calculator Hub

Welcome to the **Bonus Calculator** documentation space. The **Bonus & 401(k) Take-Home Calculator** is a 100% client-side financial modeling utility built to project exact net bonus cash, payroll tax withholdings, 401(k) deferrals, and corporate matching before payout day.

---

## 💡 What is the Bonus Calculator?

Hosted in Trinhism Labs at [`/app/bonus/`](https://trinhism.com/app/bonus/), the Bonus Calculator models the full U.S. supplemental wage payroll waterfall for annual or discretionary bonuses. Unlike generic gross-to-net estimators, it accounts for both **company (IBP)** and **personal performance modifiers**, models simultaneous **pre-tax Traditional** and **post-tax Roth 401(k)** bonus elections, applies exact statutory Federal (`22%`) and FICA (`6.2%` Social Security + `1.45%` Medicare) payroll rules, and compares net payouts side by side across a `0%–25%` (expandable up to `100%`) deferral sensitivity matrix.

All state is stored exclusively in browser `localStorage` (`trinhism_bonus_calc_v2`) with zero cloud storage, full dark/light theme synchronization, and one-click JSON scenario export/import.

---

## 🌟 Why Use the Bonus Calculator? (Value Proposition)

Bonus paychecks are taxed and matched differently from regular base paychecks. The Bonus Calculator eliminates guesswork by giving you complete formula transparency:

*   🎯 **Performance Modifier Waterfall**: Computes your **Eligible Bonus Salary** (`Annual Salary × IBP % × Personal %`) before applying your **Bonus Target %** so you see exactly how company and individual multipliers scale your payout without altering your regular base salary.
*   🛡️ **Traditional & Roth 401(k) + Match Modeling**: Models pre-tax Traditional deferrals (which reduce Federal and State supplemental withholding), post-tax Roth deferrals (computed on gross bonus and safely clamped so take-home pay never goes negative), and combined corporate matching up to your plan's match ceiling—including an inline **Unclaimed Match** alert with one-click **Capture Full Match**.
*   ⚖️ **Accurate Statutory Federal & FICA Math**: Applies `22%` Federal supplemental withholding and customizable State supplemental tax on taxable wages (after Traditional 401(k)), while accurately applying `6.2%` Social Security and `1.45%` Medicare payroll taxes to your full **Gross Bonus**.
*   📊 **Interactive 0%–25% Comparison Matrix**: Scan how every Traditional 401(k) deferral percentage impacts net take-home cash relative to your active election, `0%`, or max %, and click any row to apply that rate immediately.
*   🔍 **Hover Formula Popovers & `Show Math` Mode**: Hover or focus any hero card or Bonus Breakdown row to inspect the formula, live substituted numbers, and plain-English explanation—or toggle **Show Math** to expand inline equations directly inside the table.
*   💾 **Portable Scenarios & Print Reports**: Export or import scenarios as portable `.json` files or print clean white PDF summaries (`@media print`).

---

## 📚 Documentation Sections

*   🚀 **[Getting Started](/wiki/bonus/getting-started/)**: Configuring the 6 core inputs, expanding the Tax & Match Assumptions drawer, reading Take-Home cards, and acting on Unclaimed Match / Roth Clamped alerts.
*   ⚙️ **[Payroll Waterfall & Tax Math](/wiki/bonus/core-concepts/)**: Exact payroll formulas for Eligible Bonus Salary, Taxable Bonus, Federal/State supplemental taxes, FICA, pre-tax leverage, Roth clamping, corporate match, and a full worked default example.
*   🧠 **[Features, Matrix & FAQ](/wiki/bonus/features-workflows/)**: Using the 401(k) Percent Comparison Matrix, interactive formula tooltips, `Show Math` toggle, JSON backups, print workflows, and pairing with the **[401(k) Optimizer](/wiki/401k/)**.

---

## ⚖️ Important Financial Disclaimer

The Bonus & 401(k) Take-Home Calculator and its associated documentation are provided strictly for **educational and informational modeling purposes only** and do not constitute official financial, investment, tax, or legal advice. Actual payroll withholdings, bonus eligibility rules, Social Security annual wage-base caps, state supplemental rules, and employer match plans vary by company. Always consult a certified financial planner (CFP®), CPA, or your HR/benefits administrator before modifying retirement elections.

---

> 💡 **Try It Live**: Launch the [Bonus & 401(k) Take-Home Calculator](https://trinhism.com/app/bonus/) in your browser, or use the [401(k) Optimizer](/wiki/401k/) to pace your remaining full-year paychecks after your bonus pays out.
