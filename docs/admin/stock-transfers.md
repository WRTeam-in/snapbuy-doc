---
id: stock-transfers
title: Stock Transfers
sidebar_position: 41
---

# Stock Transfers

Menu path: **Catalog → Stock transfers** (also from **Stock Management → Stock transfers**)

Moves stock from one branch to another — a warehouse topping up a store, or a store sending back what it cannot sell. The stock leaves one branch when the transfer is sent and arrives at the other when it is received, batch by batch, with its batch number, expiry date and cost.

![Stock transfers](/images/panel/stock-transfers.png)

:::info Same country only
Both branches must be in the same country. Branches in different countries use different currencies and tax, so stock cannot move between them.
:::

## The list

| Column | What it shows |
| --- | --- |
| **Transfer no.** | `TRF-MUM-2627-0001`: prefix, the sending branch's document code, the financial year and a number. A draft shows as **Draft #id** until it is sent. |
| **From** / **To** | The two branches |
| **Status** | **Draft**, **Sent**, **Received** or **Cancelled** |
| **Products** | How many lines |
| **Sent / received** | Units sent and units that arrived. Red when some were lost on the way. |
| **Sent on** / **Value** | When it left, and its value at cost |

Filter by status, sending and receiving branch, and date. **N to receive** at the top lists the transfers waiting at your branches. Branch logins see their own branch's transfers, incoming and outgoing.

## Sending a transfer

1. **New transfer**, choose **From** and **To**.
2. Search or scan the products. Each line shows what is **Available at source**.
3. Type the quantity. For batch-tracked products, **Batches** shows which batches go — earliest expiry first unless you **Choose batches** yourself. The chosen batches must add up to the quantity.
4. Add a **Note** if you like, then **Save Draft** to finish later, or **Send transfer**.

Sending takes the stock out of the source branch at once. The receiving branch's admins are notified that a transfer is on its way. A **PDF** transfer note can go with the goods.

Products with unlimited stock cannot be transferred.

## Receiving a transfer

Open the transfer at the receiving branch.

![Receiving a transfer](/images/panel/stock-transfer-view.png)

Under **Receive transfer**, type what arrived from each batch. Anything less than sent is recorded as **Lost in transit**, at cost; a **Receive note** saying what happened is then required. **Receive transfer** puts the units on the shelf at the receiving branch as new batches with the same batch number, dates and cost.

## Cancelling

A sent transfer can be cancelled until it is received; the units go back into their batches at the sending branch. A draft can simply be deleted. A received transfer cannot be changed — send another transfer back if needed.

Every transfer keeps a **History** of who created, sent, received or cancelled it.

## Permissions

| Permission | Allows |
| --- | --- |
| **Create and send stock transfers** | Draft and send |
| **Receive stock transfers** | Receive at the destination |
| **Cancel stock transfers** | Cancel a sent transfer |

Any one of the three opens the list.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **No other active branch in this country to send to** | Add or activate the second branch in the same country |
| **More than available** | The source has fewer units than the quantity. Lower it, or receive stock first. |
| **The chosen batches of … must add up to its quantity** | Adjust the batch quantities or use **Use earliest expiry first** |
| **No batch can be sent right now** | Every batch of that item is expired or on hold |
| **Some units did not arrive: say what happened** | Fill in the receive note |
| The branch cannot be changed | Remove the products first; the branch is locked while lines are on the transfer |
