---
id: orders
title: Orders Workflow
sidebar_position: 35
---

# Orders Workflow

Menu path: **Orders**

Orders move through a fixed sequence of statuses. **The sequence differs by sales channel** — quick commerce and eCommerce are not the same flow.

![Orders list](/images/panel/orders-list.png)

## Two flows, one order list

### Quick commerce

```
Payment Pending → Received → Preparing → Ready for Pickup
    → Picked Up → Out For Delivery → Delivered
```

Plus **Cancelled** at any point before delivery.

### eCommerce

```
Payment Pending → Received → Processed → Shipped
    → Out For Delivery → Delivered
```

Plus **Cancelled**, and **Returned** after delivery.

| Status | Quick | eCommerce | Meaning |
| --- | :---: | :---: | --- |
| Payment Pending | ✓ | ✓ | Awaiting payment confirmation |
| Received | ✓ | ✓ | Accepted by the branch |
| **Preparing** | ✓ | — | Being picked and packed |
| **Ready for Pickup** | ✓ | — | Waiting for the rider |
| **Picked Up** | ✓ | — | Rider has collected it |
| Processed | — | ✓ | Packed for dispatch |
| Shipped | — | ✓ | Handed to the carrier |
| Out For Delivery | ✓ | ✓ | On its way to the customer |
| Delivered | ✓ | ✓ | Completed |
| Cancelled | ✓ | ✓ | Cancelled |
| **Returned** | — | ✓ | Returned after delivery |

:::info Why quick has three extra statuses
Quick commerce is fulfilled from a nearby [branch](/docs/admin/branches) with a rider who physically collects the order, so *Preparing / Ready for Pickup / Picked Up* give the branch and the rider a shared view of the handover. eCommerce goes through packing and shipping instead.
:::

:::warning Do not expect Processed or Shipped on a quick order
They are not part of that flow and will not appear. If someone is looking for "Shipped" on a quick-commerce order, they are looking at the wrong channel's vocabulary.
:::

## Payment Pending

An order sits here until payment is confirmed.

:::danger Orders stuck in Payment Pending usually mean a missing webhook
If money left the customer's account but the order never left this status, the gateway's callback never reached your server. See [Payment Gateways — Webhooks](/docs/admin/payment-gateway#webhooks).

Check this before assuming the customer did not pay — you may be about to cancel an order that was paid for.
:::

Cash on Delivery orders skip straight to **Received**.

### Mark as Paid

When the money reached your account but the gateway never told SnapBuy, open the order: a **Payment pending** card offers **Mark as Paid**. Confirm the amount and method, and the order moves to **Received** and the customer is told it is placed. This cannot be undone, so check your gateway dashboard first. It needs the order update permission.

### Bank transfer orders

An order paid by [bank transfer](/docs/admin/payment-gateway#bank-transfer) waits in Payment Pending until someone checks the customer's proof. The order page shows the **Payment proof** with **Accept payment** and **Reject payment**. Filter the list by the **Bank transfer** payment method to find them.

### Needs attention

The dashboard's **Needs attention** cards — **Orders to accept**, **Waiting for delivery boy**, **Late deliveries** — open this list already filtered. The filter shows as a badge at the top; clear it to see every order.

## Assigning a delivery boy

Assign a rider from the order. On assignment:

- The rider is notified (`assign_order_delivery_boy`)
- The customer is notified (`assign_order_customer`)
- The order appears in that rider's [portal](/docs/admin/delivery-boy-portal)


:::warning Riders only see a restricted set of statuses
In their own portal, a rider can move a **quick** order through *Ready for Pickup → Picked Up → Out For Delivery → Delivered*, and an **eCommerce** order only between *Out For Delivery* and *Delivered*.

Everything earlier in the flow is the branch's job, done from this panel. A rider cannot mark an order Received or Preparing.
:::

:::danger Notifications need cron and Firebase
Assignment notifications are queued jobs delivered by push. Without the [cron job](/docs/admin/cron-jobs) and [Firebase](/docs/admin/firebase-settings), riders are never told they have work — the order simply sits unassigned in their view.
:::

## Delivery OTP

If **Generate OTP** is enabled in [App Settings](/docs/admin/app-settings#otp-generation), the customer receives a code the rider must enter to mark the order delivered.

:::tip Enable it for cash orders at minimum
It is the cheapest proof of delivery you have and settles most "it never arrived" disputes without an investigation.
:::

## Cancelling

Orders can be cancelled up to delivery. Cancellation triggers `order_item_cancelled_customer`, and any refund follows your [payment gateway](/docs/admin/payment-gateway) or goes to the customer's [wallet](/docs/admin/wallet-withdrawals).

:::warning Cancelling releases reserved stock
Stock held against the order returns to available at the [branch](/docs/admin/branches#per-branch-stock-and-pricing) it was reserved from. If stock figures look wrong after a busy day, check for orders cancelled mid-flow.
:::

## Per-item status

Status is tracked at **item** level, not only for the order as a whole. A single order can have one item delivered and another cancelled or returned — which is why the customer notifications are named `order_item_*`.

:::tip This matters for partial refunds
Because items carry their own status, you can cancel or return one line without disturbing the rest of the order.
:::

## Shipping an item with a courier

With a shipping plugin installed, each eCommerce item offers three fulfilment doors — your own rider, **ship with the courier**, or a manually entered tracking number — according to what its [zone](/docs/admin/zones) allows. A booked item shows its waybill, label, pickup, tracking and failed-delivery actions, and its status then follows the carrier's own scans.

Every parcel across every order is also listed on its own page — see **[Shipments](/docs/admin/shipments)**, the dispatch desk, for bulk labels, manifests, pickups, tracking refresh and delivery receipts.

Full detail: [Shiprocket](/docs/admin/shiprocket-addon).

## Self pickup orders

A self-pickup order is collected by the customer at the branch, so it walks a shorter flow and has no rider: **Received → Preparing → Ready for Pickup → Collected**. They are listed on their own page, **Orders → Self Pickup**.

Full detail: [Self Pickup](/docs/admin/self-pickup).

## POS orders

Sales made at the counter with the [POS](/docs/admin/pos) plugin are orders too, marked with a **POS** chip, but they are kept on their own page: **POS → Orders**. Their status cannot be changed from the order page; voids and returns are done on the POS screen.

## Estimated delivery date

eCommerce items carry a promised delivery date, set when the order is placed from the zone's **eCommerce Delivery Days**.

To change it: open the order, find the item, pick a new date in **Estimated delivery date** and save.

| Rule | Detail |
| --- | --- |
| Available on | eCommerce **delivery** orders only — not self pickup |
| Editable until | The item is delivered, cancelled or returned |
| Notifies the customer | Only when the date actually changes |

The message sent is `order_item_delivery_estimate_customer` — see [Notification Settings](/docs/admin/notification-settings) and [Templates](/docs/admin/notification-templates).

## Invoices

Invoices are generated as PDFs, numbered with the prefix from [General Settings](/docs/admin/general-settings#number-prefixes). Paper size, logo, notes and the tax summary are set in [Invoice Settings](/docs/admin/invoice-settings), which also covers the delivery receipt printed for riders.

:::warning Invoice numbering is set at creation
Changing the prefix later does not renumber existing invoices. Set it during initial setup.
:::

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Order stuck in Payment Pending | Gateway webhook not received | Register the webhook; check HTTPS reachability. If the money arrived, use **Mark as Paid**. |
| **Mark as Paid** missing | Bank transfer order, POS order, or no order update permission | Bank transfers use Accept / Reject |
| Rider not notified of assignment | Cron or Firebase not working | Check [Cron Jobs](/docs/admin/cron-jobs), [Firebase](/docs/admin/firebase-settings) |
| Expected status missing | Wrong channel's flow | Quick and eCommerce use different statuses |
| Rider cannot advance the status | Riders only get a restricted set | Move it from the panel |
| Customer not notified of status changes | `order_item_status_customer` disabled | Enable it in [Notification Settings](/docs/admin/notification-settings) |
| Stock wrong after cancellations | Reserved stock released | Verify at the branch's variant record |
| Cannot mark delivered | Delivery OTP required and not entered | Get the code from the customer, or disable OTP |
