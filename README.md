# Retail Demand Planning: Discounts, Seasonality and 2026 Scenarios

Two Tableau dashboards built on anonymized retail invoice data from 2023 to 2025. It shows how sales, discounting and basket size changed, when demand peaks, and what 2026 could look like under low, base and high scenarios.

**Interactive dashboard:** [https://public.tableau.com:9443/views/RetailDemandPlanningDiscountsSeasonalityand2026Scenarios/OwnerSummary?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link]

![Owner summary dashboard](dashboards/owner_summary.png)

## Objectives

1. Show how net sales, orders and discounting changed from 2023 to 2025.
2. Identify when demand peaks through the year.
3. Give a 2026 planning range for stock and staffing.
4. Point the sales manager to the discount and basket-size actions that matter most.

## Key findings

**Growth**
- Net sales rose from $276.5K in 2023 to $196.2K in 2024, then to $353.6K in 2025 (rescaled values). 2025 is up 80% on 2024.
- December is the highest month in each year, so stock and staffing need to be ready before it arrives.

**Orders and basket size**
- Orders rose 94% in 2025, to 11,798.
- Average order value fell 7.1%, to $30.18.
- Orders under $40 made up 56.5% of sale orders in 2023, 62.0% in 2024 and 59.5% in 2025.

**Discounting**
- The discount rate fell from 25.4% in 2023 to 20.9% in 2024 and 17.1% in 2025.
- The share of orders with a discount fell from 64.4% to 60.2% and then to 49.0%.

**Refunds**
- Refunds were 0.69%, 0.52% and 0.70% of sale orders in 2023, 2024 and 2025. They stayed under 1% in every year.

**2026 scenarios**
- Low: $357.9K. Base: $410.6K. High: $496.8K.
- Each scenario applies growth rates from earlier periods to the 2025 months, so the range shows how far the plan could move.

## Dashboards

| Page | Audience | Contents |
| --- | --- | --- |
| Owner summary | Business owner | 2025 KPI tiles, monthly net sales by year, 2026 scenario range, three decisions to review |
| Where to act | Sales manager | Discount rate and share of discounted orders, order value band mix, refund rate, three actions with alerts |

The action cards on the manager page show a live status. An alert is triggered when:
- the discount rate is above 17.1%, the 2025 level,
- the share of orders under $40 is higher in 2025 than in 2024, or
- December 2026 actual net sales are below the Base scenario.

## Data

| File | Contents |
| --- | --- |
| `data/orders_clean_public.csv` | One row per invoice: anonymized order ID, date and time parts, location, order type, net sale band, discount and refund flags, gross sales, discount and net sales |
| `data/monthly_scenarios_public_v2.csv` | Monthly net sales by series (Actual, Low, Base, High) and forecast period |

**Notes on the data**
- The source is anonymized invoice exports from a retailer with two locations. Locations are labeled A and B.
- Values are rescaled for public release. Use them for trends and proportions, not as real sales totals.
- No customer information is included.

## Method

1. Parsed the source exports, which were saved as an XML spreadsheet.
2. Treated subtotals as net of discount, with gross sales equal to subtotal plus discount.
3. Classified rows with zero or negative subtotals as zero-value orders or refunds.
4. Grouped order values into bands: under $20, $20 to $39.99, $40 to $59.99, $60 to $99.99 and $100 and over.
5. Flagged five discount anomalies in the data.
6. Built scenario lines from growth rates seen in earlier periods.

## Design choices

- **Color:** a teal palette for the dashboards. Each year has its own color, and the 2025 series is the darkest, so the latest year stands out.
- **Headlines:** each section headline states the finding, and the takeaway box beside each chart gives the context.
- **Labels:** chart titles name the measure and the unit, and axis labels are shown once per chart.

## Limitations

- Three years of data is a short window. Seasonal patterns are based on three Decembers.
- The scenarios are planning ranges, not forecasts. They depend on the growth rates chosen.
- Rescaled values show trends and proportions. They do not show real revenue.

## Repository contents

```
retail-demand-planning-tableau/
├── README.md
├── .gitignore
├── data/
│   ├── orders_clean_public.csv
│   └── monthly_scenarios_public_v2.csv
└── dashboards/
    └── owner_summary.png
```

## Reproduce the dashboards

1. Open Tableau Desktop or Tableau Public.
2. Connect to `data/orders_clean_public.csv` and `data/monthly_scenarios_public_v2.csv`.
3. Relate the two files on the month field, using `Month Start` and `Month`.
4. Build the sheets as listed under Dashboards.

## Tools

Tableau Public for the dashboards. Data prepared with Python.
