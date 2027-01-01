---
id: expenses
title: Expenses
sidebar_position: 48
---

# Expenses

Menu path: **Expenses**

What the store spends besides stock: rent, salaries, electricity, fuel, repairs and more. Expenses feed the **Profit and loss** report, so net profit is real profit.

![Expenses](/images/panel/expenses.png)

The page has three tabs: **Expenses**, **Recurring** and **Categories**. At the top: the total for the filters, what is **Unpaid**, and the top categories. Filter by country, status, category, payee, branch, paying party and date.

## Adding an expense

**Add expense**:

![Adding an expense](/images/panel/expense-form.png)

| Section | Fields |
| --- | --- |
| **Details** | **Date** (not in the future), **Category**, **Branch** (or **Head office (no branch)**), **Country**. **Paid to**: a supplier, or **Someone else** with a name (e.g. the landlord). **Supplier invoice no.** and **date** — needed to claim input tax. Note. |
| **Amount & tax** | **Amount**, **Prices** (exclude or include tax), **Tax rate** (from the country's rates, or **Other rate**), **Supply type** (local or inter-state). The **Total** box shows taxable value, tax and total. |
| **Payment** | **Paid now** — paid date, **Payment Method** (Cash, Bank transfer, UPI, Cheque, Card, Other, or **Cash from POS drawer**), reference. Or **Not paid yet** with a **Due date**. |
| **Files** | Bills or receipts: PDF or images, up to 10 MB each |

Saving numbers it like `EXP-MUM-2627-0001` (or `EXP-HQ-…` for head office). **Mark as Paid** settles an unpaid one later.

:::info Rider salaries
Delivery boy salaries and commissions are counted in the Profit and loss report automatically. Do not enter them under **Staff salaries**.
:::

**Cash from POS drawer** shows when a [POS](/docs/admin/pos) shift is open at the branch; the cash-out is added to that shift's drawer automatically.

A paid expense keeps its amount, tax, date, branch and payment. To change them, **Cancel** it with a reason and record it again.

## Recurring expenses

Rent, salaries, subscriptions: set them once and they are created on their date.

![Recurring expenses](/images/panel/expenses-recurring.png)

**New recurring expense** takes the same details as an expense plus a **Schedule**:

| Field | What it does |
| --- | --- |
| **Repeats** | **Weekly** (day of the week), **Monthly** (day of the month — in shorter months it is created on the last day) or **Yearly** (month and day) |
| **Starts** / **Ends** | The first date, and an optional last date |

Each one is created as **unpaid** on its date, for you to mark as paid. A job checks every hour and creates what is due in each country's own date; it runs with your [cron job](/docs/admin/cron-jobs).

**Pause** stops new expenses until you **Resume**; dates missed while paused are not created. **Delete** removes the template; expenses it already created stay.

## Categories

Ready-made categories: Rent, Staff salaries, Electricity, Internet & phone, Fuel & transport, Repairs & maintenance, Marketing, Packaging, Bank charges, Office supplies and Other. **Add Category** for more. A category in use cannot be deleted; switch it off instead. Branch logins see the categories but only head office manages them.

## Branch logins

A branch login sees its own branch's expenses. A branch that head office pays for records only paid cash expenses (cash or the POS drawer) — head office handles unpaid bills and recurring expenses for it. A branch that [buys and pays for itself](/docs/admin/purchase-settings#who-buys-and-pays) uses every method, unpaid expenses and recurring ones.

## Permissions

| Permission | Allows |
| --- | --- |
| **View expenses** / **Add expenses** / **Edit expenses** | Expenses and recurring expenses |
| **Cancel expenses** | Cancelling and deleting |
| **Manage expense categories** | The Categories tab |
| **Finance reports (profit and loss, expenses)** | The Expenses and Profit and loss reports — see [Reports](/docs/admin/reports) |
