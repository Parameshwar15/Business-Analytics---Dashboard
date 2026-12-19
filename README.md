# Business-Analytics---Dashboard
# Sales Intelligence Dashboard

A six-tab sales dashboard built from a cleaned sales model. It shows delivered revenue and margin, compares products, customers, states, and salespeople, and ends with a short list of follow-up actions.

**Live view:** [file:///C:/Users/Parmesh/OneDrive/Desktop/Courses%20&%20Certificates/Business%20Analytics%20Project/Sales%20Dashboard/neon-sales-dashboard.html]

---

## What it does

Sales data usually sits across a fact table and several lookup tables. Getting a quick answer like "which category is squeezing margin?" means jumping between sheets. This dashboard joins those tables and puts the answers on one screen, so a manager can start with the overall picture and drill into a specific segment.

I used the workbook's documented quality rules throughout:

- Only delivered, non-cancelled orders count toward revenue and profit.
- Cancelled orders stay in the data, so cancellation rates can still be measured.
- Processing and Shipped orders are treated as open pipeline, not as sales.
- Eight records where profit was higher than revenue are excluded, using the exact order IDs from the quality log.

## Snapshot numbers

| Measure | Value |
|---|---|
| Source rows (one per order) | 8,348 |
| Delivered orders used for totals | 5,448 |
| Net revenue | ₹8.38 Cr |
| Gross profit | ₹1.50 Cr |
| Gross margin | 17.9% |
| Open pipeline (Processing + Shipped) | 2,485 |
| Cancelled orders | 415 |

The data covers January 2025 to August 2026. 2026 is a partial year, so I avoid comparing it to full-year 2025.

## The six tabs

- **Pulse:** headline KPIs and the recent monthly pattern.
- **Revenue:** monthly trend, category margins, salesperson profit, average order value.
- **Product:** category and product mix, revenue, units, and margin.
- **Customer:** account-level revenue, profit, order count, and margin.
- **Geography:** state and region comparisons, plus salesperson views.
- **What to do next:** prompts that update with the active filters.

Global filters cover date, region, state, category, salesperson, and order status. Each tab has five chart panels, and each panel pairs a question with a one-line insight and a red alert when a threshold is crossed.

## What I found

- **Furniture has the lowest category margin at 16.6%.** It's still above the 15% floor, so I'd frame this as a margin to protect, not a breach.
- **East has 47 cancellations out of 610 orders (7.7%),** close to the 8% alert. The data shows where the signal is, but not why it's happening.
- **2,485 orders are open.** There's no order-age field, so I can't say how many are overdue. I'd start by checking age and delivery dates.

## How it's built

- A single standalone HTML file with the source rows embedded as JSON.
- Charts are drawn in SVG in the browser, so there are no external chart libraries.
- The joins and filters run in the browser.
- The workbook keeps a star-schema-style layout: one sales fact table with five many-to-one links to customer, product, geography, salesperson, and date dimensions.

## Limitations

- This is a static snapshot. The "LIVE MODEL" label is visual only. Updating the data means rebuilding the file.
- The workbook has no currency field. I've labelled amounts in INR based on the India geography. This should be confirmed before external use.
- Target values range from 0.2x to 11x actual, so I haven't treated target attainment as a formal KPI until the grain is confirmed.
- The dashboard describes outcomes. It doesn't prove causes.

## What I'd improve next

- Add order aging and promised delivery dates.
- Confirm currency and target definitions with the data owner.
- Keep open and cancelled KPIs visible when the status filter is set to delivered-only.
- Add a refresh process and automated reconciliation checks against the source totals.

## Skills this project covers

- **Data modelling:** joining fact and dimension tables on keys, and checking cardinality.
- **Data cleaning:** applying a documented quality log, rebuilding cost from revenue and profit, and handling exceptions and partial periods.
- **Financial metrics:** net revenue, gross profit, gross margin, cancellation rate, and open pipeline, with clear definitions for each.
- **Dashboard design:** turning business questions into chart panels, writing insight lines, and setting alert thresholds.
- **Front-end work:** HTML, CSS, and vanilla JavaScript, with SVG charts and responsive layouts.
- **Communication:** writing findings as recommendations, and stating what the data can and can't support.
