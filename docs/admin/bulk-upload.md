---
id: bulk-upload
title: Bulk Upload & Update
sidebar_position: 39
---

# Bulk Upload & Update

Menu paths: **Bulk Upload** and **Bulk Update**

Create or change hundreds of products from one spreadsheet, instead of one form at a time.

| Tool | Use it to |
| --- | --- |
| **Bulk Upload** | Create products that do not exist yet |
| **Bulk Update** | Change products that already exist |

![Bulk upload page](/images/panel/bulk-upload-page.png)

## Always start from the generated sample

The page generates a sample `.xlsx` built for **your** installation — your languages, your attributes, your custom fields, and one column group per [branch](/docs/admin/branches).

:::danger Never build the file yourself
The columns are generated dynamically. A spreadsheet from another installation, or from an older version of yours, will have the wrong branch columns and the wrong language columns. Download a fresh sample every time.
:::

The sample includes example rows and a notes sheet explaining each column, plus dropdown validation on the cells that accept fixed values. **Instructions** at the top of the page lists the rules for every cell, with a search box.

### What the sample is built from

On **Bulk Upload**, step 1 decides the columns:

| Choice | What it adds |
| --- | --- |
| **Sales channel** | Which branches are offered below |
| **Category** | A category with no sub-categories. Its attributes and custom fields become columns. |
| **Branches** | One group of price, stock and tax columns per branch you tick |
| **Batches & expiry** | **Track batches / lot numbers** and **Track expiry dates** apply to every product in the file. Turning one on adds opening batch columns — see [Batches and expiry](#batches-and-expiry). |

Change any of these and download a fresh sample.

## File requirements

| Requirement | Value |
| --- | --- |
| Format | `.xlsx` or `.xls` |
| Maximum size | **20 MB** |

:::warning A large catalogue may exceed the limits
20 MB is the application's cap, but PHP's own upload and execution limits bite first on shared hosting. Split a very large catalogue into batches of a few hundred rows. See [PHP INI Settings](/docs/admin/php-ini-settings).
:::

## How rows become products

One row is one **variant**. Rows with the same **Product Name** become one product with several variants. Every variant of a product must use the same attributes, each combination must be different, and SKU must be unique across the whole catalogue.

:::tip One product, many rows
A t-shirt in three sizes is **three rows sharing one Product Name**, not three products. Get this wrong and you create three separate products that customers see as unrelated items.
:::

## Per-branch columns

Because stock and price are held per branch, the sheet carries a column group for **each** branch:

| Column | Meaning |
| --- | --- |
| **Listed** | Whether the product is sold at this branch |
| **Price** | Selling price at this branch |
| **Discounted Price** | Offer price at this branch |
| **Purchase Price** | Your cost at this branch. Only in the file for admins allowed to see cost; without that permission a new product's cost starts at `0` and stored costs are kept on update. |
| **Qty Slabs** | Optional quantity-based slab prices |
| **Stock Status** | In stock / out of stock |
| **Available Qty** | On upload, the opening stock. On update, a new number is saved as a stock adjustment for the difference. |
| **Min Alert** | Low-stock threshold |
| **Unlimited Stock** | Skip stock counting here |
| **Tax Category** | The product's tax category at this branch. On upload blank means not taxed there; on update blank keeps it and `None` removes it. |
| **Price Includes Tax** | Only used where the product is taxed |
| **Reorder Qty** | How many to order when stock runs low — see [Reorder](/docs/admin/reorder) |
| **Preferred Supplier** | An active supplier of that branch, chosen by name from the dropdown |
| **Shelf Location** | Where it sits in the branch, up to 60 characters |

On update, a blank **Reorder Qty**, **Preferred Supplier** or **Shelf Location** keeps the stored value.

![Per-branch columns in the bulk sheet](/images/panel/bulk-upload-branch-columns.png)

:::danger A product left unlisted everywhere is invisible
Importing a product without setting **Listed** at any branch creates a catalogue entry no customer can ever see. If products "imported successfully but do not appear", check the Listed column first.
:::

:::warning Adding a branch changes the sheet
Create a new [branch](/docs/admin/branches) and the sample gains a new column group. An older file will not contain it, so the new branch gets nothing. Re-download after any branch change.
:::

## Batches and expiry

For products that track lot numbers or expiry dates. See [Stock Management](/docs/admin/stock-management#batches--expiry).

**On Bulk Upload**, turn on **Track batches / lot numbers** or **Track expiry dates** in step 1 *before* downloading the sample. Every product in that file then tracks them, and each branch gets extra columns:

| Column | When it is needed |
| --- | --- |
| **Opening Batch No** | With **Track batches** on: required on every row that has opening stock |
| **Opening Expiry Date** | With **Track expiry** on: required on every row that has opening stock, unless **Shelf Life (days)** is filled |
| **Opening Mfg Date** | Optional |

Dates are written as `YYYY-MM-DD`, for example `2027-06-30`. A row without opening stock leaves these blank.

**On Bulk Update**, each product has its own **Track Batches**, **Track Expiry** and **Shelf Life (days)** cells, which you can change.

:::info Stock of a tracked product is not changed by an update
A new stock number needs a batch number and expiry date, which an update row does not carry. The row is saved and listed with a note, and the stock is left alone. Change it on [Stock Management](/docs/admin/stock-management) instead.
:::

## Addons sheet

A product marked as a [food item](/docs/admin/food-items-addons) carries a menu of addon groups and options. The generated workbook has a **second tab, Addons**, for exactly that — so a whole menu can be built in a spreadsheet instead of typed in the panel.

![The Addons tab of the bulk sheet](/images/panel/bulk-upload-addons-sheet.png)

### How the tab is read

| Rule | Detail |
| --- | --- |
| **One row per option** | A group offering four toppings is four rows, not one |
| **Group columns repeat** | Group Name, Selection Type, Required, Min/Max Select, Max Qty Per Option and Group Status are repeated on every option row of that group |
| **The first row of a group wins** | A different value further down is reported as an error, never silently ignored |
| **Keep rows together** | A product's rows together, and a group's rows together inside it. Sheet order is the order the customer sees. |
| **Which product** | **Product Name** must match a Product Name on the Products sheet exactly. On update the **Product ID** identifies it, and the name beside it is only there to read. |

### Columns

| Column | Accepts |
| --- | --- |
| **Group Name** | One column per language; the default language is required |
| **Selection Type** | `Radio` (pick one) or `Checkbox` (pick several) |
| **Required** | Yes / No |
| **Min Select** / **Max Select** | Numbers; `0` means no bound |
| **Max Qty Per Option** | 1–50 |
| **Group Status** | Active / Inactive |
| **Option Name** | One column per language; the default language is required |
| **Option Image (path or URL)** | Same image rules as the Products sheet |
| **Diet Type** | Veg / non-veg marker for the option |
| **Linked Product SKU** | Point the option at a catalogue variant. On update a **Linked Variant ID** column sits beside it and wins when filled, because an SKU may be blank. |
| **Price From** | `Custom` or `Follow product` |
| **Free** | Yes / No |
| **Option Status** | Active / Inactive |
| **[Branch] Addon Offered / Addon Price / Addon Offer Price** | One group of three per branch, exactly like the product pricing columns |

:::danger A product listed here has its whole menu replaced
Every group and option for that product is rebuilt from these rows. **Anything you do not list is removed from it.** Export, edit, re-upload — never type a partial sheet by hand.
:::

:::info Leaving the tab alone changes nothing
A product you do not list keeps the addons it has. An empty Addons tab means "do not touch any menu", so you can use the workbook for ordinary product edits and ignore the second tab entirely.
:::

:::warning Do not delete the Group ID and Option ID columns on update
A live cart stores its addons by option ID. A sheet that cannot send those ids back recreates every option on every upload, which empties the cart of every customer holding that dish. Export, edit in place, upload.
:::

Limits per upload: **4000 addon rows** across at most **500 dishes**.

## Languages

Translatable fields — name, description and others — appear once per active [language](/docs/admin/languages).

:::tip Fill the default language at minimum
Untranslated languages fall back to the default, so a partial sheet still works. Leaving the *default* language blank does not.
:::

## Product types

The type column accepts: `none`, `veg`, `non_veg`, `chemical`, `eggetarian`, `medical`.

:::warning Type affects how products are displayed and filtered
Grocery apps commonly filter by veg/non-veg, and mislabelling has real consequences for customers with dietary or religious requirements. Get this column right.
:::

## Images

Image columns are validated during the import.

:::warning Upload images before importing
The sheet references images by path. Referencing a file that has not been uploaded fails validation for that row.
:::

## Validation happens before anything is written

The file is validated first, and errors are reported per row and per cell.

:::tip Test with five rows before importing five hundred
Import a handful first, check the result in the catalogue — pricing, stock, images, the right branch, the right language — then run the full file. Fixing five bad rows is trivial; unpicking five hundred is not.
:::

## Bulk Update

Bulk Update changes existing products. Export the current data, edit it, and upload it back.

:::danger Bulk Update overwrites — there is no undo
A blank cell can clear a value, and a mistyped price applies immediately to every affected product across every branch.

Before any bulk update:

1. Take a [database backup](/docs/installation/database-migration#routine-backups)
2. Export the current data as your rollback copy
3. Change only the columns you intend to change
:::

:::warning Watch for spreadsheet auto-formatting
Excel and Google Sheets silently mangle data: leading zeros are stripped from SKUs, long numbers become scientific notation, and text that looks like a date gets converted. Format those columns as **Text** before editing, and check a sample after saving.
:::

## Large imports run in the background

Product bulk import is dispatched as a queued job.

:::danger No cron, no import
The import is processed by the queue. Without a [queue worker](/docs/admin/cron-jobs#the-queue-worker) running, the file uploads and reports as accepted but nothing is ever created. Check the pending-jobs count under **Settings → Cron Jobs** if an import appears to do nothing.
:::

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Upload rejected | Wrong format, or over 20 MB | Use `.xlsx` under 20 MB; split the file |
| Column errors on a valid-looking file | Sheet from another installation or an older version | Download a fresh sample |
| Import accepted, nothing appears | No queue worker running | Set one up from the **Queue Worker** card on [Cron Jobs](/docs/admin/cron-jobs#the-queue-worker) |
| Products created but invisible | Not listed at any branch | Set the Listed column |
| Variants became separate products | Product Name differs between the rows | Use exactly the same Product Name on every variant row |
| Prices wrong at one branch only | Edited the wrong branch's column group | Check the column headings |
| SKUs lost leading zeros | Spreadsheet auto-formatting | Format the column as Text |
| Images missing | Referenced files not uploaded | Upload first, then import |
| Update wiped values | Blank cells overwrote them | Restore from backup |

## Checklist

- [ ] Fresh sample downloaded from **your** panel
- [ ] Backup taken before any bulk update
- [ ] Handles shared correctly across variant rows
- [ ] Listed and price set for every branch that should sell the product
- [ ] Default language filled
- [ ] Product type correct
- [ ] Images uploaded first
- [ ] Five-row test import verified
- [ ] Cron heartbeat green
