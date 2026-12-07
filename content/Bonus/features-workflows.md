+++
title = "Features, Matrix & FAQ"
weight = 30
+++

# Features, Matrix & FAQ

Beyond the live waterfall calculation, the **Bonus Calculator** provides interactive comparison tools, formula inspection popovers, portable scenario backups, and print-ready reports.

---

## 1. Interactive 401(k) Percent Comparison Matrix

The right-hand panel renders a live sensitivity table scanning **Traditional 401(k)** deferral percentages from **`0%` up to `Max %`** (default `25%`, configurable from `5%` to `100%`), always preserving your active fractional election if you entered a decimal rate (such as `6.5%`):

*   **Click Row to Apply**: Click any row in the matrix to apply that Traditional 401(k) percentage immediately to your active scenario.
*   **Sort Order Toggle (`0% → 25%` / `25% → 0%`)**: Reverse row ordering to scan top-down or bottom-up.
*   **`Diff vs:` Baseline Switcher**: Compare each row's net **Pay After Taxes** against three baselines:
    *   **`Active`**: Delta relative to your currently selected Traditional 401(k) percentage.
    *   **`Max %`**: Delta relative to the highest percentage currently shown in the table.
    *   **`0%`**: Net check difference relative to contributing `0%` to Traditional 401(k).
*   **Inline Row Badges**: Rows automatically display an **`Active`** badge on your current election and a **`Match`** badge on the exact row where `Trad % + Roth %` reaches your **Corp Match %** ceiling.

---

## 2. Hover Formula Popovers & `Show Math` Mode

Two inspection tools let you verify every calculation without leaving the page:

*   **Interactive Hover / Focus Popovers (`[data-calc-tip]`)**: Hover over—or keyboard-focus via `Tab`—`Eligible Salary`, `Corp 401(k) Match`, `Your 401(k)`, `Total Value Retained`, or **any row in the Bonus Breakdown table** to open a floating card displaying:
    *   The symbolic **Formula**
    *   The substituted **Math** for your live numbers
    *   A concise explanation note *(press `Esc` or click outside to dismiss)*.
*   **`Show Math` Toggle Button**: Click **Show Math** in the top-right header of the **Bonus Breakdown** table to expand live inline equations (and the Eligible Bonus Salary note) directly under every row—or click **Hide Math** to collapse them again.

---

## 3. Backups, Print Reports & 401(k) Optimizer Pairing

### JSON Scenario Export & Import
*   **Export**: Downloads a timestamped file named `trinhism-bonus-scenario-YYYY-MM-DD.json` containing all inputs, matrix preferences (`tableMaxPct`, `tableSortOrder`, `tableDiffBaseline`), and UI toggles (`assumptionsOpen`, `showBreakdownMath`).
*   **Import**: Restores any saved JSON scenario file cleanly back into the calculator and browser storage.
*   **Reset to Defaults**: The circular reset icon in the header restores all inputs and table settings to defaults (`$50,000` salary, `8%` target, `6%` Traditional 401(k), `6%` Corp Match).

### Print / Save PDF (`@media print`)
Clicking **Print** invokes a clean light-mode print stylesheet that hides navigation chrome, buttons, and donation cards so only your **Take-Home Figures**, **Bonus Breakdown** table, **Comparison Matrix**, and **Financial Disclaimer** print cleanly.

### Pairing with the 401(k) Optimizer
At the bottom of the workspace, the **Need Full-Year Paycheck Pacing?** bar dynamically tracks your total employee 401(k) bonus deferral and links directly to the **[401(k) Optimizer](/wiki/401k/)** so you can recalibrate your remaining regular paychecks and avoid hitting the annual IRS elective deferral cap early (and losing per-paycheck employer match under non-true-up plans).

---

## 4. Troubleshooting & FAQ

### Why is Federal tax modeled at 22% (and 37% above $1M)?
Under IRS Publication 15, bonuses are categorized as **supplemental wages**, and most employers using the percentage withholding method apply a flat **22%** Federal withholding rate up to `$1,000,000` and a mandatory **37%** rate on taxable supplemental wages exceeding `$1,000,000`. That withholding is only an upfront payroll estimate—any difference between supplemental withholding and your true marginal tax bracket reconciles when you file your annual tax return.

### Why didn't changing Traditional 401(k) % lower my Social Security or Medicare tax?
Traditional 401(k) deferrals are exempt from Federal (and most State) income tax withholding, but **FICA payroll taxes (`6.2%` Social Security + `1.45%` Medicare) still apply to 100% of your Gross Bonus** until YTD wages reach the **2026 Social Security wage-base limit (`$184,500`)** (and note the additional **`0.9%` Medicare tax** applies above `$200,000` in annual wages).

### Why did my Traditional or Roth 401(k) contribution get clamped?
Because **FICA taxes (`7.65%`) apply to 100% of Gross Bonus** even when pre-tax Traditional 401(k) deferrals approach `100%`, the engine enforces two net-pay safety guards:
*   **401(k) Clamped**: Clamps extreme Traditional 401(k) `%` elections (`maxTradDollars`) so remaining taxable pay always covers mandatory FICA plus Federal/State supplemental taxes on those remaining wages.
*   **Roth Clamped**: Clamps post-tax **Roth 401(k)** contributions to your remaining **After Taxes** cash so **Bonus Take-Home** never drops below `$0.00`.

### Is my compensation data sent anywhere?
**No.** All calculations execute purely in client-side JavaScript inside your browser tab, and scenarios only persist in your own browser's `localStorage`.
