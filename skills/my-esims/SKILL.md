---
name: my-esims
description: Check the person's own Halloa travel eSIMs. Use when someone asks how much eSIM data is left, when their eSIM ends, or whether their data will last the trip.
---

# My eSIMs

1. Call `list_esims`.
2. Lead with the eSIM they mean: match the country in `coverage`. If they name none, use the ones that are still running. If several fit, list them briefly.
3. Say how much is left out of the total, and when it ends.

## Reading the numbers

- Divide `dataLeftBytes`, `dataTotalBytes` and `dataUsedBytes` by 1,073,741,824 for GB. Use MB below 1 GB.
- `expiresAt` can be empty when the eSIM has no end date yet. Say that the end date isn't set; don't invent one.
- An eSIM with `endedAt` is over. Leave it out unless they ask about past ones.

## Will it last?

Estimate only when you know how many days of use the figures cover. Ask if you don't. Call the result an estimate.

## Limits

- You can't top up, install or share an eSIM, and you never see install details. The person does that in the Halloa app.
- Usage can lag behind the phone, so describe it as the latest Halloa has.
