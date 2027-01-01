---
id: product-labels
title: Product Labels
sidebar_position: 56
---

# Product Labels

Menu path: **Products → Manage Products → Print Labels**. Also from a product's page, the **Print Labels** bulk action on Stock Management, and after receiving or scanning stock.

Prints barcode shelf and product labels on a label printer or A4 sheets, with this branch's price, batch and expiry dates.

![Printing labels](/images/panel/product-labels.png)

## Print

1. Choose the **Country** and **Branch**. Prices are that branch's, with tax as the customer pays it.
2. Search or scan products. Each row shows price, barcode and **Copies**; batch-tracked products also take a **Batch no.** and show its expiry date.
3. Set copies per row, **Copies = stock** to print one per unit, or **All to** a number.
4. Optionally fill **Packed on** and **Best before**, and **Skip labels** already used on the first sheet.
5. **Print labels**. Up to 2,000 labels at once.

Products without a barcode print without one. **Create barcodes for N** gives each its own in-store EAN-13 code starting with 2, saved on the product so the POS counter can scan it.

## Label layout

![Label layout](/images/panel/product-labels-layout.png)

| Setting | Options |
| --- | --- |
| **Label size** | Rolls (one label per page): 50 × 25, 38 × 25, 50 × 30, 100 × 50 mm. A4 sheets: 24, 40 or 65 labels. Or **Custom**. |
| **Printer** | Label printer 203 dpi (most), 300 dpi, or office printer. Barcode bars are sized to whole printer dots so they scan first time. |
| **Barcode type** | **EAN-13 (retail)** or **Code 128** |
| **Barcode height**, **Padding**, alignment | In mm; left or centre |
| **Number under the barcode**, **Show cut lines** | On or off |
| **What each label shows** | Switch lines on, drag to reorder, pick a size (S, M, L, XL) and bold: logo, store name, product and variant name, price, MRP, tax note, barcode, SKU, HSN, weight, packed on, best before, batch no., expiry date, made on, shelf location and your own text |

The **Live Preview** shows a sample label. Changes are used for this print; **Save layout** keeps them for next time.

:::tip
A warning shows when a barcode is too long for the label width and prints with very thin bars. Use a wider label or EAN-13 codes.
:::
