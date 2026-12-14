---
id: ai-assistant-addon
title: AI Assistant
sidebar_position: 53
---

# AI Assistant

Plugin type: **Feature** · Menu path: **Settings → Plugins → AI Assistant → Settings**

An AI helper for your staff and a shopping assistant for your customers. In the panel it answers questions about sales and stock, writes drafts and proposes changes for you to approve. In the apps and on the website it helps logged-in customers find products, build lists, place orders and track them. It can also be connected to Claude, ChatGPT or Gemini, so those apps work with your store directly.

Install it the way every plugin installs — see [Plugins](/docs/admin/plugins).

![AI Assistant on the Plugins page](/images/panel/ai-assistant-card.png)

## What it adds

| | |
| --- | --- |
| **Team assistant** | A chat inside the panel: reports, drafts, and changes that wait for your approval |
| **Shopping assistant** | A chat in the app and website for logged-in customers: search, cart, orders, tracking |
| **Pictures** | Makes product, category and brand images when it creates records |
| **AI apps (MCP)** | Claude, ChatGPT or Gemini can work with your store as the person who connected them |
| **Handovers** | When the shopping assistant cannot help, it passes the customer to your team in the store chat |

:::danger Changes are proposed, not applied
Anything that touches live data — prices, stock, promo codes, order steps, push messages, a reply to a customer — arrives as an **approval card**. Nothing runs until a person presses approve, and the change then runs with **that person's own permissions**. Deleting records, issuing refunds and reading or writing payment credentials are closed to it entirely.
:::

## Before you install

| You need | Why |
| --- | --- |
| **SnapBuy 1.7.0 or newer** | The plugin refuses to install on an older core. See [System Updater](/docs/admin/system-updater). |
| **AI turned on**, with a ready provider | The assistants use the same provider, model and key as every other AI feature — see [AI Settings](/docs/admin/ai-settings) |
| **Your purchase code** | Entered once at install, like any plugin |
| Outbound HTTPS from your server | For the licence check, and for every call to the AI provider |
| A **public https address** | Only needed for AI apps (MCP). Everything else works on any address. |

:::warning No AI settings, no assistant
The plugin does not carry a key of its own. If the AI master switch is off, or the active provider has no key and model, the settings page says **Set up and turn on an AI provider first** and gives you a button straight to **Settings → Third-party API Credentials → AI Providers**.
:::

## Installing

1. Buy the plugin and download its zip, untouched.
2. **Settings → Plugins → AI Assistant → Install**, enter the purchase code, upload the zip.
3. Open [AI Settings](/docs/admin/ai-settings) and check the master switch is on and your provider shows **Ready**.
4. Open **Settings → Plugins → AI Assistant → Settings** and work through the four parts below. **Both assistants start switched off** — every message costs money, so nothing talks to a model until you say so.

## Opening the assistant in the panel

Once the **Team assistant** is switched on and your login may use it, a ✨ button appears in the panel header, at the top right beside the theme switch. That is the assistant.

![The AI assistant button in the panel header](/images/panel/ai-assistant-open-button.png)

Click it and the chat slides in over whatever page you are on — you never leave your work to ask something.

![The AI assistant chat](/images/panel/ai-assistant-chat.png)

### The other ways in

| Way in | What happens |
| --- | --- |
| **Global search** (`⌘K` / `Ctrl+K`) | Type a question and the first group of results is **AI assistant → Ask the AI assistant**. Press enter and the chat opens with that question already sent. |
| **Shield button** in the header | Appears with a count only when connected AI apps have changes waiting. Opens the **Approvals** tab. |
| **Headset button** in the header | Appears with a count only when customers are waiting for staff. Opens the handovers list. |

![Asking from global search](/images/panel/ai-assistant-search.png)

### Inside the chat

| Control | What it does |
| --- | --- |
| **Ask about your store** | A new chat offers a few example questions — today's briefing, a restock list, this month's sales — to tap instead of typing |
| **Message box** | Ask in plain words. `Enter` sends, `Shift + Enter` makes a new line. |
| **Photo button** | Attach a JPG, PNG or WebP up to 5 MB — a shelf photo, a supplier sheet — and ask about it. The model in use must be able to read images. |
| **Stop** | Cuts the answer short while it is working |
| **New chat** (pencil) | Starts a fresh conversation |
| **Chat history** (clock) | Your past chats, to reopen or delete. They are deleted automatically after the retention days you set. |
| **Step lines** | While it works it names each thing it is doing — *Reading the dashboard*, *Searching orders*, *Proposing new prices* — with a tick or a cross |
| **Approval cards** | A proposed change appears in the conversation itself, with approve and reject |
| **Try again** | Shown under an error, to resend the last message |

Every chat ends with **AI can make mistakes. Check important numbers.** — it is reading your real data, but it is still a model.

:::info Who sees the button
Only panel staff with the **AI assistant** permission, and only while the Team assistant is switched on. Branch logins and delivery-boy logins do not get it, whatever their permissions say.
:::

## The settings page

The page has up to five tabs. Which ones you see depends on your permissions.

| Tab | Holds | Needs |
| --- | --- | --- |
| **Settings** | The four parts: Shopping assistant, Team assistant, Pictures, Connect AI apps | `ai_assistant` + `manage_api_credentials` |
| **Business info** | Facts the shopping assistant may answer customers from | `ai_assistant` |
| **AI apps** | The AI apps connected with *your* login, and what they did lately | `ai_assistant` |
| **Approvals** | Changes connected AI apps have asked for, waiting for a person | `ai_assistant` |
| **Handovers** | Customers the shopping assistant passed to your team | `chat`, and handover switched on |

![AI Assistant settings](/images/panel/ai-assistant-settings.png)

The four parts of the **Settings** tab are picked from the menu on the left; each one saves on its own.

:::info Which tabs you see
The first four need the **AI assistant** permission (a super admin always has it). **Handovers** appears only when your login may use the store chat **and** handover is switched on in the shopping assistant settings — so a support agent with the chat permission sees that tab alone, and nobody sees it while handover is off.
:::

---

## Settings → Shopping assistant

The customer-facing chat, in the app and on the website, for **logged-in customers only**.

### The switch

On or off, with a badge beside it. **Off by default.** Customer messages are sent to your AI provider; the customer's name, contact details, address and payment details are not added to them.

### How customers see it

| Field | What it does |
| --- | --- |
| **Assistant name** | Up to 40 characters. Shown in the app and website, and the assistant introduces itself with it. Empty falls back to **Shopping assistant**. |
| **Picture → Default** | The app and website show their own assistant icon |
| **Picture → Custom picture** | Your uploaded image or animation. Square **JPG, PNG, WebP or GIF up to 1 MB**, or a **Lottie animation (.json) up to 2 MB**. Upload one before choosing Custom. |

:::tip A Lottie avatar is an animation, not a video
Use a Lottie `.json` with its images embedded and no expressions, or it is refused. Keep it under 2 MB — your server's own `upload_max_filesize` can refuse it before SnapBuy does, and the panel tells you when that happens. See [PHP ini settings](/docs/admin/php-ini-settings).
:::

### Suggested questions

Up to **eight** questions, 80 characters each, shown as taps when a customer opens a new chat, in the order you put them. Reorder with the arrows, remove with the bin, or press **Start with examples** to fill the list with four. A preview under the list shows exactly what customers will see.

Leave the list empty and the app shows its own suggestions.

### What it may do

Searching your products is always allowed. These two switches decide the rest.

![What the shopping assistant may do](/images/panel/ai-assistant-shop-abilities.png)

| Switch | Default | What it allows |
| --- | --- | --- |
| **Let it look up the customer's own orders** | On | Order numbers, status, items and totals, and products bought before, are sent to the AI when a question needs them |
| **Let the assistant act for customers** | Off | Change the cart, reorder, manage the wishlist and back-in-stock alerts, and prepare an order (cash on delivery, wallet or online), a cancel, a return or a review |

:::danger Acting for customers still ends with the customer tapping to confirm
Orders, cancels, returns and reviews happen only after the customer confirms the summary — in the app, or by saying yes in their own AI app. The assistant never completes one by itself.
:::

With **Let the assistant act for customers** on, two limits appear:

| Field | Default | |
| --- | --- | --- |
| **Orders by chat per customer per day** | 3 | 0 means no limit |
| **Largest order by chat** | 0 | Larger orders must be placed in the app. 0 means no limit. |

### Hand over to staff when the assistant cannot help

Off by default. On, the assistant offers the customer a person, then passes them to your team in the [store chat](/docs/admin/chat-settings), where the conversation continues.

![Handover settings](/images/panel/ai-assistant-handover.png)

| Field | What it does |
| --- | --- |
| **Who receives handovers** | Tick the staff who should get them. **None ticked: everyone who may use the store chat.** The first to claim a customer takes it. |
| **Team available from / Until** | Store time. Leave both empty if someone is always available. |
| **Remind the team after (minutes)** | Default 10. When nobody has claimed a customer by then, everyone who receives handovers is reminded. 0 turns it off. |
| **Message outside these hours** | Optional, up to 300 characters. Replaces the built-in "our team is away" line. |

:::info Outside the hours customers are still handed over
They are told when the team will be back, and the request waits in the **Handovers** tab. Nobody is left talking to a chat that cannot help them.
:::

### Used this month, limits and advanced

A usage bar shows the tokens used this month against the monthly limit — green, then amber at 70%, red at 90%.

![Limits and advanced](/images/panel/ai-assistant-limits.png)

**Limits and advanced** (collapsed; the defaults suit most stores):

| Field | Default | |
| --- | --- | --- |
| **Messages per customer per day** | 30 | 0 means no limit |
| **Tokens per month for the store** | 10,000,000 | 0 means no limit |
| **Keep chats for (days)** | 30 | 1–365. Older chats are deleted every night. |
| **Assistant model** | empty | A model id of the provider in use. Empty uses the model set in AI settings. |
| **Test assistant** | — | Checks the model can use tools properly |

### Saving

Each part has one save bar at the bottom that reads **You have unsaved changes** or **All changes saved**, with **Discard** beside it. The main on/off switch saves immediately; everything else waits for **Save**.

---

## Settings → Team assistant

The chat your staff use inside the panel. Same frame as above, without the appearance, suggestions and handover blocks.

![Team assistant settings](/images/panel/ai-assistant-team.png)

**Off by default.** Looking up store data is always allowed. Customer names and contact details are not sent to the AI from its lookups.

| Switch | Default | What it allows |
| --- | --- | --- |
| **Let the assistant create records** | On | Attributes, product drafts, and brands, promos and blogs that are created **switched off**. Off means it can only look things up. |
| **Let the assistant propose live changes** | On | Prices, stock, promos, categories, order steps and push messages. Each shows an approval card and nothing runs until an admin approves it. |

| Field | Default | |
| --- | --- | --- |
| **Messages per admin per day** | 100 | 0 means no limit |
| **Tokens per month for the store** | 5,000,000 | 0 means no limit |
| **Keep chats for (days)** | 30 | Older chats are deleted every night |
| **Assistant model** | empty | Optional override, as above |
| **Test assistant** | — | Answers **This model works with the assistant**, or **This model did not use tools correctly. Choose another model.** |

:::warning Run the test before you trust the model
The assistant works by calling tools — reading the dashboard, searching orders, proposing a price change. A model that cannot do that reliably answers confidently from nothing. The test is one call and it is the only honest way to find out.
:::

:::info Who can use it
Branch logins and delivery-boy logins cannot use the team assistant. Panel staff need the **AI assistant** permission the plugin adds.
:::

### What the approval cards look like

When the assistant proposes something live, you get a card: what will change, how long it is valid for, and approve or reject. The cards are:

| Card | Note on the card |
| --- | --- |
| **Change prices and stock** | Items with quantity prices are left alone. Can be reverted afterwards — stock is not changed back. |
| **Change promo code** | Customers can use this code at once |
| **Create a live category** | Customers will see it at once. With no attributes chosen it is created switched off. |
| **Change order status** | The customer may be notified. Cannot be undone here. |
| **Update order items** | Items already further along, cancelled or returned are left as they are |
| **Show or hide product** | — |
| **Assign delivery boy** | The delivery boy gets a notification and the customer an email |
| **Reply to customer** | Sent to the customer straight away as the store. Read it before approving. |
| **Send push to all customers** | A sent push cannot be taken back |

:::warning Cards expire, and stale data is refused
Each card is valid for a stated number of minutes. If the underlying data changed after the card was shown, approving it saves nothing and asks you to request it again — so you can never approve yesterday's numbers by accident.
:::

---

## Settings → Pictures

Lets the assistant make a picture when it creates a product, category or brand, or improve a photo you gave it (a white background, for example). A photo you give is used as it is unless you ask for it to be changed.

![Picture settings](/images/panel/ai-assistant-pictures.png)

| Field | Default | What it does |
| --- | --- | --- |
| **Let the assistant make pictures** | Off | The master switch for image generation |
| **Picture provider** | OpenAI | OpenAI or Google Gemini. A provider with no key in AI settings is marked **— no key**. |
| **Picture model** | empty | Picked from the provider's loaded models, or typed in (`gpt-image-…`, `gemini-…-image`) |
| **Pictures per month** | 100 | 0 means no limit. The line underneath shows how many were made this month. |

:::warning Pictures are billed per picture, not per token
Each one costs a few cents at the provider, which is why there is a separate monthly cap. Photos and links you give the assistant are free. Set the cap to what you are willing to spend before you turn this on.
:::

The key comes from [AI Settings](/docs/admin/ai-settings) — save a key for that provider there first, or the model list stays empty.

---

## Settings → Connect AI apps

Lets Claude, ChatGPT, Gemini or another AI app work with this store over **MCP**. The app does the thinking, so these conversations do **not** use your AI provider or count against its limits.

![Connect AI apps](/images/panel/ai-assistant-mcp.png)

| Switch | What it does |
| --- | --- |
| **Admins and staff can connect AI apps** | Each person signs in with their own panel login and gets only their own permissions. Changes wait in **Approvals**. |
| **Customers can connect AI apps** | Customers sign in with their store account and can search, see their cart and their orders. The line underneath counts how many have connected one. |

With a switch on, the **address to give the AI app** appears with a copy button — one for the admin side, one for the shop side.

:::danger AI apps need a public https address
An AI app cannot reach `localhost`, an IP address or plain http. The panel warns you when the address it would hand out is not https. Everything else in this plugin works without it.
:::

### Changes AI apps can make without approval

A list of switches, all off to start with:

| Switch |
| --- |
| Move orders to their next status (including e-commerce items) |
| Assign a delivery boy |
| Change prices and stock |
| Change prices by a percentage |
| Switch a promo code on or off |
| Send a push message to all customers |
| Reply in a customer support chat |
| Show or hide a product in the shop |

**Switched on:** the change runs as soon as the AI app asks, with the connected person's own permissions, and is listed in **Approvals** as done.
**Switched off:** it waits in **Approvals** for a person.

New categories always wait, because they need an image.

:::danger Turn these on one at a time, and only for people you trust
This is the one place in the plugin where something changes your live store without a person pressing approve. "Send a push message to all customers" cannot be taken back; a percentage price change touches your whole catalogue. Start with everything off and open up only what your team actually asks for.
:::

### Other AI app return addresses

Claude, ChatGPT, Gemini and the desktop apps are already allowed. Add a domain here, one per line, only for another AI app you trust.

---

## Business info

Facts the shopping assistant may answer customers from: opening hours, delivery areas, bulk orders, your return policy.

![Business info](/images/panel/ai-assistant-business-info.png)

| | |
| --- | --- |
| **Topic** | A short title, up to 120 characters — "Opening hours" |
| **What the assistant should know** | Up to 2,000 characters — "Open every day from 8 am to 10 pm. Orders after 9 pm are delivered the next morning." |
| **The assistant may use this topic** | Switch a topic off without deleting it |

Up to **50 topics**. The assistant is told only the topic titles and reads the one a question needs, so a long list costs nothing until it is used.

:::info Live data always wins
Prices, stock and orders are read from the store, never from here. Business info answers the questions your data cannot — and it reaches the model as plain text it cannot take instructions from.
:::

---

## AI apps

The apps connected with **your own** login: the app's name, what it may do, when it was connected, when it was last used, and its recent activity with each call marked worked or failed.

| Access level | What the app may do |
| --- | --- |
| **Look things up** | Sales, orders, products, stock and reports. It cannot change anything. |
| **Look up and create drafts** | Also product drafts, and brands, attributes, promos and blogs created switched off |
| **Look up, create and propose changes** | Also propose price, stock, promo, order and push changes, each waiting in the panel for approval |

**Disconnect** removes its access straight away; it can be connected again later.

---

## Approvals

Everything connected AI apps have asked for that a person still has to decide, with the app's name and the time. Approving runs the change here, in the panel, as you — exactly like approving a card in the chat. The tab carries an amber badge with the number waiting.

---

## Handovers

Customers the shopping assistant could not help. The conversation itself happens in the store chat; this list says who is waiting, why and who has them. It refreshes every 30 seconds.

| On a row | |
| --- | --- |
| **Status** | **Waiting**, **Taken** or **Resolved** |
| **Reason** | Asked for a person · Assistant could not answer · Complaint · Order problem · Payment problem · Other |
| **Assistant's note** | A short summary of what the customer wanted |
| **From an AI app** | The customer was using their own AI app rather than your app |
| **Open chat** | Jumps to that conversation in [Chat](/docs/admin/chat-settings) |
| **Claim** | Takes the customer. The first to claim gets them. |
| **Assign to** | Hands them to a specific person |
| **Mark resolved** | Closes the request; the customer is told the team has finished |

Switch between **Open** and **Resolved** at the top. If handover is switched off in the shopping assistant settings, the tab says so and no new customers arrive.

---

## What it costs

Every answer from either assistant is a call to your own AI provider, billed by them against your key — SnapBuy adds nothing. Chat turns are longer than the panel's other AI jobs, so watch them for the first few days.

**AI usage, last 30 days** on the [AI Settings](/docs/admin/ai-settings#usage) page lists the assistants on their own rows — **AI assistant** for real conversations, **AI assistant test** for connection tests — with how many failed and the tokens used. Pictures are billed separately, per picture.

| Cost | Controlled by |
| --- | --- |
| Team assistant | Messages per admin per day · Tokens per month |
| Shopping assistant | Messages per customer per day · Tokens per month |
| Pictures | Pictures per month |
| AI apps (MCP) | Nothing — the connected app pays for its own thinking |

:::info The customer chat is the one that can grow
Panel chat is used by a handful of staff. A shopping assistant open to every customer is used by as many people as your shop has. Turn it on, watch the usage bar for a week, and choose the model with that number in front of you. See [Third-Party Service Costs](/docs/admin/third-party-costs#ai-content-generation).
:::

:::tip Pick a stronger model for the assistants than for product descriptions
Writing a description is short and forgiving, so a "flash" or "mini" model does it well. The assistants look data up and reason over it; a weak model is the usual reason you see "the AI model made a mistake while looking up data". A mid-tier model costs a little more per call and fails far less.
:::

## Permissions

| Permission | Covers |
| --- | --- |
| **`manage_plugins`** | Installing, enabling, uninstalling the plugin |
| **`manage_api_credentials`** | The **Settings** tab — both assistants, Pictures, Connect AI apps |
| **`ai_assistant`** (added by the plugin) | Using the team assistant at all |
| **`chat`** | The Handovers tab, once handover is switched on |
| The approver's own permissions | Publishing what the assistant proposed — a price change needs `product_update`, a new category `category_update`, and so on |

See [Roles & Permissions](/docs/admin/roles-permissions).

:::danger `manage_plugins` is a powerful permission
Whoever holds it can install code that runs on your server. Keep it with the people who administer the installation.
:::

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Not compatible with this core version | The panel is older than 1.7.0 | Update SnapBuy, then install the plugin |
| **Set up and turn on an AI provider first** | The AI master switch is off, or the active provider has no key and model | Fill both in [AI Settings](/docs/admin/ai-settings), check the **Ready** badge |
| No **Settings** tab on the page | The login lacks `manage_api_credentials` | Grant it, or ask someone who has it |
| **You do not have access to the AI assistant** | The login lacks the `ai_assistant` permission, or it is a branch or delivery-boy login | Grant the permission; branch logins cannot use the team assistant |
| **This model did not use tools correctly** | The chosen model cannot handle tool calls well | Pick a stronger model, in AI settings or in the assistant's own model field |
| **The AI model made a mistake while looking up data** | Same cause, hit mid-conversation | As above |
| **You have reached today's message limit** | The per-day limit for that admin or customer | Raise it under Limits and advanced |
| **The store has reached this month's AI limit** | The monthly token cap | Raise it, or wait for the month to turn |
| Customers do not see the shopping chat | Its switch is off, or the app has not reloaded the store's settings | Turn it on, then reopen the app |
| The assistant will not make a picture | Pictures are off, no key for that provider, or the monthly cap is used up | Check the Pictures part |
| An AI app cannot connect | The store is not on a public https address, the switch is off, or the app's domain is not allowed | Check the address shown, the switch, and the return-addresses box |
| **Your panel login does not have the AI Assistant permission** | Shown while connecting an AI app | Grant `ai_assistant` to that role |
| Nobody answers handovers | Nobody is ticked and no role has the Chat permission, or it is outside the team's hours | Give a role `chat`; check the hours and the reminder |
| Everything stopped after a migration | `APP_KEY` changed, so the stored provider key no longer decrypts | Re-enter the API key, and the purchase code if the licence shows **Unverified** |

## Checklist

- [ ] SnapBuy is 1.7.0 or newer; plugin installed, enabled, licence valid
- [ ] AI master switch on, active provider **Ready**, **Test assistant** passed
- [ ] Team assistant turned on deliberately, with its create and change switches set to what you want
- [ ] Shopping assistant named, pictured and given suggested questions before it is switched on
- [ ] "Let the assistant act for customers" decided, with daily and per-order limits set
- [ ] Handover staff, hours and reminder set — or handover left off
- [ ] Pictures capped at a monthly number you are happy to pay for
- [ ] AI apps left off unless you use them; direct-change switches opened one at a time
- [ ] Business info topics written for the questions your data cannot answer
- [ ] Usage bar checked after the first week, before settling on a model
