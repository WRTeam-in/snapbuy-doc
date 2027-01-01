---
id: self-pickup
title: Self Pickup
sidebar_position: 33
---

# Self Pickup

Menu path: **Orders → Self Pickup**

Lets a customer order in the app and collect at the branch instead of paying for delivery. Nothing is dispatched, no rider is involved, and the order is closed when the customer walks out with it.

![Self pickup orders list](/images/panel/self-pickup-orders.png)

## Turning it on

Pickup is a **per-branch** setting, because it is the branch counter that hands the goods over.

**Branches → edit a branch → Fulfillment**

| Field | Meaning |
| --- | --- |
| **Service Modes** | `Home delivery only`, `Self pickup only`, or `Delivery and pickup` |
| **Pickup Channels** | Which channels may collect — `Quick`, `eCommerce` or `Both`. Only shown when the branch serves both channels. |

![Service modes on a branch](/images/panel/branches-service-modes.png)

:::danger The branch address is what the customer drives to
Pickup shows the customer the branch's address, map position, phone number, preparation time and opening hours. Fix a wrong address before you switch pickup on — see [Branches](/docs/admin/branches).
:::

:::warning A pickup-only branch never receives delivery orders
Setting **Self pickup only** removes the branch from home delivery in its zone. If it is the only branch in that zone, delivery stops there entirely.
:::

## What the customer pays

| Charge | On a pickup order |
| --- | --- |
| Delivery charge | **Not charged** |
| Surge charge | **Not charged** |
| Additional charges | Charged when the charge is marked for pickup |
| Free-delivery coupons | Not offered — there is nothing to deliver |

Each additional charge on a [zone](/docs/admin/zones) carries an **Applies to** setting:

| Applies to | Billed on |
| --- | --- |
| **Delivery** | Home delivery orders only |
| **Pickup** | Self pickup orders only |
| **Both** | Every order in the zone |

:::tip Use "Pickup" for a counter or packing fee
A packing fee that only makes sense when someone collects — or a handling fee you charge only on delivery — is what the **Applies to** switch is for. A charge left on **Both** is billed to everyone.
:::

## The pickup order flow

A pickup order walks a shorter route than a delivery, on **both** channels:

| # | Status |
| --- | --- |
| 1 | Payment Pending *(online payment only)* |
| 2 | Received |
| 3 | Preparing |
| 4 | Ready for Pickup |
| 5 | Delivered — shown to the customer as **Collected** |

Cancelled is available throughout. There is no Shipped, no Out for Delivery and no Picked Up — those are rider steps.

:::info Status is set order-wise, not item-wise
An eCommerce delivery order moves item by item. A pickup order is one branch, one hand-over, so the whole order moves together — the panel refuses item-wise updates on a pickup order.
:::

### Pickup code

When **Generate OTP** is on in [App Settings](/docs/admin/app-settings#otp-generation), every pickup order — on both channels — gets a pickup code the customer sees on their order in the app. Marking the order **Delivered** (collected) asks for it:

1. Ask the customer for the code on their order.
2. Type it and press **Mark collected**. A wrong code is refused, and repeated wrong tries are blocked for a while.

**Hand over without code** is offered only to a super admin, for a customer who cannot show the code. It needs a reason, which is saved in the order history as **Handed over without code**.

### What is not available on a pickup order

| Feature | Why |
| --- | --- |
| Assigning a delivery boy | Nobody delivers it |
| Courier tracking | There is no shipment |
| Estimated delivery date | The branch's preparation time is the wait |

:::warning A billing address is still required
Even though nothing is shipped, a pickup order needs a billing address — invoices and tax depend on it.
:::

## Cash on collection

A COD pickup order is paid at the counter when it is collected. The payment is recorded against the order the moment you mark it collected; no rider cash-collection ledger is involved.

:::danger Mark it collected only after the customer has it
Marking collected closes the money on a COD order. Do it at hand-over, not when the bag is packed — that is what **Ready for Pickup** is for.
:::

## Working the list

**Orders → Self Pickup** shows only pickup orders; **Orders** shows only home delivery. The two pages otherwise behave the same way — see [Orders](/docs/admin/orders).

On a pickup order the location column shows the **branch** rather than the customer's city, because that is where the order is waiting.

:::tip Notify the customer at "Ready for Pickup"
The `order_status_ready_for_pickup_customer` notification is what tells someone their order is waiting at the counter. Make sure it is enabled in [Notification Settings](/docs/admin/notification-settings), or customers will keep phoning the branch.
:::

## Permissions

Self pickup has its own permissions, separate from delivery orders, so counter staff can be given pickup and nothing else:

`self_pickup_order_list`, `self_pickup_order_update`, `self_pickup_order_delete`

See [Roles & Permissions](/docs/admin/roles-permissions).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Pickup not offered in the app | Branch's service mode is delivery only | Set **Delivery and pickup** or **Self pickup only** |
| Pickup offered on the wrong channel | **Pickup Channels** is set to one channel | Change it to Both |
| Customer charged for delivery | The order is a delivery order, not pickup | Check the order's mode chip in the list |
| An extra fee appears on pickup orders | An additional charge is set to **Both** | Set its **Applies to** to Delivery |
| Cannot assign a delivery boy | Correct — pickup orders have no rider | Move the order through Preparing → Ready for Pickup |
| Cannot update one item's status | Pickup orders move order-wise | Update the whole order |
| Cannot mark a pickup order collected | The pickup code is required | Get the code from the customer's order in the app; a super admin can hand over without it, with a reason |
| Customer never told it was ready | The Ready for Pickup notification is off | Enable it in Notification Settings |

## Checklist

- [ ] Branch's service mode set, with the right pickup channels
- [ ] Branch address, map pin, phone and opening hours correct
- [ ] Preparation time set on the branch
- [ ] Additional charges reviewed for **Applies to**
- [ ] Ready for Pickup notification enabled
- [ ] Counter staff given the self-pickup permissions
- [ ] One test pickup order taken through to Collected
