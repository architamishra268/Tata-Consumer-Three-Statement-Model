# Tata Consumer Products: Three-Statement Financial Model (FY22–FY26 actuals, FY27–FY29 forecast)

An integrated Income Statement, Balance Sheet and Cash Flow model for Tata Consumer Products Ltd, built in Excel from five years of historical data, with a three-year forecast, ratio analysis and a one-page dashboard.

![Dashboard overview](images/dashboard_page1.png)
![Dashboard charts](images/dashboard_page2.png)

## 1. Project objective
- Build a fully linked three-statement model where changing one assumption updates the income statement, balance sheet, cash flow and dashboard.
- Understand what drives Tata Consumer's growth, margins, working capital and returns, and project FY27–FY29.
- Practise model auditing: find and fix errors in my own work.

## 2. How I collected the data
- Historical income statement, balance sheet and cash flow figures for FY2021-22 to FY2025-26 were taken from Tata Consumer Products' published consolidated financial statements (annual reports / exchange filings).
- PPE, intangible and right-of-use asset movements came from the notes to the financial statements; FY21 closing balances were used to compute FY22 average working capital.
- Everything is logged in the `01_Source_log` sheet and reconciled with the checks in `09_Checks`.

## 3. What I did
- Entered and structured 5 years of historical statements, including a detailed balance sheet.
- Set up `05_Assumptions`: revenue growth inputs (12% / 11% / 10%) and rolling 5-year averages for cost ratios, other income, finance cost, tax rate and capex.
- Forecast the income statement, balance sheet and cash flow (FY27–FY29), driven by inventory, receivable and payable days.
- Built a fixed asset schedule (PPE, CWIP, intangibles, right-of-use assets and lease liability) that feeds D&A and the balance sheet.
- Added integrity checks (balance sheet balances, cash flow reconciles, cash ties to the balance sheet).
- Calculated growth, profitability, liquidity, leverage, working-capital and return ratios (ROE, ROCE, cash conversion cycle).
- Designed a dashboard with KPI cards, snapshot tables and six charts, all formula-linked to the model.

## 4. Problems I faced
After finishing the model I audited it line by line and found:
1. The cash reconciliation check pointed at blank cells, so it could never fail.
2. Payables turnover was typed-in text that contradicted payable days.
3. Inventory and receivable days in the forecast were hardcoded (about 65 days vs 89–116 historically), creating an unrealistic one-off ₹1,183 cr cash inflow in FY27.
4. Historical EBIT and EBITDA included exceptional items, while the forecast excluded them.
5. The FY24 intangible assets roll-forward did not foot (additions were a copy of the previous year), and some formula rows had typed values.

## 5. How I fixed them
- Re-pointed the cash check to compare cash-flow closing cash with balance sheet cash.
- Replaced typed turnover values with `=365/Payable days`.
- Replaced hardcoded days with the same rolling 5-year average used by every other driver.
- Redefined historical EBIT to start from profit before exceptional items.
- Corrected the intangibles roll-forward so it reconciles to the balance sheet, and converted typed totals to `SUM` formulas.
- Documented each change in `13_Review_Log` and in cell comments.

## 6. Results and impact
| Metric | FY26 (actual) | FY29E (forecast) |
|---|---|---|
| Revenue (₹ cr) | 20,290 | 27,748 |
| EBITDA margin | 13.8% | 14.2% |
| PAT (₹ cr) | 1,547 | 2,419 |
| ROE | 6.9% | 8.5% |
| ROCE | 8.9% | 10.2% |

- Revenue grew at a 13.0% CAGR over FY22–FY26; the forecast tapers growth to 10% by FY29E.
- Fixing the working-capital hardcodes moved the FY27 cash conversion cycle from -4 to +35 days and FY27 closing cash from ₹5,637 cr to ₹4,231 cr, a far more realistic picture for a food and beverage company.
- All balance sheet, cash flow and cash reconciliation checks pass, and the model has no formula errors.
- Low leverage (debt-to-equity 0.09x) but modest returns, because roughly ₹19,000 cr of the asset base is goodwill and intangibles from acquisitions.

## Limitations and next steps
- The forecast assumes no dividends, no debt repayment and no lease principal payments, so cash builds up. Next step: add a dividend payout assumption and debt schedule.
- Share of associates and exceptional items are not forecast.
- Next step: add a DCF valuation and scenario (base / bull / bear) switch.

## Files
- `Tata_Consumer_Three_Statement_Model.xlsx`: the full model (start at `00_Cover` and `12_Dashboard`)
- `images/`: dashboard screenshots
