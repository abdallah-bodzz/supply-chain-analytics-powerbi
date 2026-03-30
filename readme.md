# Supply Chain Analytics in Power BI — Case Study

A 3-page Power BI tool built to answer one of the most common decisions in manufacturing operations: **should we make this part ourselves, or buy it from a supplier?** The report combines supplier quote data with internal manufacturing costs into an interactive model that updates dynamically as volume assumptions change.

Built as part of the [Supply Chain Analytics in Power BI](https://www.datacamp.com/courses/case-study-supply-chain-analytics-in-power-bi) case study on DataCamp.

---

## The Problem

A manufacturer sources 9 parts across two machine types (Lathe23, 3D Printer79). For each part, multiple suppliers have submitted quotes at different price breaks. Internally, the company has existing capacity on both machines with known unit costs and non-recurring expenses (tooling, setup, etc.).

The model needs to answer, at any given production volume: who is the cheapest supplier for each part, and does buying from them beat the cost of making it in-house?

---

## Dashboard Pages

### Page 1 — Quote Analysis (Supplier Cost Overview)

- **Lowest Cost Supplier** KPI card — dynamically updates based on Part Number and Volume slicers
- At the default view: **Expellio** is identified as the lowest cost supplier at **94.03%** of total cost
- Quote detail table (sample at Volume = 1000):

| Quote ID | Part | Supplier | Volume | Unit Cost |
|---|---|---|---|---|
| 8M5R1H6G | P0706 | UCell, We Make | 1000 | $1.51 |
| 3Z6F8J2X | P0706 | Ringo Nova | 1000 | $1.33 |
| 7Q2K3D5R | P0706 | Widgetmakers, Inc | 1000 | **$1.26** |
| 4K6J7N5S | P0706 | Expellio | 1000 | $2.00 |
| 9J5N7K2X | P0380 | Widgetmakers, Inc | 1000 | $0.22 |
| 3Z5W7G8C | P0380 | Widgetmakers, Inc | 2000 | $0.15 |
| 2P7L3W5C | P0380 | Widgetmakers, Inc | 5000 | $0.13 |
| 9K5B8J6Q | P0380 | UCell, We Make | 5000 | $0.13 |

- **Total quoted cost (all suppliers, all parts):** $2,926.76
- **Unit Cost by Volume** line chart — all four suppliers, showing cost curves from 0–100K units
  - All suppliers converge toward ~$100 unit cost as volume scales past 20K
  - Steep cost drop in the 0–20K range for all
- **Non-Recurring Expenses by Volume** line chart — tooling/setup costs per supplier across volume bands
  - Non-recurring costs rise to $0.2M–$0.4M range at high volumes
  - Widgetmakers and UCell track highest at scale

Parts covered: P0380, P0604, P0622, P0706, P0914, P1010 (filterable by slicer)
Volume tiers: 1K, 2K, 5K, 10K, 20K, 50K (filterable by slicer)

---

### Page 2 — Scenario Planner (Suppliers)

- **Scenario Volume** slider — adjustable from 0 to 100K (example: 19,500 units)
- At 19,500 units:
  - Non-recurring expenses: **$2,373.92**
  - Lowest Cost Supplier: **Expellio**
- Full quote scenario table at the selected volume — showing Buy Scenario Full Cost and non-recurring expense per quote across all parts and suppliers
- Sample entries at volume 19,500:

| Part | Supplier | Buy Scenario Full Cost | Non-recurring |
|---|---|---|---|
| P0622 | Ringo Nova | $417,112.37 | $1M range |
| P0914 | UCell, We Make | $939,304.02 | $2M range |
| P1010 | Widgetmakers, Inc | $1,219,261.03 | $8M range |
| P1010 | UCell, We Make | $1,007,774.97 | $8M range |
| P0380 | Widgetmakers, Inc | $12,881.09 | $9M range |

- **Buy Scenario Full Cost by Scenario Volume and Supplier** line chart — shows how total cost evolves across volume bands for each of the four suppliers
  - All four converge and flatten after ~40K units
  - The 19,500-unit reference line is marked on the chart
  - Expellio remains competitive across the full range

---

### Page 3 — Make versus Buy Decision

Scenario Volume: **40,000 units**

**Manufacturing capacity table** — existing capacity and additional units that can be produced per run:

| Part | Name | Machine | Existing Capacity | Unit Capacity | Additional |
|---|---|---|---|---|---|
| P0380 | Stepner | Lathe23 | 51,007 | — | 20,963 |
| P0604 | Grotop | 3D Printer79 | 476 | — | 1,072 |
| P0622 | Inperfusionator | Lathe23 | 240,000 | — | 1,000 |
| P0706 | Porlity | 3D Printer79 | 1,854 | — | 1,141 |
| P0914 | Chattlecrat | Lathe23 | 240,000 | — | 1,000 |
| P1010 | Bewpittros | Lathe23 | 39,273 | — | 8,002 |
| P1125 | Dewgodur | 3D Printer79 | 1,472 | — | 304 |
| P1227 | Degunkifier | 3D Printer79 | 850 | — | 500 |
| P9091 | Furronaw | Lathe23 | 29,760 | — | 13,224 |

**Make vs Buy recommendation table** at 40,000 units:

| Part | Name | Decision | Cost Avoidance | Buy Full Cost |
|---|---|---|---|---|
| P0380 | Stepner | **Buy** | $15,972 | $16,628 |
| P0604 | Grotop | **Make** | $1,659,669 | $1,913,029 |
| P0622 | Inperfusionator | **Make** | $474,640 | $483,840 |
| P0706 | Porlity | **Buy** | $160,931 | $61,829 |
| P0914 | Chattlecrat | **Make** | $344,060 | $383,260 |
| P1010 | Bewpittros | **Make** | $360,707 | $1,426,827 |
| P1125 | Dewgodur | **Buy** | $675,699 | $281,941 |
| P1227 | Degunkifier | **Buy** | $181,612 | $342,188 |
| P9091 | Furronaw | **Buy** | $626,506 | $559,054 |

- **Make decisions (5 parts):** Grotop, Inperfusionator, Chattlecrat, Bewpittros — internal manufacturing is cheaper at 40K volume
- **Buy decisions (5 parts):** Stepner, Porlity, Dewgodur, Degunkifier, Furronaw — external sourcing wins
- **Largest cost avoidance from making:** Grotop at **$1.66M**
- **Largest cost avoidance from buying:** Furronaw at **$626K**
- **Buy Scenario Full Cost by Supplier** small multiples chart — per-part bar comparison across all four suppliers for P0380, P0604, P0622, P0706

---

## DAX & Data Model Highlights

- `Buy Scenario Full Cost` — calculated measure: unit cost × scenario volume + non-recurring expenses, dynamic to the volume parameter
- `Lowest Cost Supplier` — dynamic card measure using `MINX` / `TOPN` against the buy scenario cost at the selected volume
- `Make vs Buy` classification — conditional logic comparing internal manufacturing full cost against the minimum buy scenario full cost per part
- `Cost Avoidance` — difference between the more expensive option and the chosen option
- What-if parameter table for Scenario Volume (0–100K, step 500) feeding all downstream measures
- Parts slicer and Volume slicer cross-filter the quote analysis table and cost curves simultaneously

---

## Key Findings

- **Expellio is the overall lowest-cost supplier** across the full volume and part range at the default view — but this changes depending on the part and volume selected
- At **40,000 units**, the model recommends a split strategy: **make 4 parts, buy 5**
- **P0604 (Grotop)** has the strongest case for in-house production — $1.66M cost avoidance at 40K volume
- **P1010 (Bewpittros)** is the starkest buy-vs-make contrast — buying costs $1.43M vs a much lower make cost
- Non-recurring expenses (tooling, setup) are material at low volumes and must be factored into any decision at sub-20K order quantities
- The scenario planner shows that **supplier cost rankings can flip** depending on volume — a decision made at 5K units may not hold at 50K

---

## Files

```
├── Supply_Chain_Analytics.pbix
├── README.md
├── certificate.pdf
├── datasets/
└── screenshots/
    ├── 01_quote_analysis.png
    ├── 02_scenario_planner.png
    └── 03_make_vs_buy.png
```

---

## How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) — free
2. Clone the repo
3. Place datasets in `/datasets/` and update data source paths if prompted
4. Open `Supply_Chain_Analytics.pbix`
5. Use the Scenario Volume slider on pages 2 and 3 to explore cost dynamics at different production levels

---

## Course

[Case Study: Supply Chain Analytics in Power BI](https://www.datacamp.com/courses/case-study-supply-chain-analytics-in-power-bi) — DataCamp