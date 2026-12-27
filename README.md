# Ledgersmith: Excel models for business decisions

Working models for everyday business decisions: Excel workbooks that update when you change an assumption, and project schedules with costs.

## Open them

The workbooks open in Excel or LibreOffice. Change an input and the results recalculate.

## Rebalance an assembly line

`assembly-line/line-balancing.xlsx`

Moves 288 minutes of robot assembly work from six stations to five. Balance efficiency rises from about 75% to 96%.

The workbook also tests its own answer. If task times vary by 20%, there is an 87% chance that at least one station goes over its 60-minute limit, so **the gain depends on steady task times**. The times are assumptions, not measurements.

## Compare two costing methods

`costing/marginal-vs-absorption.xlsx`

The same two months of trading, reported two ways, with the difference reconciled:

| Profit | Marginal costing | Absorption costing |
|---|---|---|
| April | £162,000 | £169,280 |
| May | £226,300 | £225,620 |

![The summary sheet of the workbook](costing/summary-sheet.png)

The figures are for a fictional company.

## Choose a production batch size

`batch-size/batch-size-simulation.xlsx`

Demand is uncertain: 5,000 units on average, give or take 1,500. The workbook simulates 5,000 seasons to compare a small batch with a large one.

| | 4,500 units | 8,000 units |
|---|---|---|
| Average profit | about £16,900 | about £9,800 |
| Chance of a loss | 6% | 29% |
| Best possible profit | £21,500 | £46,000 |

The small batch wins on average and is safer. A batch of about 5,300 would do slightly better than either, at about £18,000. Unsold units are treated as worthless. Each recalculation draws new random seasons, so the figures move a little.

## Plan a supply chain platform

| `supply-chain-platform/` | Answers |
|---|---|
| `three-year-finances.xlsx` | When does it pay back? A loss of £85,000 in year 1 becomes a total surplus of £125,000 by year 3. |
| `supplier-scoring.xlsx` | Which supplier is strongest on weighted criteria? |
| `risk-matrix.xlsx` | Which risks come first? |
| `stakeholders.xlsx` | Who needs what information? |

These are planning estimates for a proposed business.

## Cost a solar, wind and battery plant

`renewable-plant/solar-wind-battery.xlsx`

A desert plant with 50 MW of solar and 51 MW of wind would make about 205,500 MWh a year.

| | Cost of energy |
|---|---|
| Solar | £28.29 per MWh |
| Wind | £27.06 per MWh |
| Both together | £27.54 per MWh |
| Both, with a 100 MWh battery | £32.75 per MWh |

The £62 million build cost is spread over 25 years at 8%. Tax, grid connection, battery replacement and battery losses are not included, so real costs would be higher.

## Schedule a project

| `schedules/` | Tasks | Finishes | Planned cost |
|---|---|---|---|
| `inventory-system.xml` | 28 | 17 February 2026 | 125,000 |
| `smart-grid-ai.xml` | 58 | 7 August 2026 | 512,680 |
| `digital-learning-centre.xml` | 63 | 24 September 2026 | Not included |
| `product-launch.xml` | 30 | 8 January 2027 | 68,730 |
| `community-library.xml` | 33 | 26 February 2027 | 154,350 |
| `six-storey-building.xml` | 155 | 20 April 2027 | 5,805,828 |

Each lists tasks, the links between them, people and materials. Open them in Microsoft Project with **File > Open**. They are planning exercises, and the costs are rough: check each one before reusing it.

## Limits

These are teaching and planning models. Most inputs are assumptions, not measurements, so replace them with your own before making a real decision.
