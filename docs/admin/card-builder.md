---
id: card-builder
title: Product Card Builder
sidebar_position: 49
---

# Product Card Builder

Menu path: **Storefront Builder → Product Card Builder**

Design how product cards look in the customer app, on tablets and on the website — corners, colours, image box, badges, which details show and in what order, and the add button. Each product section in the [Home Builder](/docs/admin/home-builder), [Page Builder](/docs/admin/page-builder) and [Category Builder](/docs/admin/category-builder) can then use any design.

![Card Builder](/images/panel/card-builder.png)

## Card types

| Type | Used for |
| --- | --- |
| **Normal card** | Rails and grids. Screens without their own choice use the default normal card. |
| **List card** | One product per row. Search results and list layouts use the default list card. |

Each card shows its preview, **Default** and **Active** badges, and how many sections use it. Its menu has **Edit**, **Duplicate**, **Set as default**, **Activate** / **Deactivate** and **Delete**. Switch the preview between **App**, **Tablet** and **Website**.

Deactivating or deleting a design used in sections moves those sections to the default design; the confirmation says how many. The default design cannot be deactivated or deleted.

## Editing a design

**New card design** or **Edit** opens the editor: settings on the left, a live preview on the right. Click any part of the preview to open its settings. **Preview with a product** shows a real product; missing details (rating, options, discount, brand, unit, diet mark) use sample values so every part shows.

![Editing a card design](/images/panel/card-builder-editor.png)

| Group | Settings |
| --- | --- |
| **Card** | Corner radius, card gap, border width and colour, shadow, background (colour or gradient), inner padding, **Card width in rails** |
| **Image** | Aspect ratio, image fit, image box, image radius and background, a **Background picture** behind transparent product photos, **Swipe through product images** (website: on hover; apps: swipe). List cards add image side and width. |
| **On the image** | **Discount badge** (style, position, text, colours — only on discounted products), **Wishlist heart**, **Quick view** (website only), **Delivery time**, and **Grey out products that are out of stock** |
| **Text and details** | **Rows (drag to reorder)** — drag rows above Image to show them above the picture. Diet mark, unit placement, text alignment, name lines, size and weight, title and small-text colours, rating style and count. |
| **Price** | Layout, price and MRP colours, price size, **Show discount % beside price**, **Highlight price on a chip** |
| **Button** | Icon (or your own square icon), **Button Text** per language (empty uses "Add"), height, colours (empty uses the app's theme colour), counter colours, and **Show "N options" on the button** for products with more than one variant |

**Save** keeps the design; **Reset to prebuilt** puts back its original look.

:::info Ratings
When product ratings are switched off in settings, ratings are hidden on every card, whatever the design says.
:::

## Choosing a design for a section

In a product section of the Home, Page or Category Builder, **Card design** picks one of the active designs. Leave it empty to use the default.

## Permissions

**Card builder** permissions: list, create, update and delete.
