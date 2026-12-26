---
name: travel-data
description: Find Halloa eSIM data plans and prices for a trip. Use when someone asks what mobile data costs in a country or region, or which Halloa eSIM plan fits their trip.
---

# Travel data for a trip

1. Work out the place and the number of days. If the place is missing, ask for it. If only the days or the amount of data is missing, show the options and say what you assumed.
2. Call `list_esim_plans` with one place at a time: `country` as a two-letter code (`JP`), or `region` as a code from `list_esim_destinations`. Never guess a region code.
3. For a trip through several countries, call `list_esim_destinations` for the regions on sale. A region code doesn't list its countries, so check the `countries` that `list_esim_plans` returns for that region before you say it covers the trip.
4. Suggest one to three plans that last at least as long as the trip. Give data, days and price for each.

## Reading the numbers

- `priceCents` is in hundredths of `currency`: 950 with USD is $9.50.
- `dataBytes`: divide by 1,073,741,824 for GB.
- A plan with `fupSpeedKbps` is unlimited with a fair-use limit. Say that speed can drop to that value; don't call it plain unlimited.

## Limits

- You can't buy, install or top up an eSIM. The person buys in the Halloa app.
- Use only prices the tools return in this conversation. If a place has no plans, say so.
- If a tool answers `esim_disabled`, say that eSIM isn't available on their account.
