---
id: app-onboarding
title: App Onboarding
sidebar_position: 19
---

# App Onboarding

Menu path: **Settings → App Onboarding**

The welcome screens a customer — or a delivery boy — sees the first time they open the app. Set the pictures, text, colours and what each button does, and preview the flow before it goes live.

![App Onboarding](/images/panel/app-onboarding.png)

Pick **Customer App** or **Delivery Boy App** at the top. Each has its own screens and settings. The customer app starts with three ready-made screens.

## Screens

**Add Screen**, or **Edit** one in the list. Drag screens to change the order. Only active screens show in the app; with no active screens, the app shows its built-in ones.

![Editing an onboarding screen](/images/panel/app-onboarding-edit.png)

| Field | What it does |
| --- | --- |
| **Title** / **Subtitle** | Per language |
| **Button Text** | Leave empty to use the app's own Next text |
| **Image** | The picture on the screen. **Reset** puts back the default one. |
| **Background color**, **Text color**, **Button color**, **Button text color** | `#RRGGBB` |
| **Button action** | What tapping the button does |

| Button action | What happens |
| --- | --- |
| **Next screen** | Moves on |
| **Ask for location, then next** | Asks for location permission, then moves on |
| **Ask for notifications, then next** | Asks for notification permission, then moves on |
| **Open login** | Ends onboarding at the login screen |
| **Get started: close onboarding** | Ends onboarding |

Permission requests move on even if the user says no. Each permission or ending action can be used on one active screen only.

:::warning Put ending actions last
**Open login** and **Get started** end onboarding, so active screens after them are never shown. The page warns you when that happens.
:::

## Onboarding Settings

| Setting | What it does |
| --- | --- |
| **Show Skip button** | Lets users skip the screens |
| **Auto scroll screens** | Moves to the next screen by itself, **Seconds per screen** between 2 and 15. Stops on the last screen. |
| **Page indicator** | **Dots**, **Progress line**, **Numbers (1 / 4)** or **None** |

**Preview** walks through the flow as the app will: tap the button or Skip, and see where the app asks for permissions and where onboarding ends.

## Permissions

The **App settings** permission opens this page.
