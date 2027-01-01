---
id: purchase-bills-payments
title: Bills and Supplier Payments
sidebar_label: Bills & Supplier Payments
sidebar_position: 46
---

# Bills and Supplier Payments

Menu path: **Purchases → Bills** and **Purchases → Supplier payments**

A **bill** is the supplier's invoice entered in SnapBuy: it records what you owe and fixes the cost of the stock it covers. A **supplier payment** records money paid against bills. Together they keep each supplier's balance, due dates and ageing right.

## Bills

![Bills](/images/panel/purchase-bills.png)

The list shows the bill number, supplier invoice, supplier, branch, due date, status, total and **Balance due**. Filter by status (open, paid, cancelled…), branch, paying party, supplier and date. **Overdue** marks bills past their due date; **Pays for itself** marks bills of a branch that pays its own suppliers.

### Entering a bill

**Create bill** on a stock receipt or purchase order fills the bill from what was received. **New bill** starts an empty one.

![A bill](/images/panel/purchase-bill-view.png)

| Field | What it does |
| --- | --- |
| **Supplier invoice no.** / **Supplier invoice date** | From the supplier's invoice. The due date follows from the supplier's payment terms. |
| **Place of Supply** | Decides local or inter-state tax |
| **Prices** | **Exclude tax** or **Include tax** |
| **Add charges to item cost** | Spreads freight, packing and other charges over the items' cost |
| **Input tax** | Whether tax on this bill can be claimed back. When the branch cannot claim input tax, the tax is added to the item cost. |
| Lines | **Qty**, **Unit price**, **Discount**, **Tax %**. Each line shows what was received and its **Net cost**. A price that differs from the order, or a quantity above what was received, is flagged. |
| **Bill discount** | Taken off the whole bill and shared across the items |
| **Round Off** | Leave empty to round the total to a whole amount |

The summary compares the bill with what was received at order prices and says if it is more or less.

**Save Draft** keeps it as a draft (**Draft #id**). **Save & post** gives it its number (`BILL-MUM-2627-0001`): the amount becomes owed to the supplier, and the item costs follow the bill — stock value, cost of goods sold and profit use the billed cost.

Attach the supplier's invoice under **Files** after saving.

**Cancel bill**, with a reason, removes what is owed and returns item costs to the receipt's cost.

## Supplier payments

![Supplier payments](/images/panel/supplier-payments.png)

Every payment and refund: number, date, supplier, branch, method, amount, how much is **Applied** to bills, **Advance left** and status.

### Recording a payment

**Record payment** on a bill, on a supplier, or here.

![Recording a payment](/images/panel/supplier-payment-form.png)

1. Choose the **Branch** (or **Head office**) and **Supplier**. The supplier's amount owed, unused credit and overdue amount show under it.
2. **Payment Type**: **Money paid**, or **Refund received** when the supplier pays you back.
3. Enter the **Amount** and **Payment Method**: Cash, Bank transfer, UPI, Cheque (needs the cheque number and date), Card, Other, or **Cash from POS drawer**.
4. Add a **Reference** (UTR or payment ID) and note.
5. Under **Apply to bills**, the oldest bills are filled first. Change the amounts if you like. Anything not applied stays as an **advance** for later bills.
6. **Save payment**. It gets a number like `PAY-MUM-2627-0001`.

A refund must use up the same amount of unused credit (advances or debit notes).

:::info Cash from POS drawer
With the [POS](/docs/admin/pos) plugin, a branch payment can be taken from the cash drawer of a shift open at that branch. The cash-out is added to the shift and shows in its drawer count. If the shift has closed when the payment is cancelled, record the cash back on the register instead.
:::

### Applying credit

**Apply credit** on a bill or supplier uses advances and debit notes against unpaid bills. An applied amount can be removed later; it becomes unused credit again.

**Cancel payment**, with a reason, puts what it paid back on the bills as unpaid. This cannot be undone.

## Who pays

By default head office pays every supplier and holds all bills and balances. In [Purchase Settings](/docs/admin/purchase-settings#who-buys-and-pays), a branch can be switched to **Buys and pays for itself**: it then sees and pays its own bills, and its supplier balances are kept apart from head office's. Branch logins of a branch that head office pays for do not see bills or payments.

## Reminders

Admins get a daily email and push of bills due soon and overdue, once per country at 08:00. The window is **Remind about bills due within (days)** in Purchase Settings. The template is **Supplier bills due and overdue (daily)** in [Notification Templates](/docs/admin/notification-templates).

## Permissions

| Permission | Allows |
| --- | --- |
| **View purchase bills** / **Create purchase bills** / **Edit draft purchase bills** | Bills |
| **Cancel purchase bills** | Cancelling a posted bill |
| **View supplier payments** / **Record supplier payments** | Payments, refunds and applying credit |
| **Cancel supplier payments** | Cancelling a payment |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **Head office pays for this branch's purchases…** | The branch does not pay for itself. Enter the bill or payment as head office, or switch the branch in Purchase Settings. |
| **Enter the supplier's invoice number** | Required before posting |
| **The amount is more than what is still due on the bill** | Lower the applied amount; the rest stays as an advance |
| **This branch has no open POS shift to take the cash from** | Open a shift on a register at that branch, or pick another method |
| A bill total differs from the receipt | The flags on each line show price or quantity differences from what was received |
