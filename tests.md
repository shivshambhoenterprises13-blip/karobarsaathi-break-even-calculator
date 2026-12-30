# Break-Even Calculator — Manual Test Cases

Tool: `tool/index.html` · Shortcode: `[ks-break-even-calculator]`

| # | Input | Expected result |
|---|-------|-----------------|
| 1 | Fixed ₹50,000, var ₹300, price ₹500 | Contribution ₹200, margin 40%, units 250, revenue ₹1,25,000 |
| 2 | Fixed ₹0, var ₹100, price ₹200 | Break-even = 0 units (already profitable), revenue ₹0 |
| 3 | Fixed ₹10,000, var ₹500, price ₹500 (price = cost) | Error: price must exceed variable cost |
| 4 | Fixed ₹10,000, var ₹600, price ₹500 (loss-making) | Error: can never break even |
| 5 | Negative inputs (any field) | Error message, no results |
| 6 | Empty fields | "Please fill" error |
| 7 | Huge number (e.g. 10^15) | "Unrealistically large" error |
| 8 | Tiny contribution (fixed ₹1,000,000, price ₹100.01, var ₹100) | Units rounds UP to whole units; no Infinity |
| 9 | Fixed cost not divisible evenly (fixed ₹1,001, contribution ₹200) | Units = ceil → 6 units (not 5.005) |
| 10 | All zeros | Degenerate: price=var=0, fixed=0 → shows 0 units path |
| 11 | Decimal inputs (fixed ₹12,345.67, var ₹33.33, price ₹99.99) | Correct 2-dp results, en-IN grouping |
| 12 | Edit field after successful calc | Results auto-recalculate live |
| 13 | Multiple shortcodes on one page | Each instance independent |
| 14 | Offline file:// test | Works with no network, no console errors |
| 15 | Verify formula note | Shows Fixed ÷ Contribution ≈ units breakdown |
