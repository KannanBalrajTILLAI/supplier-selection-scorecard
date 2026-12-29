# Supplier Selection Scorecard and Total Cost of Ownership

A company must choose 1 of 5 suppliers for a printed carton (120,000 units a year).

> **Sample data:** all suppliers are fictional and all figures are made up.
> **AI assistance:** the workbook and this README were created with AI assistance.

![Excel summary](dashboard.png)

## Problem
The lowest unit price does not necessarily give the lowest total cost or the best supplier.

## Method
- **TCO per year** = purchase cost + freight + ordering + defects + stock holding.
- Unit price excludes freight; defective units are replaced free; holding cost covers cycle stock only (no safety stock).
- **Scorecard:** each criterion is scored 0 to 100 (best = 100, worst = 0) and weighted with SUMPRODUCT.
- **Balanced weights:** cost 30%, quality 25%, delivery 20%, sustainability 15%, lead time 10%. These are judgement-based assumptions.
- Defect cost is in TCO, and defect rate is also scored under quality. This is deliberate, to give weight to quality risk beyond its direct cost, but it does count quality twice in the score.

## Results
| Supplier | Unit price | TCO per year | Balanced score | Rank |
|---|---|---|---|---|
| Supplier A | €0.82 | €108,580 | 79.8 | 1 |
| Supplier E | €0.85 | €109,870 | 70.7 | 2 |
| Supplier D | €0.79 | €106,625 | 69.7 | 3 |
| Supplier C | €0.88 | €114,704 | 69.5 | 4 |
| Supplier B | €0.74 | €108,560 | 22.8 | 5 |

| Scenario (cost / quality / delivery / lead time / sustainability) | Winner |
|---|---|
| Balanced (30/25/20/10/15) | Supplier A |
| Cost-focused (60/15/10/5/10) | Supplier D |
| Quality-focused (20/45/20/5/10) | Supplier A |

## Recommendation
Select **Supplier A** under balanced weights. It costs €1,955 a year more than the lowest-TCO supplier (D). Supplier B has the lowest unit price but not the lowest total cost.

## Limitations
- **The scoring method changes the winner.** With proportional scoring (best / value, or value / best), Supplier C wins all three scenarios.
- Min-max scoring stretches small differences across the full 0 to 100 range.
- One year, one item; no safety stock, price changes, payment terms or supplier capacity.

## Power BI page
A one-page report built from the `Results` table: recommended supplier, total cost, weighted score and a results table.

![Power BI page](powerbi-dashboard.png)

## Files
- `Supplier Selection Scorecard.xlsx`: Summary, Data, TCO, Scorecard, Sensitivity, Results
- `Supplier Selection.pbix`: Power BI report
