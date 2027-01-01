---
id: stock-management
title: Stock Management
sidebar_position: 40
---

# Stock Management

Menu path: **Catalog → Stock Management**

One page for every unit of stock at every branch: how much is on the shelf, where it sits, which batch it came from, when it expires and every change ever made to it. From here you adjust stock, scan deliveries in, hold or write off batches and trace a batch to the customers who bought it.

![Stock Management overview](/images/panel/stock-overview.png)

## How stock works

Every change to stock goes through one place and leaves a record.

| Idea | What it means |
| --- | --- |
| **Batches** | Stock is kept in batches. Every delivery is a batch with its own cost, and, when the product tracks them, its own batch number and expiry date. Stock that was already on the shelf when you upgraded sits in an opening batch with no number and no expiry. |
| **Selling order** | Sales take stock from the batch that expires first. Batches without an expiry come after the dated ones, oldest received first. |
| **Movements** | Every sale, return, delivery, transfer, count and adjustment writes a movement: who, when, how many, from which batch, at what cost and why. Nothing changes stock silently. |
| **Expiry** | A batch stops selling the day after its expiry date — or earlier, if you set **Stop selling before expiry**. Expired stock stays on the shelf but cannot be sold until you write it off or return it. |
| **Cost** | Each batch keeps the cost it came in at, so stock value, cost of goods sold and profit use real purchase costs. |

Products with **unlimited stock** have no batches and no movements; they are left as they are.

:::info Stock never goes wrong silently
A sale that has already been paid, or handed over at the counter, always goes through. If no batch has the units — because stock showed zero, or the only stock left had expired — the units are recorded as **Waiting for stock** on the Alerts tab. The next stock that comes in for that item settles them first.
:::

## The top of the page

| Control | What it does |
| --- | --- |
| **Country** and **Zone** | Every figure on the page is for one country, in its currency |
| **Scan to update stock** | Opens the scanning screen — see [Scan to update stock](#scan-to-update-stock) |
| **Stock transfers** | Opens [Stock Transfers](/docs/admin/stock-transfers). The badge counts transfers waiting to be received. |
| **Stock counts** | Opens [Stock Counts](/docs/admin/stock-counts) |
| **Reorder** | Opens [Reorder](/docs/admin/reorder) |
| **N items need attention** | Jumps to the Alerts tab |

The page has five tabs: **Overview**, **Inventory**, **Batches & expiry**, **History** and **Alerts**. Filters are kept in the address bar, so a filtered view can be bookmarked or shared.

## Overview

Tiles for the whole country: total SKUs, in stock, out of stock, low stock, listed SKUs, total units, inventory value at selling price, active branches, **Expiring soon** (count and value within the near-expiry window), **Expired** (count and value) and **Stock value at cost**. Below them, a card per branch shows its in-stock, out, low and unit counts.

The cost tiles show only to people allowed to **See purchase cost and stock value**.

## Inventory

One row per variant per branch.

![The Inventory tab](/images/panel/stock-inventory.png)

| Column | What it shows |
| --- | --- |
| **Product** / **Variant** | Name, SKU, image, and an **Inactive** badge when the product is switched off |
| **Branch** | Where this stock is |
| **Shelf location** | Where inside the branch, e.g. `Aisle 3 · Rack B` |
| **Preferred supplier** | Used by [Reorder](/docs/admin/reorder) and **Create purchase orders** |
| **Available** / **Reserved** | Units that can be sold, and units held in carts and unpaid orders |
| **Next expiry** | The earliest expiry among the batches on the shelf, with **Expired**, **Expires today** or **in N days** |
| **Unit cost** / **Stock Value** | Batch cost and value. Only with the cost permission. |
| **Min alert** / **Reorder quantity** | The low-stock level and how many to order when it is reached |
| **In stock** / **Listed** | Whether it shows as in stock, and whether the branch sells it |
| **Actions** | **± Adjust**, the history of this row, and its batches |

**Branch View** lists each branch row; **Product View** groups the branches under each product.

### Filters

Search by name, SKU, barcode or batch number, then narrow by branch, stock level (in stock, out of stock, low stock, unlimited, unlisted) and expiry (expiring soon, expired, expiry not set, on hold). **More filters** adds product status, listing, category, brand, supplier and shelf location. Each active filter shows as a chip; **Clear All** removes them. The count of matching rows is on the right.

Sort by newest first, name, least or most available, expiring first, or highest value.

### Bulk actions

Tick rows, tick the page, or **Select all N matching rows** to act on everything the filters found. A bar appears with the actions.

![Bulk actions on the Inventory tab](/images/panel/stock-bulk.png)

| Action | What it does |
| --- | --- |
| **Adjust Stock** | Add a quantity to, or set a count on, every selected row, with a reason. Batch-tracked rows are left out — add their stock with **Adjust**, where you can enter the batch. |
| **Set stock levels** | Low-stock level (min alert) and reorder quantity. Leave a field empty to keep it. |
| **Set shelf location** | One location for all of them. Empty clears it. |
| **Write off expired** | Takes every expired unit off the shelf as a loss, at cost |
| **List in store** / **Unlist from store** | Whether these branches sell them |
| **Activate products** / **Deactivate products** | Switches the whole product, every variant and every branch |
| **Set preferred supplier** | The supplier must supply the branches of the chosen products |
| **Create purchase orders** | One draft order per branch and supplier — see [Purchase Orders](/docs/admin/purchase-orders) |
| **Hold expiring batches** / **Release held batches** | Takes batches expiring within the given days off sale, or puts held ones back |
| **Print Labels** | Opens [Product Labels](/docs/admin/product-labels) with the selected items |
| **Export selection (Excel)** | Downloads the selected rows |

Every bulk action asks for confirmation with the number of rows it will touch. Unlimited-stock rows are always left as they are.

## Adjusting stock

**± Adjust** on a row opens the adjust window.

![Adjusting a batch-tracked product](/images/panel/stock-adjust.png)

| Action | What it does |
| --- | --- |
| **Add** | Puts units on the shelf |
| **Remove** | Takes units off the shelf. For a batch-tracked product, **Remove from** picks a batch; the default is the selling order (earliest expiry first). |
| **Set to** | Type what you counted on the shelf. The window shows what should be there — available, in carts, in open orders, owed to orders sold before stock, and expired or held units — so you count against the right number. |

Every change needs a **Reason**: Damaged, Expired, Lost, Found, Own use, Sample, Correction or Other (Other needs a note). The window shows the stock after saving, and warns if it will be out of stock or still below its min alert.

When the product tracks batches or expiry, **Add** asks for a **New batch** (batch number, expiry date, made-on date and unit cost) or an **Existing batch**. An empty expiry date is filled from the product's shelf life.

Each save is one stock adjustment document, numbered like `ADJ-MUM-2627-0001`.

## Scan to update stock

**Scan to update stock** opens a screen built for a tablet or a barcode scanner.

![Scan to update stock](/images/panel/stock-scan.png)

1. Pick the **Branch**, the **Action** (**Add**, **Remove** or **Set to**) and the **Reason**. Add a note if you like.
2. Scan. Each scan adds one; scanning the same item again adds one more. Type `5*` before a code to add five. The camera button scans with the device's camera where the browser allows it.
3. Change any quantity by hand, or remove a row with ✕.
4. **Save to stock** saves every row as one adjustment.

A code that matches nothing beeps and shows a message, and nothing is added. Inactive products and unlimited-stock products are shown with a note and skipped. Nothing changes until **Save to stock**, and a refresh does not lose the list. USB, Bluetooth and Mac scanners that type Alt codes all work.

## Batches & expiry

Every batch on every shelf.

![The Batches & expiry tab](/images/panel/stock-batches.png)

Each row shows the product, branch, batch number, expiry date (with the made-on date), units on hand, status (**Active**, **Expired**, **On hold**, **Sold out**), where it came from (opening stock, stock receipt, transfer, count, adjustment) with the date it was received, and its value at cost.

| Action | Who | What it does |
| --- | --- | --- |
| **Hold batch** | Manage batches | Takes the batch off sale without removing it — for a quality check, a supplier query or a recall |
| **Release batch** | Manage batches | Puts a held batch back on sale. If its expiry date has passed meanwhile, it becomes expired instead. |
| **Edit batch** | Manage batches | Corrects the batch number, expiry date or made-on date. A past date expires it at once; a corrected later date puts expired units back on sale. |
| **Write off batch** | Stock Management | Removes units as a loss: expired, damaged, lost or other |
| **Batch recall** | Manage batches | Opens the recall view, below |
| **Return to supplier** | Purchase returns | Starts a [return to the supplier](/docs/admin/supplier-returns) with this batch |

### Turning batches on for a product

Batches and expiry dates are switched on per product, on the **Product Details** step of the product form, in the **Batches & expiry** card.

![Batches & expiry on the product form](/images/panel/product-batches-expiry.png)

| Setting | What it does |
| --- | --- |
| **Track batches / lot numbers** | Each delivery needs a batch number, so you can trace and recall it |
| **Track expiry dates** | Each batch needs an expiry date, and stops selling when it passes |
| **Shelf life (days)** | Pre-fills the expiry date when receiving: receiving date + shelf life. Each batch keeps its own expiry. |

Turning tracking on for a product that already has stock keeps that stock in its opening batch, shown as **Expiry not set**, with **Set expiry** to fill it in. Turning it off keeps the batches; new deliveries just stop asking.

### Expiry settings

Set in **Settings → Purchases & stock settings** — see [Purchase Settings](/docs/admin/purchase-settings).

| Setting | Default | What it does |
| --- | --- | --- |
| **Near-expiry window (days)** | 7 | Stock expiring within this many days shows as **Expiring soon** |
| **Stop selling before expiry (days)** | 0 | Stock stops being sold this many days before its expiry. `0` sells until the expiry date. |

A job checks every hour and expires batches as each branch's country reaches its new day. It runs with your [cron job](/docs/admin/cron-jobs), like every scheduled task.

### Batch recall

The recall view lists the batch, every copy of it moved to another branch, and every batch of the product with the same batch number — then **Who bought it**: each online order and POS bill that took units from them, with date, channel, customer, phone, branch, quantity and units returned.

![Batch recall](/images/panel/stock-recall.png)

**Hold batch** takes them all off sale in one go. Export the list to contact the customers. Nothing is sent to customers automatically.

## History

Every stock movement, newest first.

![The History tab](/images/panel/stock-history.png)

Each row shows the date, product, branch, movement (received from supplier, sold online, sold at POS, returned, sent to another branch, counted, written off…), the quantity (+ or −), the reference (order, transfer, receipt or document number, as a link), the reason, who did it and the unit cost. Filter by order or document number, branch, movement, reason and date.

## Alerts

Everything that needs someone to act.

![The Alerts tab](/images/panel/stock-alerts.png)

| Alert | What to do |
| --- | --- |
| **Out of Stock** | **Restock** opens the adjust window |
| **Low Stock** | At or below its min alert. **Reorder** opens [Reorder](/docs/admin/reorder); **Restock** adjusts it. |
| **Expiring soon** | Within the near-expiry window. Sell it first, hold it, or write it off when it expires. |
| **Waiting for stock** | Units sold when no batch had them. The next delivery settles them; check the shelf if it was a miscount. |
| **Sold without a stock record** | Units left the shelf without a stock record; check the count |

The order page also flags a line that was sold while waiting for stock, so staff can check what was handed over.

## Permissions

| Permission | Allows |
| --- | --- |
| **Stock Management** | The Stock Management page, adjust, scan and write off |
| **Manage batches (hold, edit, recall)** | Hold, release and edit batches, and the recall view |
| **See purchase cost and stock value** | Unit cost, stock value and the cost tiles, here and everywhere else, exports included |
| **Stock reports** | Stock valuation, expiry and movement reports — see [Reports](/docs/admin/reports) |

When you update from an older version, every role that could already see costs (product edit, inventory, sales or product reports) was given **See purchase cost and stock value**, so nobody lost what they saw before. Branch logins see and change only their own branch.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **Adjust** is missing on a row | The row has unlimited stock. Turn that off on the product's branch step first. |
| **This product needs a batch number** / **an expiry date** | The product tracks batches or expiry. Fill them in, or turn tracking off on the product. |
| **The made-on date must be before the expiry date** | Check the two dates |
| **Only N of M units were there to remove** | The batch or row had fewer units than you asked to remove; the rest was not removed |
| Expired stock still shows on the shelf | It stays until you **Write off** or return it to the supplier. It is not sold meanwhile. |
| A batch did not expire at midnight | The expiry job runs hourly with the cron job. Check [Cron Jobs](/docs/admin/cron-jobs) is running. |
| Cost columns are missing | Your role lacks **See purchase cost and stock value** |
| A bulk action left rows out | Unlimited rows are skipped; batch-tracked rows need **Adjust** per row; **Create purchase orders** leaves out rows with no preferred supplier |
| **Nothing to save** | No row has a quantity yet |

## Checklist

- [ ] Batches and expiry switched on for products with lot numbers or use-by dates
- [ ] Shelf life set on those products
- [ ] Near-expiry window and stop-selling days set in Purchases & stock settings
- [ ] Opening stock of tracked products given its expiry (**Set expiry**)
- [ ] Shelf locations, min alerts and reorder quantities filled in
- [ ] Preferred suppliers set, for Reorder
- [ ] Cost permission given only to roles that should see purchase costs
- [ ] Cron job running, so batches expire on time
