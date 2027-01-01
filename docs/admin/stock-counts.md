---
id: stock-counts
title: Stock Counts
sidebar_position: 42
---

# Stock Counts

Menu path: **Catalog → Stock counts** (also from **Stock Management → Stock counts**)

A stock count checks what is really on the shelves and corrects the records. Count a whole branch, one category, one shelf or a handful of items — by typing or by scanning — then review the differences and post them.

![Stock counts](/images/panel/stock-counts.png)

The list shows the count number (`CNT-MUM-2627-0001` once posted), the branch, **What is counted**, how many lines are counted, units found and missing, the status (**In progress**, **Posted**, **Cancelled**) and the dates. A **Blind** badge marks a blind count.

## Starting a count

**New count**:

![Starting a count](/images/panel/stock-count-new.png)

| Field | What it does |
| --- | --- |
| **Branch** | Where you are counting |
| **What to count** | **All items** (every limited-stock item at the branch, inactive products included), **A category** (its sub-categories too), **A shelf location** (items whose shelf location contains the text you type), or **Chosen items** (search or scan them) |
| **Blind count** | Counters do not see the system quantity, so they count what they see rather than confirm a number |
| **Note** | Optional |

**Start count** takes a snapshot of the system quantity for every line.

## Counting

![Counting](/images/panel/stock-count-sheet.png)

- Scan an item to add one to its count (`5*CODE` adds five), or type the number, or use **One less** / **One more**.
- For batch-tracked items, each batch has its own line. Scanning asks which batch, and **Add batch** adds one you found that is not on the sheet.
- Scanning an item that is not in the count asks whether to add it.
- Filter by **All lines**, **Not counted yet** or **Counted lines**. The count saves as you go, so it can be left and picked up later.

Beside the system quantity, a line shows units **in open orders** (placed but not yet handed over, so still on the shelf) and units **sold with no stock on record**, so you count against what should really be there.

## Review and post

**Review** shows the **Differences** — units found and missing, and their value.

If stock moved on a line after it was counted (a sale, a delivery or a transfer), the line shows **Moved**. **Recount** it, or **Accept the count** as what is on the shelf now; **Accept all moved** does every one. **New batches since the count started** lists deliveries that arrived during the count, with **Add to count**.

**Post count** writes the differences as count gains and losses against the stock at that moment. Losses come out in selling order; gains go to the counted batch. A posted count cannot be changed.

**Cancel count** posts nothing; what was counted is kept with the cancelled count.

## Permissions

| Permission | Allows |
| --- | --- |
| **Count stock** | Start a count and enter counts |
| **Review and post stock counts** | Post the differences |

Either one opens the list.

Give them to different people so the person who counts is not the one who posts.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **No product with code … at this branch** | The barcode or SKU is not on any variant at this branch |
| **Products with unlimited stock are not counted** | They have no stock record to correct |
| **Enter the shelf location to count** | Type part of the shelf location for a shelf count |
| **Posting stopped before it finished** | Post again; it carries on from where it stopped |
| **Some lines moved less than counted** | Stock left those lines while posting; the summary shows how much moved on each |
