---
id: purchase-orders
title: Purchase Orders and Receiving Stock
sidebar_label: Purchase Orders & Receiving
sidebar_position: 45
---

# Purchase Orders and Receiving Stock

Menu path: **Purchases → Purchase orders** and **Purchases → Stock receipts**

A purchase order tells a supplier what to deliver. When the delivery arrives, you **receive stock** against it: the units go on the shelf as new batches at the cost you paid. You can also receive stock directly, without an order.

## Purchase orders

![Purchase orders](/images/panel/purchase-orders.png)

The list shows the PO number, supplier, branch, order date, expected date, how much has been received, status and total. Filter by status, branch, supplier and date; an **Overdue** badge marks orders past their expected date.

| Status | Meaning |
| --- | --- |
| **Draft** | Saved, not placed. Has no number yet. |
| **Ordered** | Placed and numbered, e.g. `PO-MUM-2627-0001` |
| **Partly received** / **Received** | Some or all units have arrived |
| **Closed** | Closed early because the rest is not coming; what was received stays |
| **Cancelled** | Cancelled before anything arrived. Keeps its number. |

### Raising an order

**New purchase order**:

![A purchase order](/images/panel/purchase-order-form.png)

1. Choose the **Branch** and **Supplier**, the **Order Date**, **Expected by** and an optional **Reference** (their quote or your own).
2. Pick **Prices**: **Exclude tax** or **Include tax**. The default is set in [Purchase Settings](/docs/admin/purchase-settings).
3. Add products by search or scan. Each line shows how many are in stock and what you last paid. Set **Qty**, **Unit cost**, **Discount** (percent or amount) and **Tax %**. The tax rate comes from the product's tax rule; the supplier's state decides local or inter-state supply.
4. Add **Notes for the supplier** and **Terms** if needed.
5. **Save Draft**, or **Place Order** to give it its number.

After placing, **PDF** prints it and **Email** sends the PDF to the supplier's email. **Duplicate** copies it as a new draft.

An order can be edited until stock is received against it. After that, its lines are locked: **Close order** when nothing more is coming, with a reason.

:::tip
[Reorder](/docs/admin/reorder) and the **Create purchase orders** bulk action on [Stock Management](/docs/admin/stock-management#bulk-actions) make draft orders for you.
:::

## Receiving stock

**Receive stock** on an order, or **Purchases → Stock receipts → Receive stock** for a delivery without one.

![Receiving stock](/images/panel/receive-stock.png)

1. Choose the **Branch** and **Supplier**, then a **Purchase order** — or **Direct (no purchase order)**. Choosing an order fills in its lines.
2. Fill in the **Received date**, **Supplier invoice no.** and notes.
3. Scan or search products. For each, enter **Received**, any **Rejected** units with a **Reject Reason** (damaged, wrong item, expired), the **Unit cost** and the **Shelf location**.
4. For batch-tracked products, **Add batch or expiry** asks for the batch number, made-on date and expiry date. **Another batch** splits one line across batches. An empty expiry date is filled from the product's shelf life.
5. Tick **Print Labels** to print shelf labels for the received units afterwards.
6. **Post receipt**.

Posting puts the accepted units on the shelf at once, as new batches at the received cost, and fills any units **Waiting for stock** first. The receipt gets its number, e.g. `GRN-MUM-2627-0001`.

When the cost differs from the last one, a strip shows the old and new cost, selling price and margin. **Update selling price** suggests a price that keeps your current margin.

The form remembers your work: leaving and coming back picks up where you left off, until you post or **Start over**.

:::warning Receiving more than ordered
By default a receipt cannot be more than what is still to come on its order. Turn on **Allow receiving more than ordered** in [Purchase Settings](/docs/admin/purchase-settings) to allow it.
:::

## Stock receipts

![Stock receipts](/images/panel/stock-receipts.png)

Every delivery received: receipt number, supplier, branch, purchase order (or **Direct**), received date, supplier invoice, units (and how many rejected), status and value.

![A stock receipt](/images/panel/stock-receipt-view.png)

The receipt shows each product and batch with accepted and rejected units and cost. From here:

- **Create bill** — turns the receipt into a supplier bill, see [Bills and Supplier Payments](/docs/admin/purchase-bills-payments)
- **Print labels (N)** — labels for the received units
- **Cancel receipt** — takes the units back out of stock, with a reason. This works only while none of them has been sold, moved or adjusted.

## Permissions

| Permission | Allows |
| --- | --- |
| **View purchase orders** / **Create purchase orders** / **Edit purchase orders** | Orders |
| **Close or cancel purchase orders** | Closing and cancelling |
| **View stock receipts** / **Receive stock** | Receipts and receiving |
| **Cancel stock receipts** | Cancelling a receipt |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **More than is still to come on the purchase order** | Lower the quantity, receive the extra directly, or allow over-receipt in Purchase Settings |
| **This product has unlimited stock at this branch** | Unlimited items are not received. Turn off unlimited stock for the branch first. |
| **No product with code … at this branch** | The barcode is not on any variant at this branch |
| **Give a reason for the rejected units** | Fill in the reject reason |
| The supplier is missing from the list | The supplier is inactive, or does not supply this branch |
| An order cannot be edited | Stock has been received against it; close it and raise a new one |
