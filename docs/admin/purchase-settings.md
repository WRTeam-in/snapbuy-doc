---
id: purchase-settings
title: Purchase Settings
sidebar_label: Purchases & Stock Settings
sidebar_position: 49
---

# Purchases & Stock Settings

Menu path: **Settings → Purchases & stock settings**

Document numbers, purchasing defaults, expiry rules, purchase tax and who pays for each branch's purchases.

## Document numbering

![Document numbering](/images/panel/purchase-settings.png)

Every purchase and stock document is numbered **prefix-branch code-financial year-number**, e.g. `PO-MUM-2627-0001`. The number restarts at 0001 each financial year.

| Setting | What it does |
| --- | --- |
| Prefixes | One per document: **Purchase order** (PO), **Stock receipt** (GRN), **Purchase bill** (BILL), **Supplier payment** (PAY), **Debit note** (DN), **Expense** (EXP), **Stock transfer** (TRF), **Stock count** (CNT), **Stock adjustment** (ADJ) |
| **Document code** | 2–6 letters or digits per branch, different for each. Changing one starts that branch's numbers again at 0001. Head office documents use `HQ`. |
| **Financial year starts in** | Per country. Numbers carry the financial year — `2627` for April 2026 to March 2027, or `2026` for a year starting in January. |

## Purchasing and expiry

![Purchasing and expiry](/images/panel/purchase-settings-2.png)

| Setting | Default | What it does |
| --- | --- | --- |
| **Default payment terms (days)** | 30 | Pre-filled on new suppliers. 0 means due on receipt. |
| **Purchase order prices** | Exclude tax | Whether new purchase orders are entered with or without tax |
| **Allow receiving more than ordered** | Off | When off, a receipt cannot be more than what is still to come on its purchase order |
| **Near-expiry window (days)** | 7 | Stock expiring within this many days shows as expiring soon |
| **Remind about bills due within (days)** | 3 | Admins get a daily email and push with bills due soon and overdue |
| **Stop selling before expiry (days)** | 0 | Stock stops being sold this many days before its expiry. 0 sells until the expiry date. |

## Purchase tax

| Setting | What it does |
| --- | --- |
| **Purchases carry tax** | Per country. Turn off where goods bought for resale are not taxed; purchase lines then start at 0 %. |
| **Can claim input tax** | Per branch. Off for composition or unregistered branches: purchase tax is added to stock cost instead of being claimed back. |

Press **Update** to save the sections above.

## Who buys and pays

![Who buys and pays](/images/panel/purchase-settings-3.png)

One switch per branch, saved as you flip it:

| Setting | Meaning |
| --- | --- |
| **Head office pays** (off) | Head office pays this branch's suppliers. Bills, payments and supplier balances are kept at head office. The branch can still receive stock and record cash expenses. |
| **Buys and pays for itself** (on) | The branch sees its own bills, payments and supplier balances, adds its own suppliers and records its own recurring expenses |

Switching asks for confirmation. If the branch still has open bills, unused credit or advances under the current party, you are asked to settle those first.

## Permissions

**Purchases & stock settings** permission opens this page.
