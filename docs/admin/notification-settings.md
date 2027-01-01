---
id: notification-settings
title: Notification Settings
sidebar_position: 24
---

# Notification Settings

Menu path: **Settings → Notification Settings**

A switchboard for every automatic notification SnapBuy sends. Each **event** can be turned on or off independently, per **audience**.

![Notification settings page](/images/panel/notification-settings-page.png)

## Audiences

| Audience | Receives |
| --- | --- |
| **Customer** | Order updates, wallet activity, promotions, chat replies |
| **Delivery Boy** | Order assignments, salary, wallet, withdrawal outcomes |
| **Admin** | Chat messages, withdrawal requests |

Filter by audience, or search by event name, to find what you need.

## The events

Grouped by area. The same underlying event often exists separately per audience — assigning an order notifies both the customer and the rider, and each can be switched independently.

### Orders

| Event | Audience |
| --- | --- |
| `assign_order_customer` | Customer — a rider has been assigned |
| `assign_order_delivery_boy` | Delivery boy — you have a new order |
| `order_item_status_customer` | Customer — item status changed |
| `order_item_cancelled_customer` | Customer — item cancelled |
| `order_item_returned_customer` | Customer — return processed |
| `order_item_delivery_estimate_customer` | Customer — the promised delivery date changed |
| `order_status_ready_for_pickup_customer` | Customer — a [self pickup](/docs/admin/self-pickup) order is waiting at the branch |
| `payment_failed_customer` | Customer — payment failed |
| `bank_transfer_submitted_admin` | Admin — a customer uploaded [bank transfer](/docs/admin/payment-gateway#bank-transfer) proof to check |
| `bank_transfer_rejected_customer` | Customer — their bank transfer was rejected, with the reason |

#### Estimated delivery date

`order_item_delivery_estimate_customer` tells a customer that the delivery date promised for one item has moved.

The first estimate is set automatically when the order is placed: **order date + the zone's eCommerce Delivery Days**. If that field is `0`, the item carries no estimate.

You revise it from **Orders → open the order → the item's Estimated delivery date → Save**.

| Behaviour | Detail |
| --- | --- |
| Applies to | **eCommerce** orders only — quick-commerce orders are delivered within the hour |
| Editable until | The item is delivered, cancelled or returned |
| Sends when | The saved date actually differs from the previous one — re-saving the same date sends nothing |
| Carries | Both dates, as `{estimated_delivery_date}` and `{previous_delivery_date}` |

:::tip Say what changed, not just what is new
The template has the old date as well as the new one. "Now expected by 18 Mar, was 14 Mar" reads as an honest update; "Expected by 18 Mar" on its own reads as a fresh promise and generates support tickets.
:::

### Wallet and money

| Event | Audience |
| --- | --- |
| `wallet_recharged_customer` | Customer |
| `wallet_recharge_failed_customer` | Customer |
| `wallet_admin_credit_customer` | Customer — you credited them manually |
| `wallet_cashback_customer` | Customer |
| `wallet_referral_bonus_customer` | Customer |
| `wallet_refund_cancelled_customer` | Customer |
| `wallet_refund_returned_customer` | Customer |
| `wallet_credited_delivery_boy` | Delivery boy |
| `wallet_debited_delivery_boy` | Delivery boy |
| `salary_paid_delivery_boy` | Delivery boy |
| `received_from_customer` | Cash collected |
| `withdrawal_request_admin` | Admin — a rider requested a payout |
| `withdrawal_status_delivery_boy` | Delivery boy — request approved or rejected |

### Products

| Event | Audience |
| --- | --- |
| `back_in_stock_customer` | Customer — an out-of-stock product they asked to be told about is orderable again |

### Account

| Event | Audience |
| --- | --- |
| `welcome_customer` | Customer — on signup |
| `password_changed_customer` | Customer |
| `account_status_customer` | Customer — account enabled/disabled |
| `account_status_delivery_boy` | Delivery boy |

### Marketing and content

| Event | Audience |
| --- | --- |
| `promo_code_customer` | Customer |
| `new_blog_customer` | Customer |
| `cart_reminder_first_customer` | Customer — see [Cart Settings](/docs/admin/cart-settings) |
| `cart_reminder_interval_customer` | Customer |

### Purchases and stock

Admin only, email and push.

| Event | Audience |
| --- | --- |
| `purchase_bills_due_admin` | Admin — daily list of supplier bills due soon and overdue. See [Bills and Supplier Payments](/docs/admin/purchase-bills-payments#reminders). |
| `stock_expiry_digest_admin` | Admin — daily list of batches expired today and expiring soon, per branch |
| `stock_transfer_incoming_admin` | Admin — a [stock transfer](/docs/admin/stock-transfers) is on its way to their branch |
| `recurring_expense_created_admin` | Admin — a [recurring expense](/docs/admin/expenses#recurring-expenses) was created and is due |

The two daily lists go out at 08:00 in each country, once a day.

The [POS](/docs/admin/pos) plugin adds three customer messages: **POS purchase**, **POS return** and **POS bill cancelled**.

### Chat

| Event | Audience |
| --- | --- |
| `chat_message_customer` | Customer |
| `chat_message_delivery_boy` | Delivery boy |
| `chat_message_admin` | Admin |

## Courier updates

Two extra controls appear at the top of this page once a shipping plugin is installed:

| Setting | Options | What it decides |
| --- | --- | --- |
| **Customer Notifications for Courier Updates** | `On delivery only` (default), `On every courier update`, `Never` | Whether SnapBuy messages the customer while a parcel travels |
| **Parcels the courier brings back** | `Settle the line` (default), `Only flag it for staff` | What happens to an item whose parcel came back undelivered |

:::warning The courier already messages your customer
Leave the first on **delivery only** unless you have switched the carrier's own SMS off, or customers hear about the same scan twice. The second moves money: **settle** returns the stock, reverses the tax and refunds a prepaid customer. See [Shiprocket](/docs/admin/shiprocket-addon).
:::

## What to leave on

:::danger Never disable order status notifications
`assign_order_delivery_boy` is how riders learn they have work. `order_item_status_customer` is how customers know their order is moving. Turning these off produces immediate operational failure — riders miss orders and customers phone support.
:::

:::tip Where trimming is reasonable
Marketing events — `promo_code_customer`, `new_blog_customer`, cart reminders — are the ones worth being selective about. Over-notifying gets your app's notifications disabled entirely, which then costs you the order updates too.
:::

:::warning `password_changed_customer` is a security signal
It tells a customer their password changed. If an account is compromised, this is often the first thing they notice. Leave it on.
:::

## What a switch here does not do

Turning an event **on** only permits it. Delivery still needs:

| Requirement | Why |
| --- | --- |
| [Firebase](/docs/admin/firebase-settings) configured, including `config/firebase.json` | Push cannot be sent without it |
| [Cron job](/docs/admin/cron-jobs) running | Notifications are queued jobs |
| A [template](/docs/admin/notification-templates) for the event | No template, no message body |
| The customer granted notification permission | Nothing can be delivered otherwise |

:::danger "The event is enabled but nothing arrives"
Work through it in this order: cron heartbeat green → `config/firebase.json` exists → the template has content → the device granted permission. In practice it is almost always the first two.
:::

## Wording

This page controls **whether** a message is sent. **What it says** comes from [Notification Templates](/docs/admin/notification-templates).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Nothing sends at all | Cron or Firebase not set up | Check [Cron Jobs](/docs/admin/cron-jobs), [Firebase](/docs/admin/firebase-settings) |
| One event silent, others fine | That event disabled, or its template empty | Enable it; check the template |
| Riders miss new orders | `assign_order_delivery_boy` disabled | Re-enable it |
| Customers complain of too many messages | Marketing events all on | Disable the promotional ones |
| Message arrives in the wrong language | Template not translated | Add translations |
| Admin misses withdrawal requests | `withdrawal_request_admin` disabled | Enable it |
