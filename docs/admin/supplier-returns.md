---
id: supplier-returns
title: Returns and Debit Notes
sidebar_label: Returns & Debit Notes
sidebar_position: 47
---

# Returns and Debit Notes

Menu path: **Purchases → Returns & debit notes**

When stock goes back to a supplier, or a supplier owes you money for some other reason, record it here. Both create a credit with the supplier that comes off a bill or is paid back as a refund.

| Type | Use it when | Stock |
| --- | --- | --- |
| **Purchase return** | Goods go back: expired, damaged, wrong item, quality issue, excess | Leaves the batches you pick |
| **Debit note** | You claim money without returning stock: a short delivery, a price difference, a promised discount | Unchanged |

![Returns and debit notes](/images/panel/supplier-returns.png)

The list shows number (`DN-MUM-2627-0001`), date, type, supplier, branch, the bill it is against, items, total, **Unused credit** and status.

## Returning stock

**New purchase return**, or **Return to supplier** on a batch in [Stock Management](/docs/admin/stock-management#batches--expiry).

1. Choose the **Branch**, **Supplier**, date and an optional bill it relates to. Tick **Apply to this bill** to take the credit off that bill's balance when posted.
2. Search or scan the items. Pick the **Batch** — only batches bought from this supplier are offered — the **Qty** and a reason: Expired, Damaged, Wrong item, Quality issue or Excess.
3. **Post return**. The units leave stock at their batch cost, and the credit is recorded.

![A purchase return](/images/panel/supplier-return-view.png)

If the bill is already paid, the amount becomes credit with the supplier, to use on the next bill or to take back as a refund (see [Bills and Supplier Payments](/docs/admin/purchase-bills-payments#recording-a-payment)).

## Debit notes

**New debit note**: add lines with a description, an optional product, quantity, amount per unit and tax. **Post debit note** records the credit.

## Cancelling

**Cancel return** puts the stock back into the batches it came from; **Cancel debit note** removes the credit. Both need a reason.

## Permissions

| Permission | Allows |
| --- | --- |
| **View purchase returns and debit notes** | The list |
| **Create purchase returns and debit notes** | Posting them |
| **Cancel purchase returns and debit notes** | Cancelling |
