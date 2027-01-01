---
id: pos
title: POS
sidebar_position: 54
---

# POS

Plugin type: **Feature** · Menu path: **POS** (its own group in the side menu, right after **Orders**)

A full-screen counter for your branches. The cashier scans or searches, takes cash, card or UPI and prints the invoice. It sells the same products, at the same prices, from the same stock and with the same tax as your app and website, so a counter sale and an online order never disagree about what is left on the shelf.

Install it the way every plugin installs — see [Plugins](/docs/admin/plugins).

![POS on the Plugins page](/images/panel/plugins-page.png)

## What it adds

| | |
| --- | --- |
| **Selling screen** | Barcode scanning, search, categories, product options, add-ons, held bills and keyboard shortcuts |
| **Registers and shifts** | Each branch has its own tills, each with its own invoice numbers. A shift opens with a cash count and closes with an X and a Z report. |
| **Returns, voids and credit notes** | Take back all or part of a bill, refund the way it was paid, to the wallet or as a credit note |
| **Discount limits** | Above the limit, a manager approves with their PIN |
| **Payment methods per country** | Cash, card, UPI and other by hand, plus QR codes and card machines that confirm themselves |
| **Works offline** | When the internet drops, the counter goes on selling for cash and sends the bills later |
| **POS orders and reports** | Counter sales get their own order list and their own reports |

## Before you install

| You need | Why |
| --- | --- |
| **SnapBuy 1.8.0 or newer** | The plugin refuses to install on an older core. See [System Updater](/docs/admin/system-updater). |
| **Your purchase code** | Entered once at install, like any plugin |
| **At least one active branch** | A sale always belongs to a branch: its price, stock and tax |
| A barcode scanner (optional) | Any USB or Bluetooth scanner that types like a keyboard works. No driver or setting is needed. |
| A receipt printer (optional) | POS prints through the browser's print window, on an 80 mm roll by default |

## Installing

1. Buy the plugin and download its zip, untouched.
2. **Settings → Plugins → POS → Install**, enter the purchase code, upload the zip.
3. A **POS** group appears in the side menu: **New sale**, **Orders**, **Reports** and **Settings**.
4. Work through [Setting it up](#setting-it-up) below before the first sale.

:::info Every product starts as sold in POS
Right after install, every published product is on sale at the counter of every branch that already lists it. Turn off the ones you never sell at the counter — see [Which products the counter sells](#which-products-the-counter-sells).
:::

## Setting it up

Everything lives on one page, **POS → Settings**, in three tabs. The same page opens from the plugin's **Settings** button on the Plugins page.

| Tab | What you set | Who sees it |
| --- | --- | --- |
| **General** | How the selling screen looks, stock and discount rules, held bills, screen lock, customer notifications | Main panel, and branch logins with **POS settings** |
| **Registers** | The tills of each branch and their invoice numbers, plus card machines | Main panel, and branch logins with **POS settings** |
| **Payments** | Which payment methods each country's counters take | Main panel only |

The printed invoice is set up with your other documents, in **Settings → Invoice settings → POS invoice** — see [The POS invoice](#the-pos-invoice).

### 1. Add a register

A register is one till: one screen with one cash drawer. A branch needs at least one before it can sell.

![POS registers](/images/panel/pos-registers.png)

Open **Registers → Add register**.

![Adding a register](/images/panel/pos-register-form.png)

| Field | What it does |
| --- | --- |
| **Branch** | Where the till stands. A branch login only sees its own branch. |
| **Register name** | Shown at the top of the selling screen and on the invoice, e.g. **Counter 1**. Unique within the branch. |
| **Invoice prefix** | The start of every invoice number this register gives, e.g. `MUM1-` gives `MUM1-00001`, `MUM1-00002`… Up to 8 characters: letters, digits, `-` and `/`. It may not end in a digit, and no two registers may share one. |
| **Active** | An inactive register is not offered on the selling screen. Its sales stay. |

:::warning Changing a prefix starts again at 1
A new prefix starts its numbers again at `00001`. Numbers already given are never used again, so no two bills ever share a number. Deleting a register keeps its sales and its invoice numbers.
:::

Returns of a register are numbered on their own, with an `R`: `MUM1-R00001`.

### 2. Choose the payment methods

Open **Payments**, pick the **Country**, then switch on the methods its counters take. The list is set per country and every branch of that country uses it — branches cannot change it. Drag the rows to set the order the cashier sees them in.

![POS payment methods](/images/panel/pos-payments.png)

**Marked paid by the cashier** — nothing is checked automatically:

| Method | What it means |
| --- | --- |
| **Cash** | The cashier types the cash given, the screen shows the change. Counted when the shift closes. |
| **Card** | A card machine that is not linked to POS. The cashier checks the machine's slip. |
| **UPI** | Paid to the store's own QR or UPI ID. The cashier checks the payment on the store's phone. On by default only for India. |
| **Other** | Anything else, such as a bank transfer or a voucher |

Tick **Reference number required** beside Card, UPI or Other to make the cashier type the slip or transaction number before the bill can be paid. The same method then asks for a reference when money is given back through it.

**Confirmed by the payment company** — the sale is made only when the company says the money arrived:

| Method | Provider | Works in | Uses |
| --- | --- | --- | --- |
| **UPI QR** | Razorpay | Indian rupee countries | The country's Razorpay key and secret. Ask Razorpay to enable QR codes, and tick `qr_code.credited` in the Razorpay webhook. |
| **UPI QR** | Cashfree | Indian rupee countries | The country's Cashfree app ID and secret. Ask Cashfree to enable UPI QR (server to server). |
| **UPI QR** | PhonePe | Indian rupee countries | The country's PhonePe client ID and secret |
| **UPI QR** | PayU | Indian rupee countries | Only while the PayU India plugin is installed. Enter the merchant key and salt on this tab. Ask PayU to enable dynamic QR (DBQR). |
| **PayNow** | Stripe | Singapore dollar countries | The country's Stripe secret key. Turn PayNow on in the Stripe dashboard. |
| **WeChat Pay** | Stripe | Currencies Stripe takes for WeChat Pay | The country's Stripe secret key. Stripe turns it on only after reviewing your business. |
| **QRIS** | Midtrans | Indonesian rupiah countries | The country's Midtrans server key |
| **Card machine** | Stripe Terminal | Any | The country's Stripe secret key, and a machine paired with each register |
| **Card machine** | Razorpay POS | Indian rupee countries | The country's Razorpay key and secret, and a machine paired with each register |
| **Card machine** | Pine Labs (Plutus Cloud) | Indian rupee countries | The merchant ID and security token Pine Labs gave you, entered on this tab, and a machine paired with each register |

Most of these reuse the keys you already saved for the online gateway, in **Settings → Payment Gateways** (the same keys as on the country) — see [Payment Gateway](/docs/admin/payment-gateway). A method whose keys are missing cannot be switched on; its row says what is missing. Methods that can never work in this country, such as a rupee-only provider abroad, are listed once at the bottom instead of as rows.

At least one method must stay on.

:::info Card machines are paired per register
After you switch on a card machine method, open **Registers** and press the card icon on each register. Stripe Terminal asks for the pairing code the machine shows (type `simulated-wpe` to try it in test mode without a machine) and a location. Razorpay POS asks for the device ID and, if Razorpay gave you one, the store ID. Pine Labs asks for the client ID and store ID. One machine can be paired with one register only.
:::

### 3. Set how the counter works

Open **General**. **Settings for** picks what you are changing: **Whole store (default)** or one branch. A branch follows the store until you change a setting there; each changed setting then shows **This branch**, with **Use store setting** to undo it. A later change to the store value still reaches every branch that did not change it.

![POS settings, selling screen](/images/panel/pos-settings.png)

**Selling screen**

| Setting | Default | What it does |
| --- | --- | --- |
| **Show the product listing** | On | Off: no product cards, the bill fills the screen and the cashier scans. Search by name, SKU or barcode still works. |
| **Show stock on product cards** | On | The cashier sees how many are left at this branch |
| **Sound when an item is added** | On | A beep when an item goes on the bill, another sound for an unknown code |
| **Favourites** | None | Up to 60 products shown first on the selling screen, in the order you drag them to |

![POS settings, layout and discounts](/images/panel/pos-settings-2.png)

**Layout** (only while the product listing is shown)

| Setting | Choices |
| --- | --- |
| **Bill side** | **Right** (default) or **Left** of the products |
| **Categories** | **Side list** (default), **Row on top**, or **Hidden** |
| **Product card size** | **Small**, **Medium** (default) or **Large**. Smaller cards fit more products on the screen. |

**Stock and discounts**

| Setting | Default | What it does |
| --- | --- | --- |
| **Sell when stock is out** | Off | On: the counter may sell an item whose stock shows zero. Counter and online sales share one stock, so it can go below zero. |
| **Apply minimum quantity and step** | Off | On: the product's online minimum order quantity and quantity step also apply at the counter |
| **Discount limit on an item (%)** | 10 | A larger discount on one item needs a manager. `0`: every discount does. |
| **Discount limit on a bill (%)** | 10 | The same, for a discount on the whole bill |
| **Discount limits by role (%)** | Empty | A different item and bill limit for each role that may give discounts. Empty: the limits above. |

![POS settings, bills and notifications](/images/panel/pos-settings-3.png)

**Bills and cashier**

| Setting | Default | What it does |
| --- | --- | --- |
| **Default customer** | Walk-in customer | Put on every new bill. The cashier can change it. |
| **Remove held bills after (hours)** | 24 | Held bills older than this are removed. `0`: kept until someone removes them. Up to 720. |
| **Lock the screen after (minutes)** | 0 | Locks the selling screen when nobody uses it; the cashier unlocks it with their PIN. `0`: never. |
| **Count without seeing the expected cash** | Off | On: when closing a shift the cashier counts the drawer before seeing what it should hold. People who may manage every shift still see it. |

**Customer notifications**

| Setting | Default | What it does |
| --- | --- | --- |
| **Notify the customer about their bill** | On | A registered customer on the bill is told when it is paid, when items are returned and when the bill is cancelled. Walk-in bills and the default customer are never notified. |

The three messages are **POS purchase**, **POS return** and **POS bill cancelled**. Pick push, email or SMS for each, and change their wording, in **Settings → Notifications** — see [Notification Templates](/docs/admin/notification-templates).

### 4. Set your PIN

Managers approve discounts, price changes and other actions with a 4 to 6 digit PIN, and cashiers unlock a locked screen with theirs. Set it from **POS → Settings → Set your PIN** (top right of the General tab), or from the cashier menu on the selling screen. It asks for your login password first.

A PIN may not be all one digit or a run such as `1234`. Five wrong PINs lock it for 5 minutes.

## Which products the counter sells

Each product's **Product Details** step gets two switches.

![Sell online and Sell in POS on a product](/images/panel/pos-product-switch.png)

| Switch | What it does |
| --- | --- |
| **Sell online** | Off: the product leaves the app and website but can still be sold at the counter |
| **Sell in POS** | Off: the counter cannot sell it |
| **Different for some branches** | Opens one choice per branch: as the store, or always sold, or never sold at that branch |

A branch login sees **Sell in POS at this branch** instead. If both switches are off the form warns: **This product is not sold anywhere now.**

The product list gets a **Sell in POS** filter, and [Bulk Upload](/docs/admin/bulk-upload) and Bulk Update get **Sell Online** and **Sell In POS** columns (Yes or No).

The counter only sells products that are published and listed at that branch. Items are found by name, SKU or barcode — give each variant a **Barcode** in the product's variants step so scanning finds it.

## Selling

Open **POS → New sale**. Branch logins also get a **POS sale** button in the panel header. The selling screen opens full-screen, outside the panel's frame.

The first time on a device, pick the register. The device keeps it until you change it. Then open the shift: count the cash in the drawer and type it in.

![The POS selling screen](/images/panel/pos-sell.png)

| Part of the screen | What it does |
| --- | --- |
| **Top bar** | Country, branch, register and shift, connection state, the signed-in cashier, calculator, full screen and **Exit POS** |
| **Search** | Type a name, SKU or barcode, or scan. Press `Enter` to add the highlighted match. |
| **Categories and products** | Tap a card to add it. A card with **options** or **Add-ons** asks for them first. The ⓘ on a card shows its details and stock by option. |
| **Bill** | The customer at the top, then each item with its quantity. Tap an item to change its price, discount or note. |
| **Totals** | Subtotal, discounts, promo code, tax (included, tap to see each tax), total |
| **Action bar** | New, Hold, Discount, Note, Held bills, Bills, Return, Drawer, Pay |

:::tip Scanning several at once
Type `5*` then scan to add five of that item. A scanner that sends a code while a window is open is ignored with a message, so nothing lands on the wrong bill.
:::

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| `F1` | New bill (clears the current one) |
| `F2` | Search or scan |
| `F3` | Customer |
| `F4` | Discount and promo code |
| `F6` | Hold the bill |
| `F7` | Held bills |
| `F8` | Note on the bill |
| `F9` | Pay |
| `F10` | Bills: earlier bills to reprint or void |
| `Alt+R` | Return |
| `Alt+D` | Drawer and shift |

### Customer

The bill starts with the default customer, usually **Walk-in customer**. Press `F3` to search a customer by name or mobile number, add a **New customer** (name and mobile), or tick **Business bill** to print the business name and tax number. A promo code needs a customer on the bill. A branch login only finds customers who bought at that branch, or were added at its counter.

### Discounts and manager approval

A discount goes on one item (tap the item) or on the whole bill (`F4`), as a percent or an amount. The bill discount window also takes a **promo code**. When a discount is above the cashier's limit, or the cashier may not give discounts or change prices at all, the bill shows **Ask a manager**. A manager picks their name and types their PIN; the approval covers exactly that bill as it stands, and anything more asks again.

### Holding a bill

**Hold** (`F6`) parks the bill under an optional name so the next customer can be served. **Held bills** (`F7`) lists them; **Resume** brings one back. Finish or hold the current bill first.

### Taking payment

Press **Pay** (`F9`).

![Taking a payment](/images/panel/pos-pay.png)

- Pick the method. For cash, type the amount given or tap a quick amount; the change shows at the bottom.
- **Split payment** takes part of the bill one way and the rest another.
- A **credit note** from an earlier return pays all or part of the bill: type or scan its code.
- A QR method shows a code for the exact amount; the sale completes by itself once the provider confirms. A card machine method sends the amount to the register's machine.
- **Complete sale** saves the bill. Pressing it twice never saves the bill twice.

Turn on **Print after payment** in the POS invoice settings to open the print window straight away.

:::info Payments to check
If a QR or card payment arrives but no bill was made (the cashier cancelled, the connection dropped), the top bar shows **Payments to check**. From there, **Use for this bill** puts the money on the current bill, or **Give back** refunds it through the provider.
:::

## Bills, voids and returns

**Bills** (`F10`) lists the register's bills with **Print** and, while allowed, **Void**.

![Earlier bills](/images/panel/pos-bills.png)

| Action | When | What happens |
| --- | --- | --- |
| **Void** | The bill's shift is still open and nothing of it was returned | The whole bill is cancelled, the money goes back the way it came, the stock comes back and the tax is reversed. The invoice keeps its number and prints as **VOID**. |
| **Return** | Any completed, non-voided bill | Part or all of it comes back — see below |

**Return** (`Alt+R`) asks for the bill: type or scan its invoice number, or pick it from the list.

![Finding the bill to return](/images/panel/pos-return-find.png)

Choose what comes back and why (**Damaged**, **Wrong item**, **Not wanted**, **Wrong size**), whether it goes **Back to stock**, and how the money goes back:

| Way | What happens |
| --- | --- |
| **As it was paid** | The same methods, in the same amounts |
| **Cash** | From this shift's drawer |
| **Customer wallet** | Into the customer's SnapBuy wallet |
| **Credit note** | A code the customer spends on a later bill of the same country, or is paid out in cash later |
| **Exchange** | The amount goes on the current bill, so the customer pays only the difference |

A promo code's cashback paid into the wallet is taken back with the goods. Card and UPI money given back by hand must be returned on the machine or app yourself — POS only records it.

## Shifts and the cash drawer

A register sells only while a shift is open on it, and only on one device at a time. **Drawer** (`Alt+D`) shows the running **X report** of the open shift.

![The shift and its X report](/images/panel/pos-drawer.png)

| Button | What it does |
| --- | --- |
| **Cash in** / **Cash out** | Records money put into or taken out of the drawer, with a reason |
| **Drawer opened** | Records that the drawer was opened without a sale |
| **Earlier shifts** | Closed shifts and their Z reports |
| **Print** | Prints the X report |
| **Close shift** | The cashier counts the drawer. The **Z report** shows the expected cash, the counted cash and the difference (**Short**, **Over** or **Matches**). A closed shift cannot be opened again. |

Only the person who opened a shift, or someone allowed to **manage every shift of the branch**, can count or close it.

When the POS plugin is active, [supplier payments](/docs/admin/purchase-bills-payments) and [expenses](/docs/admin/expenses) can be paid with **Cash from POS drawer**. The drawer's cash out is recorded for you; cancelling the payment puts the cash back while that shift is still open.

## Working without internet

If the connection drops, the top bar turns to **No connection** and the counter goes on selling — for **cash only** — using the products and prices last downloaded to the device. Holding bills and printing also work. Card, UPI and QR payments, returns, new customers, promo codes, credit notes and closing the shift wait for the internet.

Bills made offline are kept on the device and sent by themselves when the connection is back. The menu shows **Sales not sent yet** with a count, and signing out warns while any are waiting.

:::warning Check what was sold offline
A device cannot know a price changed or a product stopped selling while it was offline. **POS → Reports → Offline** lists every bill made offline with **What to check**: price, discount or tax differences, stock that went below zero, or a bill that arrived after its shift closed. Press **Mark as checked** once you have looked.
:::

## The POS invoice

The counter's invoice is one design for the whole store. Set it in **Settings → Invoice settings → POS invoice**, beside the online invoice and the delivery receipt, with a live preview on the right.

![POS invoice settings](/images/panel/pos-invoice.png)

| Group | Settings |
| --- | --- |
| **Paper and text** | Paper size (80 mm roll by default; custom width and height), font size, bold text for faint thermal printers |
| **Header** | Logo for the counter (black and white prints best, up to 1 MB; empty uses the invoice logo), logo height, branch address, branch phone, branch tax number, header note |
| **Show on the invoice** | Customer name and mobile, cashier, register, product code (HSN), add-ons, tax summary, what the customer saved, payments, cash received and change, barcode of the bill number |
| **Footer** | Thank-you text, return policy, footer note, signature and the text under it |
| **Printing** | **Print after payment** (opens the print window by itself) and the number of **Copies** of the first print |

A business buyer's name and tax number always print. A bill from a branch with a tax number prints as **TAX INVOICE**.

## POS orders

Counter sales have their own list, **POS → Orders**. The main [Orders](/docs/admin/orders) page shows online orders only.

![POS orders](/images/panel/pos-orders.png)

Each row shows the order number, the customer (or **Walk-in Customer**), the items and branch, the payment method (**Cash**, **Card**, **Credit note**, **Split**…), the amount and the status. Open one with the eye icon for the full order. A sale is stored as an order with the delivery type **POS**, so stock, tax, invoices and the sales reports include it.

## POS reports

**POS → Reports** has one entry per report. Each picks a country, a period, a branch, and where it applies a register or cashier. **Export** downloads what is on screen.

![POS sales report](/images/panel/pos-reports.png)

| Report | What it shows |
| --- | --- |
| **Sales** | Bills by day. Voided bills are left out; returns are taken off the bill they belong to. |
| **Registers** | What each register sold |
| **Cashiers** | What each cashier sold, with voided bills |
| **Hours** | When the counter is busy |
| **Payments** | Money taken and given back in the period, by method |
| **Products** | What was sold, after discounts and returns, with cost and profit |
| **Categories** | Counter sales by product category |
| **Shifts** | Shifts opened in the period and their cash differences |
| **Activity** | Discounts, price changes, voids, refunds, reprints, drawer openings, cash in and out, and who approved each |
| **Offline** | Bills made without a connection and what to check on them |
| **Credit notes** | What is left on each, where it was spent, and **New code** for a lost one (the old code stops working) |

## Permissions

The plugin adds a **POS (counter sales)** group to [Roles & Permissions](/docs/admin/roles-permissions). Super Admin has all of them.

| Permission | Allows |
| --- | --- |
| **Sell at the counter** | Open the selling screen, sell, hold bills, add customers |
| **See POS orders** | The **POS → Orders** list. The normal order permissions do not reach counter sales. |
| **Give discounts** | Item and bill discounts up to the role's limit |
| **Change prices on a bill** | Type another price for an item |
| **Void bills** | Void a bill while its shift is open |
| **Returns and refunds** | Take goods back and give money back |
| **Open and close own shifts** | Open a shift, count and close the ones they opened |
| **Manage every shift of the branch** | Count and close anyone's shift, see the expected cash in a blind close |
| **POS settings** | The General and Registers tabs, and the POS invoice |
| **POS reports** | Every POS report |

New branch roles start with **Sell at the counter**, **See POS orders**, **Void bills**, **Returns and refunds**, **Open and close own shifts** and **POS reports**. Whoever may do something themselves at a branch can also approve it for a cashier with their PIN.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **This branch has no active register** | Add one in **POS → Settings → Registers**, or switch an existing one to active |
| **Open a shift on this register first** | Open the shift with the drawer count. If you may not, ask a manager to open it. |
| **This shift is open on another device** | Only one device sells on a register at a time. **Use it here** moves it to this device; if the other device was offline, let it send its sales first. |
| **No product with the code …** | No variant has that barcode or SKU at this branch. Add the barcode to the variant, or check the product is listed and sold in POS there. |
| **This product is not sold at this branch** | Turn on **Sell in POS** for that branch on the product |
| A card shows **out of stock** | Add stock, or turn on **Sell when stock is out** |
| **Only expired stock is recorded for this item** | Every batch on the shelf has passed its expiry. Check the date before selling — see [Stock Management](/docs/admin/stock-management). |
| **A discount above 10% needs a manager** | A manager approves with their PIN, or raise the limit for that role |
| **Nobody here can approve this** | A manager must set a PIN first |
| **Choose a customer to use a promo code** | Promo codes need a registered customer on the bill |
| **This register's invoice numbers are used up** | Give the register a new prefix |
| A QR or card method cannot be switched on | Its keys are missing for that country, or its currency does not match. The row says which. |
| **Sales not sent yet** stays above zero | The device is still offline. Keep the browser open until the internet is back; do not clear the browser's data. |
| **Its shift is closed, so it can no longer be voided** | Take the goods back as a return instead |

## Checklist

- [ ] Plugin installed and active on **Settings → Plugins**
- [ ] A register added for each till, with its own prefix
- [ ] Payment methods switched on for each country
- [ ] Card machines paired with their registers, if you use them
- [ ] Discount limits and the default customer set
- [ ] Every manager has set a PIN
- [ ] POS invoice designed and a test print checked on the real printer
- [ ] Barcodes on the variants you scan
- [ ] **Sell in POS** turned off for products you never sell at the counter
- [ ] POS permissions given to cashier and manager roles
