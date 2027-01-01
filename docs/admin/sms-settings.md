---
id: sms-settings
title: SMS Settings
sidebar_position: 23
---

# SMS Settings

Menu path: **Settings → SMS Settings**

Connects the SMS gateway that sends login codes (OTP) and SMS notifications to customers. SnapBuy supports four gateways: **Twilio**, **MSG91**, **Fast2SMS** and **2Factor**. Only one is used at a time.

![SMS settings with the four gateways](/images/panel/sms-settings-page.png)

:::info Super admin only
The gateway carries every sign-in code, so only the super admin can change this page. Other users see a notice instead.
:::

## When you need this

| Situation | SMS gateway needed? |
| --- | --- |
| Phone login through **Firebase Authentication** | No. Firebase sends the code itself. |
| Phone login through **Custom SMS Gateway (OTP based)** | **Yes** |
| SMS order and return updates to customers | Yes |

:::danger Configure this before switching off Firebase Authentication
[Login Settings](/docs/admin/login-settings) needs Firebase Authentication or a custom SMS gateway when phone login is on. Turning Firebase off without a working gateway here stops phone login for every customer at once.

Order of work: set up and test the gateway here **first**, then change the login method.
:::

## Which gateway to choose

| | Twilio | MSG91 | Fast2SMS | 2Factor |
| --- | --- | --- | --- | --- |
| **Best for** | Customers outside India, or many countries | India | India | India |
| **Countries** | Worldwide | India (DLT) | Indian numbers only | India (DLT) |
| **How it sends** | Plain text, the message you write in SnapBuy | DLT template through the Flow API | DLT route when a template id is set, otherwise the Quick route | Transactional DLT route (TSMS) |
| **DLT template per SMS** | Not used | **Required** | Recommended | **Required** |
| **Sender** | A Twilio phone number | Approved 6-letter sender ID | Approved 6-letter sender ID | Approved 6-letter sender ID |

:::tip Which one?
- **Selling outside India** → **Twilio**.
- **Selling in India** → **MSG91**, **Fast2SMS** or **2Factor**. All three use India's DLT system, which every business SMS in India must go through.
- **Want to start quickly in India while DLT approval is pending** → **Fast2SMS**: without a DLT template id it sends plain text on its Quick route. Move each template to DLT once it is approved.
:::

## Turning a gateway on

1. Open the gateway's card. **Use this link to set up this SMS gateway** opens the provider's dashboard.
2. Fill in its fields (below).
3. Turn on the switch beside the gateway's name. Turning one on turns the others off. With every switch off, SnapBuy sends no SMS at all.
4. Press **Update**.
5. For MSG91, Fast2SMS and 2Factor, add the DLT template ids to your SMS templates — see [DLT templates](#dlt-templates).
6. [Test](#testing) with a real phone.

A gateway added by an installed plugin shows as an extra card marked **Plugin**. Its keys are set on that plugin's own page — **Plugin Settings** opens it.

## Twilio

Worldwide, pay per message. SnapBuy sends the message text as written in **SMS Templates**; no DLT ids are used.

| Field | Where to find it |
| --- | --- |
| **Twilio SID** | Twilio Console → Account Info → **Account SID** |
| **Twilio Auth Token** | Twilio Console → Account Info → **Auth Token** |
| **Twilio Phone Number** | A number you bought in Twilio (Phone Numbers → Buy a number), with country code: `+15551234567` |

Setup:

1. Create an account at [console.twilio.com](https://console.twilio.com/) and upgrade it from trial.
2. Buy a phone number that can send SMS to your customers' countries.
3. Under **Messaging → Settings → Geo permissions**, allow every country you deliver to.
4. Copy the SID, token and number into SnapBuy.

:::warning Trial accounts only message verified numbers
On a trial account SMS reaches only numbers you have verified in the console, and every message carries a trial prefix. Upgrade before launch.
:::

:::warning US and India have extra registration
US numbers need A2P 10DLC brand and campaign registration. Indian numbers need DLT registration, and Twilio cannot attach a DLT template id from SnapBuy — use an Indian gateway for India.
:::

## MSG91

India. Sends through MSG91's **Flow** API, so every SMS needs a DLT-approved template in MSG91.

| Field | Where to find it |
| --- | --- |
| **MSG91 Auth Key** | MSG91 dashboard → **Authkey** |
| **MSG91 Sender ID** | Your DLT-approved 6-letter sender ID (header), e.g. `SNPBUY` |

Setup:

1. Create an account at [control.msg91.com](https://control.msg91.com/) and add your DLT details (entity id, sender ID).
2. For each SMS you want to send, create a template in MSG91 linked to the DLT-approved content. Name the variables the same as SnapBuy's placeholders, e.g. `##app_name##` and `##otp##` for the OTP.
3. Copy the template id into the SnapBuy template's **MSG91 DLT Template ID** — see [DLT templates](#dlt-templates).

:::danger No template id, no SMS
MSG91 cannot send without a template id. An SMS template with no **MSG91 DLT Template ID** in the customer's language is not sent at all.
:::

## Fast2SMS

India only. Numbers are sent as 10-digit Indian mobiles.

| Field | Where to find it |
| --- | --- |
| **Fast2SMS API Key** | Fast2SMS dashboard → **Dev API** → API key |
| **Fast2SMS Sender ID** | Your DLT-approved sender ID, as added in Fast2SMS → **DLT Manager** |

Fast2SMS picks its route on its own, message by message:

| Template has a **Fast2SMS DLT Template ID**? | Route | What is sent |
| --- | --- | --- |
| Yes | **DLT route** | Your sender ID, the DLT message id and the values of the placeholders |
| No | **Quick route** | The message text from SnapBuy, from a random numeric sender |

Setup:

1. Create an account at [fast2sms.com](https://www.fast2sms.com/dashboard/) and recharge the wallet.
2. In **DLT Manager**, add your sender ID and import your DLT-approved templates. Fast2SMS shows a **Message ID** for each.
3. Copy each Message ID into the matching SnapBuy template's **Fast2SMS DLT Template ID**.

:::tip Use the Quick route only to get started
The Quick route costs more per SMS and has no brand name. Move every template to the DLT route once approved.
:::

## 2Factor

India. Sends on 2Factor's transactional DLT route, so every SMS needs a DLT template registered in 2Factor.

| Field | Where to find it |
| --- | --- |
| **2Factor API Key** | 2Factor dashboard → **API Key** |
| **2Factor Sender ID** | Your DLT-approved 6-letter sender ID, e.g. `SNPBUY` |

Setup:

1. Create an account at [2factor.in](https://2factor.in/) and add credit.
2. Under **Transactional SMS**, register your sender ID and your DLT-approved templates. Use the variables `#VAR1#`, `#VAR2#` … in order.
3. Type the template's **name** (not a number) into the SnapBuy template's **2Factor DLT Template Name**.

:::danger No template name, no SMS
2Factor cannot send without a template name. An SMS template with no **2Factor DLT Template Name** in the customer's language is not sent.
:::

## DLT templates

In India every business SMS must use a sender ID and wording registered on a DLT portal (Jio, Airtel, Vodafone Idea, BSNL and others). Register your business, your sender ID and the wording of each message there first; the gateway then needs the approved template.

Each message SnapBuy sends has its own template in **Settings → SMS Templates**, with one tab per language. Under the message are three optional fields, one per Indian gateway:

![SMS template with DLT fields](/images/panel/sms-template-dlt.png)

| Field | Used by |
| --- | --- |
| **MSG91 DLT Template ID** | MSG91 only |
| **Fast2SMS DLT Template ID** | Fast2SMS only |
| **2Factor DLT Template Name** | 2Factor only |

Fill only the field for your gateway, and fill it **in every language** customers use. A customer whose language has no id gets the default language's template.

**Variables.** SnapBuy sends the values of a template's placeholders as the DLT variables. The app name always comes first, then the template's own placeholders. For the login code (**OTP - Customer**) that is:

| Variable | MSG91 (by name) | Fast2SMS and 2Factor (by position) |
| --- | --- | --- |
| App name | `app_name` | 1st (`#VAR1#`) |
| The code | `otp` | 2nd (`#VAR2#`) |

So register the OTP wording with two variables, app name first, for example: `Your {#var#} OTP is {#var#}. Do not share it with anyone.`

:::danger Registered wording must match
The approved DLT text and the values sent must match. Editing wording in SnapBuy changes only Twilio and Quick route messages; DLT messages use the registered text. If you change the wording, register it again and update the id.
:::

## SMS templates and notifications

- **Wording** of every SMS: **Settings → SMS Templates** — see [Notification, Email & SMS Templates](/docs/admin/notification-templates). Placeholders are written `{{otp}}`, `{{app_name}}`, `{{order_id}}`; click one to insert it.
- **Which events send an SMS**: [Notification Settings](/docs/admin/notification-settings) has a **Mail**, **SMS** and **Push** switch for each event. Turn SMS off for events you do not want to pay for.
- **Login codes**: turn on **Custom SMS Gateway (OTP based)** in [Login Settings](/docs/admin/login-settings).

## Cost control

:::warning SMS costs grow with signups, including fake ones
Each OTP is a paid message. A script can request thousands of codes overnight, and you pay for all of them.

Set a spending cap and low-balance alerts at your provider, and watch for sudden signup spikes. Keep SMS off for events customers already get by push.
:::

## Testing

1. Turn the gateway on and press **Update**.
2. For DLT gateways, set the OTP template's DLT id in the default language.
3. Turn on **Custom SMS Gateway (OTP based)** in [Login Settings](/docs/admin/login-settings).
4. Sign up with a real number on a real phone and confirm the code arrives and works.
5. Place a test order and check an order SMS arrives too.

:::tip Test on two networks
Delivery can work on one carrier and fail on another. Try at least two.
:::

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| No SMS at all | No gateway switched on | Turn one on and press **Update** |
| OTP never arrives (MSG91 or 2Factor) | The template has no DLT id or name in that language | Fill it in **SMS Templates** |
| Fast2SMS sends from a random number | No Fast2SMS DLT Template ID, so the Quick route was used | Add the DLT Message ID |
| Provider says sent, nothing received | Sender ID or template not approved on DLT, or wording does not match | Finish DLT registration; match the text |
| Values in the wrong place | DLT variables registered in a different order | App name first, then the placeholders; re-register |
| Twilio works only for some numbers | Trial account, or country not allowed in Geo permissions | Upgrade; allow the country |
| "Authentication failed" | Key or token changed at the provider | Copy the current one |
| Phone login broke after saving | Firebase auth turned off before SMS worked | Turn Firebase auth back on until SMS is tested |
| Large bill | OTP abuse | Spending cap; investigate signups |

Failures are written to the Laravel log, for example *DLT template id missing for this SMS type/language*.

## Checklist

- [ ] Gateway chosen for your market
- [ ] Keys entered, switch on, **Update** pressed
- [ ] Account upgraded from trial and recharged
- [ ] Sender ID and templates approved on DLT (India)
- [ ] DLT id or name filled on each SMS template, in every language
- [ ] SMS switched on only for the events you want in Notification Settings
- [ ] Spending cap and alerts set
- [ ] Real OTP received on two networks
