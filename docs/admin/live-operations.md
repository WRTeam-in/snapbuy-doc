---
id: live-operations
title: Live Operations
sidebar_position: 36
---

# Live Operations

Menu path: **Live Operations**

One board for everything that needs a person right now: open orders by step, open returns by step, which riders are free, and what has run out of stock. It refreshes itself, so it can be left on a screen in the store all day.

![Live Operations](/images/panel/live-operations.png)

:::info This is a working board, not a report
Nothing here is a number you read and forget — every card is an order you can move, hand to a rider or open. For history and exports use [Orders](/docs/admin/orders) and [Reports](/docs/admin/reports).
:::

## Who can open it

| Login | Sees |
| --- | --- |
| **Super admin / admin staff** | Every open order and return in the selected country and zone |
| **Branch login** | Only orders that contain its own items, only those items, and the riders of its own zone — exactly like its order list |

The page needs the **`order_list`** permission. The **Return Requests** board is shown only to a login that also has **`return_request_list`**. See [Roles & Permissions](/docs/admin/roles-permissions).

## Staying up to date

The badge beside the title says how the page is kept fresh.

| Badge | Meaning |
| --- | --- |
| **LIVE** (green) | Realtime is connected. Updates arrive the moment something changes; the page also reloads once a minute as a safety net. |
| **Auto refresh** (amber) | Realtime is off or not reachable, so the page checks for changes every 15 seconds. |
| **Paused** (grey) | The last few checks did not come back. Click the refresh button, and check that the panel is still reachable. |

The line under the title shows how long ago the data was fetched.

:::tip Realtime makes the board a dispatch screen
With the socket server running, a new order appears on the board as it is placed — with **Sound on**, a chime plays too. Without it, the worst case is a 15-second wait. See [Socket URL setup](/docs/app-customer/socket-url-setup).
:::

## The filters along the top

| Control | What it does |
| --- | --- |
| **Country** | Limits the board to one country. Shown when more than one country is set up. |
| **Zone** | Limits it further to one zone. A branch login is fixed to its own zone. |
| **Period** | How far back open orders are listed: **Today**, **Last 2 days** (default), **Last 7 days**, **Last 30 days**. |
| **Sound on / off** | Plays a short sound when a new order arrives. |
| **Waiting limits** | Opens the limits panel described below. |
| **Refresh** | Fetches now, without waiting for the next check. |

:::warning The period hides old open orders, it does not close them
E-commerce orders are always looked at over at least the last 7 days, because they take days anyway. Anything still open and older than the period simply does not appear here — widen the period, or work it off in the full [Orders](/docs/admin/orders) and [Return Requests](/docs/admin/return-requests) lists. The board itself lists at most the newest 300 open orders, and says so under the columns when it hits that.
:::

## Three boards

| Tab | Shows |
| --- | --- |
| **Quick** | Quick-commerce orders — the ones measured in minutes |
| **eCommerce** | Shop orders, which are carried by a rider, a courier booking or a typed-in waybill |
| **Return Requests** | Open returns, by the step they are stuck at |

The number on each tab is how many cards it holds; it turns red when some of them have a problem.

Columns are the steps of that flow — **New → Preparing → Ready for Pickup → Picked Up** for quick orders, **New → Processed → Shipped → Out for Delivery** for e-commerce, and **To review → Pickup → Refund** for returns. Cards with a problem come first, then whoever has waited longest.

## The problem chips

To the right of the tabs is one chip per problem, with a count. Click a chip to show only those cards; click it again, or **Show all**, to go back.

| Chip | Raised when |
| --- | --- |
| **Waiting to accept** | A new order has sat in **New** longer than the accept limit |
| **No rider** | A quick delivery order is being prepared or is ready, and no rider is assigned |
| **Slow to prepare** | A quick order has been in preparation longer than the prepare limit |
| **Running late** | A quick delivery order is older than the deliver limit, or the order is already flagged late |
| **No rider location** | An out-for-delivery order with a rider has sent no location for longer than the tracking limit |
| **Waiting to review** | A return has waited for a decision longer than the review limit |
| **No pickup** | An accepted return has neither a rider nor a waybill |
| **Slow pickup** | A return has been in the pickup step longer than the pickup limit |
| **Refund pending** | A received return has not been refunded within the refund limit |

### Waiting limits

**Waiting limits** opens a small panel where each of those limits is set, in minutes.

| Limit | Default |
| --- | --- |
| Accept a new order within | 5 min |
| Prepare within | 15 min |
| Deliver a quick order within | 45 min |
| Rider location missing after | 10 min |
| Review a return within | 60 min |
| Pick up a return within | 240 min |
| Refund after receiving within | 1440 min (24 h) |

:::info Limits are saved in the browser, not on the server
They are the thresholds this screen flags at, so each desk can run to its own pace. Another computer — or the same one after clearing site data — starts again from the defaults above. Nothing here changes an order; it only decides when a card is highlighted.
:::

## What a card tells you

| On the card | Meaning |
| --- | --- |
| **#order number** | Click the card to open the order |
| **Clock** | How long the order has been in **this** step, not its total age |
| **Customer · Branch** | Who ordered, and which branch the items come from |
| **Carrier line** | The rider, courier or waybill carrying it — red **Not assigned** when nobody does yet |
| **Total** | The order total in its own currency |
| **Items · payment method** | How many items, and how it is being paid |
| **ⓘ** | Hover or tap for the customer's phone, address, order note and item list, without leaving the board |
| **⇄** | Move the order to a later step from a menu — for touch screens and keyboards |
| **Tags** | The problems this card has |

### Moving an order along

Drag a card into a later column, or use the **⇄** menu. Only steps that are genuinely later in that order's own flow are offered; cancelling and returning stay on the order page. While dragging an order that may be completed, a **drop here to mark as delivered** strip appears at the bottom.

A parcel a courier is already holding cannot be dragged — its steps come from the courier's own tracking feed.

:::info Moving an e-commerce order asks who carries it
When an order reaches a step that needs a carrier, a small window offers only the ways that zone allows: **a rider** (pick from the list, with each one's current load), **a courier** (opens the order with its items ready to book), or **a tracking number** you type in yourself. If the zone has no delivery method turned on, it says so — fix it in [Zones](/docs/admin/zones).
:::

## Under the board

The board runs the full width of the page; today's numbers and the riders sit below it, side by side.

![Today and riders, under the board](/images/panel/live-operations-today.png)

| Block | Shows |
| --- | --- |
| **Today** | Orders delivered today, riders free, riders busy |
| **Stock** | How many listed stock rows are out of stock and how many are below their alert level, in the active branches of this scope — click through to Stock Management |
| **Delivery Boys** | Active riders in scope, free ones first, with how many open orders each carries and how many they delivered today |

:::tip "Free" means no open order in the period
Riders have no online switch in SnapBuy, so the board counts work, not presence. A rider shown as free is one with nothing open in the selected period.
:::

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Badge says **Auto refresh**, never **LIVE** | The socket server is not configured or not reachable | Check the realtime setup — the board still works, 15 seconds behind |
| Badge says **Paused** | The panel could not be reached for two checks in a row | Click refresh; check the server and your connection |
| Board is empty but orders exist | They are older than the chosen period, or outside the chosen country or zone | Widen the period, or clear them from the Orders list |
| No **Return Requests** tab | The login lacks `return_request_list` | Grant it in [Roles & Permissions](/docs/admin/roles-permissions) |
| A card will not drag | It has no later step, it is already moving, or a courier holds the parcel | Use the order page, or let the courier's tracking move it |
| Everything is flagged late | The limits are tighter than how your shop actually runs | Raise them under **Waiting limits** |
| A branch login sees fewer orders | By design — a branch sees only orders containing its own items | Nothing to fix |
| No sound on a new order | Sound is off, or the browser has not been interacted with yet | Turn **Sound on**, then click once anywhere on the page |

## Checklist

- [ ] The staff who dispatch have `order_list`, and `return_request_list` if they handle returns
- [ ] Realtime configured, so the badge reads **LIVE**
- [ ] Period set to how long your orders really stay open
- [ ] Waiting limits set to your own service promises, on each desk's browser
- [ ] Every zone has at least one delivery method turned on
