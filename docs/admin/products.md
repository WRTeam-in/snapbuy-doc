---
id: products
title: Products
sidebar_position: 55
---

# Products

Menu path: **Products → Manage Products** · **Products → Add Product**

Everything a customer can buy lives here. A product is created through a **five-step wizard**, and nothing reaches the catalogue until the last step is confirmed.

![Manage Products](/images/panel/products-list.png)

## The listing

| Control | What it does |
| --- | --- |
| **Published / Drafts** | Two tabs. A draft is a product saved part-way through the wizard — invisible to customers until it is completed and published. |
| **Country / Zone** | Narrows the list to products listed at the branches of that country or zone |
| **Filters** | Category, brand, status, sales channel |
| **Sort** | Latest, name, price |

Each card shows the product's status, category, sales channel, price and how many variants it has.

:::info Price on the card is indicative
A product is priced **per branch**, so the card shows one representative figure. The real prices live on the **Variants** step, branch by branch.
:::

## Step 1 — Category

![Choosing a category](/images/panel/product-step-category.png)

| Field | What it does |
| --- | --- |
| **Category** | Where the product sits in the catalogue tree |
| **Attributes from category** | The attributes this category offers — tick the ones this product varies by |

:::warning Pick the last level
A category that has sub-categories is shown for context but cannot be chosen. Only a leaf category accepts products.
:::

:::danger The category decides the attributes, and the attributes decide the variants
Attributes are inherited from the category, and the values you tick here build the variant matrix in step 3. Changing the category of a product that already has variants means rebuilding them, so get this right first.
:::

If the category has no attributes, add them under **Categories → Attributes** before creating the product.

### How attribute values look in the app

Each attribute has a **Display Type** under **Categories → Attributes**:

| Display Type | The customer picks from |
| --- | --- |
| **Text** | Plain buttons with the value's name — sizes, pack weights |
| **Colour** | Colour dots. Give each value a **Colour Code**, and a **Second colour** for two-tone items. |
| **Image** | Small pictures — a fabric or pattern. Upload a **Swatch Image** per value. |

Category **custom fields** can now also be of type **Image**, so each product can carry a picture as one of its details.

## Step 2 — Product Details

The step is split into sections. **Basic Info** and **More details** have a tab per language. The other sections belong to the product as a whole, so they show on the default language tab only.

![Product details](/images/panel/product-step-details.png)

### Basic Info

| Field | What it does |
| --- | --- |
| **Product Name** | Shown everywhere. Translatable — one name per language. |
| **Brand** | Optional. Powers brand pages and the Top Brands section in [Home Builder](/docs/admin/home-builder). **Add Brand** creates one without leaving the form. |
| **Product Type** | `None`, `Veg`, `Non-veg`, `Chemical`, `Eggetarian`, `Medical` — the diet or handling marker shown on the product card |
| **Sales channel** | `Quick commerce`, `eCommerce` or `Both`. Only branches matching this channel are offered for inventory in step 3. A product sold only at the POS counter shows **Not sold online**. |
| **Status** | Inactive products disappear from the apps immediately |
| **Prescription Required** | Shown for a **Medical** product. The customer must upload a prescription (image or PDF) before the order can be placed. |
| **Short Description** | Optional. One or two lines under the product name. |
| **Description** | The full rich-text description |

**Generate with AI** drafts either description from the product name and category. Treat it as a first draft and read it before saving.

:::tip Fill most of this step from the product name
**Suggest with AI** on this step fills short description, description, tags, manufacturer, country of origin and brand in one go, from the name you typed. It only offers your own brands; when it recognises a brand you do not stock, it tells you rather than inventing one. Needs [AI Settings](/docs/admin/ai-settings) set up.
:::

:::warning The sales channel decides which branches you can stock
Set it before step 3. Switching it afterwards drops the branches that no longer match, and their pricing with them.
:::

### More details

Optional. Each one is shown on the product page only when filled.

![More details, order rules, batches and food sections](/images/panel/product-step-details-more.png)

| Field | What it does |
| --- | --- |
| **Manufacturer** | Free text, printed on the product page |
| **Made In** | Country of origin |
| **Tags** | Comma-separated. They feed search and related-product matching. |

### Order rules

| Field | What it does |
| --- | --- |
| **Minimum Order Quantity** | The smallest quantity a customer can add to the cart. Default `1`. |
| **Quantity Step** | The quantity goes up and down by this amount — `6` for a pack of 6. The minimum order quantity must be a multiple of it. |
| **Total Allowed Quantity in Cart** | The most of this product one cart may hold. `0` means no limit; otherwise at least the minimum order quantity. |
| **COD Available** | Whether cash on delivery may be used for this product. Used when the country's COD mode is **Product wise** — see [Payment Gateways](/docs/admin/payment-gateway#cash-on-delivery). |

### Batches & expiry

For products with lot numbers or a use-by date, such as food, medicine or cosmetics.

![Batches & expiry](/images/panel/product-batches-expiry.png)

| Field | What it does |
| --- | --- |
| **Track batches / lot numbers** | Each delivery gets a batch number, so you can trace and recall it |
| **Track expiry dates** | Each batch has its own expiry date. Expired stock stops selling automatically. |
| **Shelf life (days)** | Pre-fills the expiry date when receiving: receiving date + shelf life |

See [Stock Management](/docs/admin/stock-management#batches--expiry) for how batches are sold, held, recalled and written off.

### Food & addons

| Field | What it does |
| --- | --- |
| **Is this a food item?** | Made to order, with [addons](/docs/admin/food-items-addons) |
| **Set addons for this product** | Shown for a food item. **Addons** opens the addon groups and options for this dish. |
| **Is this sold only as an addon?** | Attachable to a dish, never listed on its own |

### Return and cancellation policy

| Field | What it does |
| --- | --- |
| **Return Status** | `Returnable` or `Not returnable` |
| **Return Days** | How many days after delivery a return may be raised. Shown only when returnable. |
| **Cancelable** | Whether the customer may cancel at all |
| **Cancellable Till** | The order status up to which cancelling is allowed. A product sold on both channels gets one setting for **Quick** and one for **eCommerce**, because the two move at different speeds. |

:::info These beat the global settings for this product alone
A shop-wide return window is a default. What you set here is what the customer actually gets for this product.
:::

### Where it sells

Shown when the [POS](/docs/admin/pos) plugin is installed.

![Where it sells](/images/panel/product-step-where-sells.png)

| Field | What it does |
| --- | --- |
| **Sell online** | On: sold in the app and on the website. Turn it off to keep a product off the app and website but still sell it at the counter. |
| **Sell in POS** | On: the counter can sell it |
| **Different for some branches** | Sets both switches per branch instead of for every branch |

See [Which products the counter sells](/docs/admin/pos#which-products-the-counter-sells).

## Step 3 — Variants

This is where price and stock live. A product has at least one variant, even when nothing varies.

![Variant matrix](/images/panel/product-step-variants.png)

### The variant matrix

Tick the values for the attributes this product varies by and leave the rest empty. **Every combination becomes a variant** — two pack sizes and three colours make six.

**Generate All Variants** builds them in one go; the banner tells you how many you are about to create.

:::tip Suggest variants with AI
**Suggest variants with AI** reads the product name, the category's attributes and how products already in that category are split, then proposes the values this product should come in — plus the specifications that are the same for every variant. You tick what to keep. Values your catalogue does not have yet are created only when you accept them. See [AI Settings](/docs/admin/ai-settings).
:::

### Per-variant fields

| Field | What it does |
| --- | --- |
| **Variant Name** | Shown in the variant picker — *Red / 0-1 yr* |
| **SKU** | Your own stock code. Required, and the key the bulk sheets match on. |
| **Barcode** | The code printed on the pack (EAN, UPC or your own). Scan it or type it; leave empty if there is none. The [POS](/docs/admin/pos) counter, stock scanning and [labels](/docs/admin/product-labels) use it. |
| **HSN Code** | The internationally standardised goods code used for GST and invoicing — `6109` for T-shirts. Printed on invoices when set. |
| **Weight (kg)** | Dead weight of one unit. Courier integrations quote and label from it. |
| **Package Size (cm)** | Length × breadth × height of one packed unit, used for volumetric weight |
| **Main Image** | The picture used on cards and listings. Recommended 800×800px. |
| **Other Images** | The gallery on the product page. JPG, PNG, GIF, WEBP, SVG — and **MP4 video**, which plays in the gallery. |
| **Custom Sections** | Extra structured blocks the category defines — nutrition, storage, FSSAI licence, disclaimers. Shown only when the category has them. |

**Choose From Media** picks an image already uploaded instead of uploading it again.

:::danger A variant with no weight cannot be shipped by courier
[Shiprocket](/docs/admin/shiprocket-addon) refuses to quote a parcel whose weight is unknown, and the ship dialog names the products that are missing one. Fill the weight for anything you post.
:::

### Branch-wise inventory

Each card below the variant is one **branch** that matches the product's sales channel.

![Per-branch pricing and stock](/images/panel/product-branch-inventory.png)

| Field | What it does |
| --- | --- |
| **Listed** | On: customers can see and buy this SKU at this branch. Off hides it there without losing the quantities. |
| **Purchase Price** | What it costs you. Required — it is what the margin is calculated from. |
| **Selling Price** | The normal price, in that branch's currency |
| **Discounted Price** | The offer price. Leave empty for none. |
| **Customer Price** | Read-only — what the shopper actually sees, tax included if tax is added |
| **Tax Category** | The product's tax category at this branch, the same for every variant. The **rate** comes from the country's [tax rules](/docs/admin/tax-settings). Choose **No tax** (the first option) to stop taxing it at this branch. |
| **Price includes tax** | Shown beside the tax category once one is chosen. On when the price you typed already has tax in it. |
| **Estimated margin** | Read-only — selling minus purchase, as an amount and a percentage |
| **Quantity-based slab pricing** | Optional cheaper price per quantity band: *Min Qty*, *Max Qty*, *Price*. Leave the last row's Max Qty blank to mean "and above". The base selling price applies when no slab matches. |
| **Stock Limit Type** | `Limited` tracks quantities; `Unlimited` never runs out |
| **Stock status** | Customer-facing *In stock* / *Out of stock*, independent of the numbers — use it for a manual sell-out |
| **Opening stock** / **Available** | On a new branch row, type the opening stock (with its batch number and expiry date when the product tracks them). After saving, **Available** is read-only: change stock on [Stock Management](/docs/admin/stock-management) with **Adjust**, so every change has a reason and a record. **Batches** opens the row's batches. |
| **Reserved** | Units held in carts and pending orders. Managed automatically — not editable. |
| **Min alert** | Low-stock threshold for this branch, used for replenishment alerts and reporting |
| **Reorder quantity** | How many to order when stock runs low — used by [Reorder](/docs/admin/reorder) |
| **Shelf location** | Where it sits in the branch, e.g. `A3-2`. Used by stock counts and labels. |
| **Preferred supplier** | Who it is usually bought from — used by Reorder and **Create purchase orders** |

**Copy first branch to all** applies the first branch's pricing and stock to every other branch.

:::danger Check every branch that prices in another currency
The copy is a straight number copy. `65` stays `65` whether that branch charges in ₹, £ or AED. Review each one afterwards.
:::

:::info Why there is no single global price
Pricing is held per branch and per variant, so one outlet can run a promotion while another does not, and each prices in its own currency. A product with no price at a branch is simply not sold there.
:::

## Step 4 — SEO

![SEO step](/images/panel/product-step-seo.png)

| Field | What it does |
| --- | --- |
| **Meta Title** | The browser-tab and search-result title |
| **Meta Keywords** | Comma-separated keywords |
| **Meta Description** | The snippet under the search result |
| **Schema Markup** | Structured data for rich search results |

**Generate SEO with AI** fills the three text fields from the product you have already described.

:::tip Leave it blank rather than stuffing it
An empty meta description makes search engines write their own from the page, which is usually better than a keyword list. Write one when you have something specific to say.
:::

## Step 5 — Review

![Review step](/images/panel/product-step-review.png)

The last step lists every variant about to be created, with its SKU, pricing and the branches it will be listed at.

**Nothing is saved until you press Create Products.** Until then the whole wizard is a draft in your browser.

:::tip Save as Draft to come back later
**Save as Draft** stores an unfinished product under the **Drafts** tab on the listing. Customers never see a draft. It is also how you get a product id early — the [Addons](/docs/admin/food-items-addons) editor needs a saved product.
:::

## Editing an existing product

Opening a product from the listing puts you back in the same five steps, with every step unlocked. Changes save per step, so you can edit prices without touching the description.

Adding an attribute value later and pressing **Generate All Variants** adds the missing combinations and leaves the existing ones alone.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Category cannot be selected | It has sub-categories | Pick a leaf category |
| No attributes offered | The category has none | Add them under Categories → Attributes |
| No branches on step 3 | None match the product's sales channel | Change the channel, or set the branch's fulfilment type on [Branches](/docs/admin/branches) |
| Product invisible to customers | Not **Listed** at the branch serving that zone, or Status inactive | Tick Listed on that branch; check Status |
| Price shows but nobody can buy | Stock status *Out of stock*, or Available is `0` with Limited stock | Restock, or switch Stock Limit Type to Unlimited |
| Courier booking refuses the item | The variant has no **Weight** | Fill Weight (kg) on that variant |
| Margin looks wrong | Purchase price missing or includes tax inconsistently | Re-enter purchase price; check **Price includes tax** |
| Changes not visible in the app | The product is still a **draft** | Finish the wizard and press Create Products |

## Checklist

- [ ] Leaf category chosen, with the right attributes ticked
- [ ] Sales channel set before pricing
- [ ] Tax category set — it drives the rate in every country
- [ ] Every variant has an SKU and a main image
- [ ] Weight and package size filled for anything shipped by courier
- [ ] Purchase and selling price set at every branch that should sell it
- [ ] Stock quantities and min alert set where stock is Limited
- [ ] Return and cancellation policy matches what you can actually honour
- [ ] Created the product and opened it once in the app
