+++
title = "Payroll Waterfall & Tax Math"
weight = 20
+++

# Payroll Waterfall & Tax Math

The **Bonus Calculator** mirrors standard U.S. supplemental wage payroll sequencing in its reactive `computeBonusScenario()` engine. Every line in the **Bonus Breakdown** table follows the exact calculation order below.

---

## 1. Exact Payroll Formulas

1. **Eligible Bonus Salary**
   $$\text{Eligible Bonus Salary} = \text{Annual Salary} \times \frac{\text{IBP \%}}{100} \times \frac{\text{Personal \%}}{100}$$
   *Performance-adjusted salary base that your Bonus Target % multiplies against. Your regular base paycheck does not change.*

2. **Gross Bonus**
   $$\text{Gross Bonus} = \text{Eligible Bonus Salary} \times \frac{\text{Bonus Target \%}}{100}$$

3. **Traditional 401(k) Clamping & Taxable Bonus**
   $$\text{Requested Trad} = \text{Gross Bonus} \times \frac{\text{Traditional 401(k) \%}}{100}$$
   $$\text{Traditional 401(k)} = \min\left(\text{Requested Trad},\ \max(0,\ \text{Gross Bonus} - \text{Min Taxable for FICA})\right)$$
   $$\text{Taxable Bonus} = \max\left(0,\ \text{Gross Bonus} - \text{Traditional 401(k)}\right)$$
   Pre-tax Traditional 401(k) contributions reduce wages subject to Federal and State supplemental income taxes, while mandatory FICA (`6.20%` SS + `1.45%` Medicare) still applies to your full Gross Bonus. When a high Traditional 401(k) `%` would leave insufficient taxable wages to pay FICA plus income taxes on those remaining wages, `computeBonusScenario()` automatically clamps `Traditional 401(k)` to `maxTradDollars` (`401(k) Clamped` alert).

4. **Two-Tier Federal & State Supplemental Income Taxes** *(applied to Taxable Bonus)*
   $$\text{Federal Supplemental Tax} = \begin{cases} \text{Taxable Bonus} \times 22.0\%, & \text{if } \text{Taxable Bonus} \le \$1{,}000{,}000 \\ (\$1{,}000{,}000 \times 22.0\%) + ((\text{Taxable Bonus} - \$1{,}000{,}000) \times 37.0\%), & \text{otherwise} \end{cases}$$
   $$\text{State Supplemental Tax} = \text{Taxable Bonus} \times \frac{\text{State Tax \%}}{100}$$
   Under IRS Publication 15, employers withhold a flat **22%** Federal rate on supplemental wages up to `$1,000,000` and a mandatory **37%** on excess taxable supplemental wages above `$1,000,000` (`computeFedSuppTax`). Any over- or under-withholding settles against your true marginal income tax bracket when you file your return. *(When State Tax is `0%`, the State Supplemental Tax row is omitted from the table.)*

5. **FICA Payroll Taxes & 2026 IRS Cap Notes** *(applied to Full Gross Bonus)*
   $$\text{Social Security (OASDI)} = \text{Gross Bonus} \times 6.20\%$$
   $$\text{Medicare} = \text{Gross Bonus} \times 1.45\%$$
   > [!IMPORTANT]
   > Pre-tax Traditional 401(k) deferrals **do not reduce FICA wages**. Social Security (`6.20%`) and Medicare (`1.45%`) are always assessed on your full **Gross Bonus**. Note that Social Security stops once combined YTD wages reach the **2026 OASDI wage base (`$184,500`)**, while earned wages above **`$200,000`** incur an additional **`0.9%` Medicare surtax**.

6. **After Taxes & Effective Tax Rate**
   $$\text{Total Taxes} = \text{Federal} + \text{State} + \text{Social Security} + \text{Medicare}$$
   $$\text{After Taxes} = \text{Taxable Bonus} - \text{Total Taxes}$$
   $$\text{Effective Tax Rate \%} = \frac{\text{Total Taxes}}{\text{Gross Bonus}} \times 100$$

7. **Post-Tax Roth 401(k) & Clamping**
   $$\text{Requested Roth} = \text{Gross Bonus} \times \frac{\text{Roth 401(k) \%}}{100}$$
   $$\text{Roth Dollars} = \min\left(\text{Requested Roth},\ \max(0,\ \text{After Taxes})\right)$$
   $$\text{Bonus Take-Home} = \max\left(0,\ \text{After Taxes} - \text{Roth Dollars}\right)$$
   Roth deferrals are calculated as a percentage of **Gross Bonus** and deducted after all taxes are withheld, clamped at `After Taxes` so take-home cash never drops below `$0.00`.

8. **Corporate 401(k) Match & Total Value Retained**
   $$\text{Effective Deferral \%} = \frac{\text{Traditional 401(k)} + \text{Roth Dollars}}{\text{Gross Bonus}} \times 100$$
   $$\text{Corp Match} = \text{Gross Bonus} \times \frac{\min(\text{Effective Deferral \%},\ \text{Corp Match \%})}{100}$$
   $$\text{Total Value Retained} = \text{Bonus Take-Home} + \text{Traditional 401(k)} + \text{Roth Dollars} + \text{Corp Match}$$

---

## 2. Pre-Tax Traditional 401(k) Leverage

Because Federal (`22%`) and State supplemental taxes are computed on `Taxable Bonus` (`Gross Bonus − Traditional 401(k)`), deferring pre-tax dollars shields those contributions from supplemental income withholding up front:

* At **22% Federal** and **0% State** supplemental withholding, deferring **$1.00** into a **Traditional 401(k)** only reduces your net bonus check by **$0.78** (`$1.00 − $0.22`).
* If that deferral captures a dollar-for-dollar **Corporate 401(k) Match**, you receive an immediate **100% employer match return** on top of upfront tax deferral.

---

## 3. Worked Default Scenario Breakdown

Using the calculator's default inputs (**$50,000** salary, **8.0%** target, **100%** IBP, **100%** Personal, **6.0%** Traditional 401(k), **0.0%** Roth 401(k), **6.0%** Corp Match, **0.0%** State Tax):

| Waterfall Item | Rate | After | Diff |
| :--- | :--- | ---: | ---: |
| **Salary** | — | `$50,000.00` | — |
| **Eligible Bonus Salary** | `100%` | `$50,000.00` | `$0.00` |
| **Bonus** | `8.0%` | **`$4,000.00`** | — |
| **Traditional 401(k)** | `6.0%` | `$3,760.00` | `-$240.00` |
| **Federal Supplemental Tax** | `22.0%` | — | `-$827.20` |
| **Social Security** | `6.20%` | — | `-$248.00` |
| **Medicare** | `1.45%` | — | `-$58.00` |
| **After Taxes** | `28.33%` | **`$2,626.80`** | `-$1,133.20` |
| **After Roth 401(k)** | `0.0%` | **`$2,626.80`** | `$0.00` |

* **Gross Bonus**: `$4,000.00` (`65.67% retained`)
* **Your 401(k)**: `$240.00`
* **Corp 401(k) Match**: `$240.00` (`$4,000 × min(6%, 6%)`)
* **Total Value Retained**: **`$3,106.80`** (`$2,626.80 + $240.00 + $240.00`)
