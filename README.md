# Royal Trump Enterprises: Sales Intelligence Dashboard (Excel)

An Excel business-intelligence workbook for a cyber café in Nairobi, Kenya. It turns a hand-kept daily sales log into a structured system with a data-entry sheet, automatic categorisation, pivot summaries and a KPI dashboard. The café offers printing, photocopying, lamination, e-Citizen and government services, licence renewals and insurance.

**Status:** Module 1 (sales intelligence) is a working prototype on three weeks of data (12 January – 2 February 2026). Styling and some category edge cases are still in progress.

## The problem

Sales were logged by hand with inconsistent service names. Rent, owner withdrawals and personal spending were mixed in with sales, and there was no way to see trends or top services.

## How the workbook works

```
DATA_INPUT  ──►  LOOKUPS (VLOOKUP: service → category)  ──►  RAW_DATA  ──►  PIVOT_TABLES  ──►  DASHBOARD
 date, service,                                               (formulas pull     by category,      KPI cards
 amount                                                        each input row)   service, day…     + 4 charts
```

| Sheet | Purpose |
|---|---|
| `DATA_INPUT` | Daily entry: date, service, amount and payment method. The category fills in automatically with `VLOOKUP` against `LOOKUPS`. |
| `LOOKUPS` | Service-to-category mapping (17 categories) |
| `RAW_DATA` | Full transaction log. Each row links to a `DATA_INPUT` row and adds the day, month and week number. |
| `PIVOT_TABLES` | Revenue by date, service, category, month, week and day of the week |
| `DASHBOARD` | KPI cards (total revenue, transactions, average sale and highest sale) and four pivot charts |
| `EDA` | KPI formulas (`SUM`, `COUNTIF`, array `MAX`) feeding the dashboard cards |
| `DATA_QUALITY` | Log of the cleaning: 70 blank separator rows removed, duplicates checked |
| `README`, `SETTINGS` | In-workbook notes and reserved configuration |

## Results so far (12 January – 2 February 2026)

From the current `RAW_DATA`:

| Metric | Value |
|---|---|
| Recorded sales | KES 75,463 across 577 transactions |
| Average sale | KES 131 |
| Trading days | 20 |

| Category | Revenue (KES) | Transactions |
|---|---|---|
| Printing | 20,343 | 243 |
| DL & Licensing | 14,230 | 26 |
| Photocopying | 11,545 | 94 |
| Other Services | 6,750 | 37 |
| Government Services | 5,860 | 15 |
| Insurance | 4,995 | 89 |

- **Printing and photocopying** are the volume business: 337 of 577 transactions.
- **Licensing and government services** bring in high value per transaction: 41 transactions earned KES 20,090, an average of about KES 490.
- KES 535 tagged *Personal / Non-Business* is still inside the revenue total and should be excluded.

## Known issues (being fixed)

- **Pivot tables need a refresh.** Their saved totals (KES 132,836) predate the latest re-tagging, so the dashboard charts and the KPI cards (KES 75,463) disagree until you run **Data → Refresh All**.
- **The KPI formulas use fixed ranges** (`RAW_DATA!E2:E873`). `RAW_DATA` links to input rows up to row 1,640, so later entries would be missed.
- The category summary in `EDA` is typed in, not calculated, so it doesn't update.

## Roadmap

- Fix the issues above and finish the dashboard styling
- Reduce "Other Services" entries with more lookup mappings
- **Module 2:** financial dashboard covering expenses, profit and budget
- **Module 3:** credit management covering customer credit and debts
- Automated weekly summaries

## Tools

Microsoft Excel: `VLOOKUP`, `IFERROR`, `SUMIFS`/`COUNTIFS`, array formulas, PivotTables, PivotCharts and a macro-enabled workbook (`.xlsm`).

## Author

**Doreen Wathimu Gitari**, Data Analyst · [GitHub](https://github.com/Love-Reen)
