---
id: payment-gateway
title: Payment Gateways
sidebar_position: 21
---

# Payment Gateways

Configured **per country**. Open **Settings → Payment Gateways**, pick the country at the top, and turn on the methods its customers can use. The same gateways are also on the [country](/docs/admin/countries) form, step 2.

:::danger This is the thing people get wrong
Every gateway's credentials and its on/off switch belong to **one country**. Setting up Stripe for India does nothing for customers in the UAE.

If a gateway "is configured but customers cannot see it", check the customer's country: choose it in **Select country** on **Settings → Payment Gateways** and see whether the gateway is on there.
:::

![Settings → Payment Gateways](/images/panel/payment-gateway-settings.png)

## Why per country

Different regions need different processors. A branch selling in India and the UAE cannot use one gateway for both — Razorpay settles in INR, PayTabs serves the Gulf. Attaching gateways to countries lets each region use what actually works there, in the right currency.

## Supported gateways

| Gateway | Credentials needed |
| --- | --- |
| **Cash on Delivery** | None — just enable it |
| **Bank transfer** | None — your bank details as text |
| **Razorpay** | Key, Secret Key |
| **Stripe** | Publishable Key, Secret Key, Webhook Secret, Currency Code, Mode |
| **PayPal** | Client ID, Client Secret, Webhook ID, Currency Code, Mode |
| **Paystack** | Public Key, Secret Key, Currency Code |
| **Midtrans** | Server Key, Mode |
| **PhonePe** | Merchant ID, Client ID, Client Version, Client Secret, Mode |
| **Cashfree** | App ID, Secret Key, Mode |
| **PayTabs** | Profile ID, Secret Key, Mode |

Installation enables **Cash on Delivery** only. Everything else starts disabled and blank.

:::info Plugins add more gateways to this same step
A payment [plugin](/docs/admin/plugins) — [PayU India](/docs/admin/payu-addon), for instance — adds its own card to this page and to a country's Payment Gateways step, with its own switch and credential fields. It is configured here, per country, not on the plugin's own page.
:::

## Getting the credentials for each gateway

Every gateway names its keys differently. This section maps SnapBuy's fields to where you find each value in the provider's own dashboard.

All of them follow the same shape: create an account, complete business verification (KYC), copy the test keys, test, then swap in the live keys.

:::warning Verification takes time
Most providers will not issue live keys until your business documents are approved. This commonly takes several working days. Start the account opening before you need to launch, and use test keys meanwhile.
:::

### Cash on Delivery

No account and no credentials. Enable the toggle on the country and choose the COD mode:

| Mode | Behaviour |
| --- | --- |
| **Global** | COD offered on every product |
| **Product wise** | COD offered only on products individually marked as COD-eligible |

### Razorpay (India)

1. Sign up at [dashboard.razorpay.com](https://dashboard.razorpay.com/).
2. Complete KYC under **Account & Settings → Business details**.
3. Go to **Account & Settings → API Keys**.
4. Select **Test Mode** or **Live Mode** using the toggle at the top of the dashboard.
5. Click **Generate Key**. The secret is shown **once** — copy it immediately.

| SnapBuy field | Razorpay value |
| --- | --- |
| Razorpay Key | Key ID, begins `rzp_test_` or `rzp_live_` |
| Razorpay Secret Key | Key Secret |

### Stripe (international)

1. Sign up at [dashboard.stripe.com](https://dashboard.stripe.com/).
2. Complete business activation.
3. Go to **Developers → API keys** for the publishable and secret keys.
4. Go to **Developers → Webhooks → Add endpoint**, enter your webhook URL, and copy the **Signing secret**.

| SnapBuy field | Stripe value |
| --- | --- |
| Stripe Publishable Key | Publishable key, begins `pk_` |
| Stripe Secret Key | Secret key, begins `sk_` |
| Stripe Webhook Secret Key | Signing secret from the endpoint, begins `whsec_` |
| Stripe Currency Code | The currency your Stripe account settles in |
| Stripe Mode | `test` or `live` |

Without the signing secret SnapBuy cannot verify that a callback genuinely came from Stripe, and will reject it.

### PayPal

PayPal now uses **REST API credentials** rather than a business email address.

1. Sign up at [paypal.com](https://www.paypal.com/) and upgrade to a **Business** account.
2. Open the [Developer Dashboard](https://developer.paypal.com/) and go to **Apps & Credentials**.
3. Switch between **Sandbox** and **Live** with the toggle at the top, then **Create App**.
4. The app screen shows the **Client ID** and, behind *Show*, the **Secret**.
5. Still on the app screen, scroll to **Webhooks** and click **Add Webhook**.
6. Paste the webhook URL that SnapBuy shows on the country's Payment Gateways step, subscribe to the payment events, and save.
7. PayPal then displays a **Webhook ID** — copy that back into SnapBuy.

| SnapBuy field | PayPal value |
| --- | --- |
| PayPal Client ID | Client ID from the app |
| PayPal Client Secret | Secret from the app |
| PayPal Webhook ID | The ID PayPal assigns after you create the webhook |
| PayPal Currency Code | Currency your PayPal account accepts |
| PayPal Mode | `sandbox` or `live` |

:::danger The Webhook ID is not the webhook URL
They are two different values and are easy to confuse. The **URL** is what you paste into PayPal; the **Webhook ID** is what PayPal gives back afterwards and what you paste into SnapBuy.

Without the correct Webhook ID, SnapBuy cannot verify that a callback genuinely came from PayPal and will reject it — the customer pays, and the order stays unpaid.
:::

:::warning Sandbox and live credentials are separate apps
Creating an app in Sandbox gives you sandbox-only credentials. When you go live, create the app again with the dashboard set to **Live** and replace all three values, including the Webhook ID.
:::

### Paystack (Africa)

1. Sign up at [dashboard.paystack.com](https://dashboard.paystack.com/).
2. Complete business verification.
3. Go to **Settings → API Keys & Webhooks**.

| SnapBuy field | Paystack value |
| --- | --- |
| Paystack Public Key | Public key, begins `pk_test_` or `pk_live_` |
| Paystack Secret Key | Secret key, begins `sk_test_` or `sk_live_` |
| Paystack Currency Code | NGN, GHS, ZAR, USD as enabled on your account |

### Midtrans (Indonesia)

1. Sign up at [midtrans.com](https://midtrans.com/).
2. Complete merchant verification.
3. Go to **Settings → Access Keys**.
4. Sandbox and Production have separate keys — take them from the matching environment.

| SnapBuy field | Midtrans value |
| --- | --- |
| Midtrans Server Key | Server Key |
| Midtrans Mode | `sandbox` or `production` |

Set the payment notification URL in **Settings → Configuration** to your Midtrans callback URL.

### PhonePe (India)

1. Register as a merchant at [business.phonepe.com](https://business.phonepe.com/).
2. Complete onboarding — PhonePe issues credentials directly to the merchant.
3. Collect the values from the merchant dashboard or your onboarding email.

| SnapBuy field | PhonePe value |
| --- | --- |
| PhonePe Merchant ID | Merchant ID |
| PhonePe Client ID | Client ID |
| PhonePe Client Version | Client version supplied during onboarding |
| PhonePe Client Secret | Client secret |
| PhonePe Mode | `UAT` for testing, `PROD` for live |

### Cashfree (India)

1. Sign up at [merchant.cashfree.com](https://merchant.cashfree.com/).
2. Complete KYC.
3. Go to **Developers → API Keys**.

| SnapBuy field | Cashfree value |
| --- | --- |
| Cashfree App ID | App ID / Client ID |
| Cashfree Secret Key | Secret Key / Client Secret |
| Cashfree Mode | `TEST` or `PROD` |

Register the callback URL under **Developers → Webhooks**.

### PayTabs (Middle East)

1. Sign up at [paytabs.com](https://www.paytabs.com/) for your country.
2. Complete merchant verification.
3. Open **Developers → Key management** in the merchant dashboard.

| SnapBuy field | PayTabs value |
| --- | --- |
| PayTabs Profile ID | Profile ID |
| PayTabs Secret Key | Server key |
| PayTabs Mode | Test or live |

## Where to enter them

Credentials are stored **per country**, not globally. There are two places to enter them, and both save to the same country.

### Settings → Payment Gateways

The quickest way when you only need to change payments.

1. Open **Settings → Payment Gateways** (in the **General** group).
2. Choose the country in **Select country**. The default country opens first.
3. Turn on the gateway and fill its fields.
4. Click **Update**.

This page changes the gateways and nothing else on the country. The **currency** is not here: click **Edit Country** to open the full country form. Picking another country with unsaved changes asks whether to save them first.

Secret keys come back masked after saving. Leave a masked field as it is to keep the stored key; type a new value only to replace it.

### On the country form

1. Open **Countries** and edit the country you sell in.
2. Go to step 2 of the wizard, **Payment Gateways**.
3. Turn on the gateway and fill its fields.
4. Save.

Use this when you are setting up a new country, or changing its currency together with its gateways.

:::info Who can open it
The page needs the **update country** permission, the same as editing a country. A role without it does not see the card on the Settings page.
:::

On either page, at least one payment method must stay on, and **Bank Transfer** cannot be saved with empty bank details.

Repeat for every country you sell in. A gateway configured on India is not offered to customers in the UAE.

## Test mode and live mode

Most gateways carry a **Mode** field — `test`/`sandbox` or `live`.

:::danger Test and live keys are not interchangeable
Test keys in live mode reject every payment. Live keys in test mode either fail or, worse, take a real payment through a sandbox flow that never settles.

Before launch, confirm for **each** enabled gateway: mode is `live`, and the keys are the live keys from the provider's dashboard — not the ones you tested with.
:::

Recommended sequence:

1. Configure in test mode.
2. Place a full test order end to end.
3. Confirm the order reaches **Paid** in the panel.
4. Switch mode to live and replace the keys.
5. Place one **real** low-value order and refund it.

:::warning Always do a real live transaction before launch
A successful sandbox payment proves your keys parse. It does not prove your live account is activated, your KYC is approved, or your settlement account is attached. One real order catches all three.
:::

## Webhooks

Several gateways confirm payment by calling **your server** rather than the customer's browser. If a customer closes the app after paying, the webhook is the only thing that marks the order paid.

| Gateway | Webhook / callback URL |
| --- | --- |
| PayPal | `https://admin.yourstore.com/webhook/paypal` |
| Stripe | `https://admin.yourstore.com/webhook/stripe` |
| Razorpay | `https://admin.yourstore.com/webhook/razorpay` |
| PhonePe | `https://admin.yourstore.com/phonepe/callback` |
| Midtrans | `https://admin.yourstore.com/midtrans/callback` |
| Cashfree | `https://admin.yourstore.com/cashfree/callback` |
| PayTabs | `https://admin.yourstore.com/paytabs/callback` |

Register these in each provider's dashboard.


:::danger Payments taken but orders stuck unpaid
This is the classic missing-webhook symptom: money leaves the customer's account, the gateway shows it as captured, and the order sits unpaid in your panel.

Check that the webhook URL is registered, reachable over HTTPS, and that your host is not blocking the request.
:::

:::info Webhook endpoints are exempt from CSRF by design
These URLs are server-to-server POSTs with no session, so SnapBuy exempts them from CSRF checks. That is expected — do not attempt to "secure" them by removing the exemption, or payments will stop confirming.
:::

### Stripe webhook secret

Stripe additionally needs a **Webhook Secret** (`whsec_…`), issued when you create the endpoint in the Stripe dashboard. Without it, SnapBuy cannot verify the request is genuinely from Stripe and rejects it.

## Currency must match

Each gateway's **Currency Code** must match:

- The [country's](/docs/admin/countries#currency) currency code, **and**
- What your gateway account is actually able to settle in.

:::danger Mismatched currency is charged wrong, not blocked
A country set to `INR` with a gateway set to `USD` does not error — it charges the number as dollars. An order of ₹500 becomes a $500 charge. Check both sides.
:::

## Cash on Delivery

COD needs no credentials. Its **mode** setting controls where it is offered.

:::tip Consider limits on COD
COD carries real cost — failed deliveries, cash handling, reconciliation. If you offer it, pair it with a delivery OTP (see [App Settings](/docs/admin/app-settings#otp-generation)) so handovers are provable.
:::

## Bank transfer

For customers who pay straight into your bank account. There is no gateway: the customer pays you themselves and uploads proof, and someone on your team checks the bank and accepts or rejects it.

![Bank transfer card](/images/panel/payment-bank-transfer.png)

In **Settings → Payment Gateways** (or the country's **Payment Gateways** step), turn on **Bank Transfer** and fill in **Bank details and instructions** — account name, number, bank code, and anything the customer should write as the reference. The text is shown in the app and on the website exactly as written (one text for every language). Bank transfer cannot be switched on with empty details.

### How a bank transfer order works

1. The customer picks **Bank transfer** and places the order. It waits as **Payment Pending**, so the total and the stock are held.
2. The app shows the bank details, the exact amount and the order number. The customer pays and uploads proof — JPG, PNG, WEBP or PDF, up to 5 MB — right away or later from the order page.
3. Admins are notified that a proof is waiting. The order page shows the **Payment proof**.
4. Check your bank account, then **Accept payment** (the order becomes **Received** and goes on as normal) or **Reject payment** with a reason (the order is cancelled, the stock freed, and the customer sees the reason).

If no proof arrives in time, the order is cancelled by **Cancel unpaid orders after (minutes)** in [Cart Settings](/docs/admin/cart-settings), the same limit as other unpaid online orders.

:::danger SnapBuy cannot see your bank
Accepting, rejecting, cancelling or refunding a bank transfer order always warns you to check your bank account first. Accept only when the money is really there. If you reject or cancel after the money arrived, send it back to the customer yourself; refunds from SnapBuy go to the customer's wallet.
:::

Bank transfer is for online orders only: not at the [POS](/docs/admin/pos) counter, not for wallet top-ups, and not together with wallet balance. Accepting and rejecting need the order update permission; a branch login can do it only for an order wholly of its branch.

## Refunds

Refunds are issued from the order and flow back through the original gateway, or to the customer's [wallet](/docs/admin/wallet-withdrawals) depending on how the refund is processed.

### A refund made in the gateway's dashboard now updates SnapBuy

Refunding a payment from Stripe, PayPal, Razorpay, Paystack, Cashfree, PayTabs, PhonePe or Midtrans — in the provider's own dashboard, not in SnapBuy — used to leave the order sitting as paid. The gateway's webhook now reports it back.

| What you refunded | What SnapBuy does |
| --- | --- |
| **The whole payment** for an order | Cancels the order, restocks it, and takes back any part already refunded to the customer's wallet — so nobody is paid twice |
| **A wallet top-up** | Reverses the top-up |
| **Part of a payment**, or anything that cannot be matched | Leaves the order alone and sends every super admin a **refund needs review** notification |

:::warning It depends on the webhook
This arrives over the same webhook as a payment. A gateway with no webhook registered, or one your server rejects, leaves the order exactly as it was — which is how it behaved before.
:::

:::tip Refund from the order where you can
Refunding inside SnapBuy keeps the order, the wallet and the stock in step in one action. The dashboard sync is the safety net for refunds somebody made at the gateway, not the route to prefer.
:::

:::warning Refunds need the gateway to stay configured
Removing or rotating a gateway's credentials breaks refunds for **past** orders taken through it. Keep credentials in place while any refundable orders remain.
:::

## Security

:::danger Secret keys are as sensitive as your bank login
- Never share them over chat or email
- Never paste them into a support ticket
- Rotate immediately if exposed
- Restrict panel access to Payment settings by [role](/docs/admin/roles-permissions)

Anyone with access to this screen can read your live gateway credentials.
:::

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Gateway not visible to customers | Not enabled on the customer's country | Enable it on that country |
| No online payment options at all | Every online gateway is off for the customer's country | Turn one on in **Settings → Payment Gateways** for that country |
| Every payment declined | Test keys in live mode, or account not activated | Check mode and keys; confirm KYC with the provider |
| Money taken, order unpaid | Webhook not registered or unreachable | Register the URL; confirm HTTPS access |
| Stripe webhook rejected | Missing or wrong webhook secret | Copy `whsec_…` from the Stripe dashboard |
| Charged in the wrong currency | Gateway currency ≠ country currency | Align both |
| Works on web, fails in the app | Return URL or deeplink not configured | See [Deeplink Settings](/docs/admin/deeplink-settings) |
| Refund fails on an old order | Gateway credentials changed | Restore the credentials used at the time |

## Launch checklist

- [ ] Gateway enabled on **every** country you sell in
- [ ] Mode set to `live` for each
- [ ] Live keys in place, not test keys
- [ ] Currency code matches the country and the gateway account
- [ ] Webhook URLs registered and reachable
- [ ] Stripe webhook secret entered
- [ ] One real live payment completed **and refunded**
- [ ] Access to payment settings restricted by role
