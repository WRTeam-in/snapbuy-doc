---
id: reorder
title: Reorder
sidebar_position: 43
---

# Reorder

Menu path: **Catalog → Reorder** (also from **Stock Management → Reorder** and the **Reorder** button on a low-stock alert)

Lists everything at or below its reorder level, grouped by supplier and branch, with a suggested quantity — then turns the ticked lines into draft purchase orders in one click.

![Reorder](/images/panel/stock-reorder.png)

## What it uses

Each item's branch row on [Stock Management](/docs/admin/stock-management):

| Field | Used as |
| --- | --- |
| **Min alert** | The reorder level. An item shows here when available is at or below it. |
| **Reorder quantity** | How many to order each time |
| **Preferred supplier** | Which group it falls in, and who the purchase order goes to |

Set them per row with **Adjust**, or for many rows at once with the **Set stock levels** and **Set preferred supplier** bulk actions.

## The list

Groups are one supplier at one branch. Items without a preferred supplier sit in a **No preferred supplier** group per branch; choose a supplier there to order them.

| Column | What it shows |
| --- | --- |
| **Available** / **Min alert** | Stock now and the reorder level |
| **Reorder quantity** | From the branch row |
| **On order** | Units already on open purchase orders for this branch |
| **Suggested** | The reorder quantity, or twice the min alert less what is available — less what is already on order. Editable. |
| **Last cost** | What you last paid this supplier |

Filter by branch, supplier, category, or search a name or SKU. The page shows up to 500 items; narrow the filters for more.

## Creating the orders

Tick the lines (all are ticked to start), adjust the suggested quantities, then **Create purchase orders**. One draft is made for each supplier and branch, and a message says how many. Lines with quantity 0 or no supplier are left out and counted in the message.

Open the drafts in [Purchase Orders](/docs/admin/purchase-orders) to check prices and send them.
