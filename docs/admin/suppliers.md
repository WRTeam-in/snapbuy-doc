---
id: suppliers
title: Suppliers
sidebar_position: 44
---

# Suppliers

Menu path: **Purchases → Suppliers**

The people and companies you buy stock from. A supplier record holds their contact and tax details, payment terms, bank details and files, and shows everything you have ordered, received, been billed, paid and returned — with the balance you owe.

![Suppliers](/images/panel/suppliers.png)

The list shows each supplier's contact, tax number, location, payment terms, last purchase, **Balance due**, **Overdue** and opening balance. Filter by status, country and balance (owed, overdue, in credit).

## Adding a supplier

**Add supplier**:

![Adding a supplier](/images/panel/supplier-form.png)

| Section | Fields |
| --- | --- |
| **Supplier details** | **Name** (the name your team knows them by), **Legal name** (as on their tax registration), contact person, phone, **Email** (purchase orders are emailed here), **Status** |
| **Tax details** | **Country**, **State / Province / Region** and **Tax registration**. The supplier's state against your branch's decides local or inter-state tax on purchases. A registered supplier needs a tax number, checked against the country's format. Leave it empty for an unregistered supplier. |
| **Address** | Address, city, postal code |
| **Payment and bank** | **Payment terms (days)** — bills are due this many days after the invoice date, `0` means due on receipt. **Bank details** (account holder, account number, bank / branch code, payment ID), stored encrypted and shown only to people who handle payments. |
| **Opening Balance** | What was unpaid before you started using purchases here, and the date (**As of**). Negative if they owe you. |
| **Branches** | **All branches in** the country, or **Only chosen branches** |
| **Notes and files** | Notes, plus contracts, licences or price lists — PDF or image, up to 10 MB each |

An **Inactive** supplier keeps its history but cannot get new purchase orders.

:::info Branch suppliers
A branch that buys and pays for itself can add its own suppliers; only that branch and head office see them unless head office shares them with other branches. Other branch logins use the suppliers head office gives them. See [Purchase Settings](/docs/admin/purchase-settings#who-buys-and-pays).
:::

## The supplier page

![A supplier](/images/panel/supplier-view.png)

| Part | What it shows |
| --- | --- |
| **Balance** | What you owe now, what is due and overdue, and an ageing bar: not yet due, 1–30, 31–60, 61–90 and over 90 days late. **Record payment** and **Apply credit** start from here. |
| **Opening Balance**, **Bank details**, **Files** | Bank details are masked until you press **Show** |
| Tabs | **Purchase orders**, **Stock receipts**, **Bills**, **Payments**, **Returns & debit notes**, **Statement** and **Products bought** (total received, last received date, last cost) |

The **Statement** lists every bill, payment, return and refund for a period with a running balance, from the balance brought forward to the closing balance. When branches pay for themselves, pick the paying party to see its own statement.

## Permissions

| Permission | Allows |
| --- | --- |
| **View suppliers** | The list and supplier pages |
| **Add suppliers** / **Edit suppliers** / **Delete suppliers** | Changing them. A supplier used on purchase orders or receipts cannot be deleted; set it inactive instead. |
