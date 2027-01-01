---
id: login-settings
title: Login Settings
sidebar_position: 20
---

# Login Settings

Menu path: **Settings → Login Settings**

Decides how customers sign in, how **admins and branch users** sign in to this panel, and the password rules everyone must meet.

![Login settings page](/images/panel/login-settings-page.png)

:::danger Test every change on a real device before leaving this page
A wrong combination here locks out your entire customer base at once, with no error the customer can act on. Sign in yourself after every change.
:::

## Login methods

| Method | What it does |
| --- | --- |
| **Phone Login** | Sign in with a mobile number |
| **Google Login** | Google account sign-in |
| **Apple Login** | Apple ID sign-in |
| **Email Login** | Email address and password |

:::warning At least one of Phone or Google must stay enabled
SnapBuy refuses to save with both disabled: *"At least one of phone login or google login must be enabled."* Email and Apple alone are not accepted as the only routes in.
:::

:::info Apple sign-in is mandatory for the iOS App Store
If your iOS app offers any third-party sign-in — Google, Facebook — Apple's review guidelines require Apple Sign-In as well. Omitting it is a common rejection reason.
:::

## Phone login — how the OTP is sent

With **Phone Login** on, choose how the verification code is delivered:

| Option | Sends OTP via |
| --- | --- |
| **Firebase Authentication** | Google Firebase |
| **Custom SMS Gateway (OTP based)** | Your own SMS provider — Twilio, MSG91, Fast2SMS or 2Factor |

:::danger One of the two is required
Enabling phone login with **both** disabled fails validation: *"When phone login is enabled, either Firebase Authentication or Custom SMS Gateway OTP Based must be enabled."*

If you disable Firebase Authentication, configure [SMS Settings](/docs/admin/sms-settings) **first** — otherwise phone login stops working the moment you save.
:::

### Choosing between them

| | Firebase | Custom SMS gateway |
| --- | --- | --- |
| Setup | Already done if you followed [Firebase Settings](/docs/admin/firebase-settings) | A Twilio, MSG91, Fast2SMS or 2Factor account |
| Cost | Free allowance, then per-verification on the Blaze plan | Per-SMS at your provider's rate |
| Sender ID | Google's | Your own branded sender |
| Delivery in India | Sometimes unreliable | Usually better with a local provider |

:::tip High signup volume in India? Use a local gateway
MSG91, Fast2SMS, 2Factor and similar Indian providers generally deliver faster and cheaper than Firebase for Indian numbers, and let you use a branded sender ID.
:::

## Phone authentication mode

| Option | Customer experience |
| --- | --- |
| **Phone Auth OTP** | Enter number → receive OTP → signed in. No password. |
| **Phone Auth Password** | Enter number and a password |

:::tip OTP-only is the lower-friction choice
No password to forget and no reset flow to support. It is what most delivery apps use. Password mode makes sense if customers share a household number and you want a second factor.
:::

## Customers must now prove their phone or email

A customer's number or email is only saved once they have proved they own it.

| Sign-in method | What proves it |
| --- | --- |
| **Phone OTP** | The Firebase sign-in behind the code, or the code your own SMS gateway sent |
| **Google / Apple** | The sign-in token from Google or Apple, checked against the email in the request |
| **Email and password** | The verification email, as before |

Earlier versions trusted whatever number or email the app sent after the check happened on the device. The server now checks the proof itself, so knowing somebody's number is no longer enough to sign in as them.

### What this changes for you

| | |
| --- | --- |
| **Nothing to configure** | There is no new switch. What you already have — Firebase, or a custom SMS gateway, or SMTP — decides what can be verified. |
| **A customer changing their number or email in the app** | Verifies it first, with a code. Until they do, the new value is saved as a **contact** number or address only. |
| **A contact-only value** | Cannot be used to log in or to reset a password, and a contact-only email receives no store mail. |
| **Values saved before the update** | The one the account logs in with counts as verified. Any other saved number or address becomes contact-only until the customer verifies it. |

:::warning Verification needs a working OTP or SMTP setup
Phone verification needs **Firebase Authentication** or a **Custom SMS Gateway (OTP based)**; email verification needs [SMTP](/docs/admin/smtp-settings) that actually sends. With neither, the Verify buttons never appear in the app and new numbers and addresses are saved as contact details only.
:::

:::info Why an old customer may be asked to verify once
Someone who used to sign in by phone OTP to an account created with Google now verifies that number once from their profile. It is a one-off, and it is what stops anyone else claiming that number.
:::

## Two-factor authentication for the panel

**Panel Login Settings** protects the admin panel itself, not the shop. With it on, a correct password is no longer enough: the user must also enter a six-digit code — emailed to their own address, or shown in an authenticator app on their phone.

![Panel two-factor settings](/images/panel/login-panel-two-factor.png)

| Field | Meaning |
| --- | --- |
| **Two-Factor Authentication** | Master switch for panel logins |
| **Verification method** | **Email code** (default): a code is emailed at every login. **Authenticator app**: Google Authenticator, Microsoft Authenticator or a similar app. Each user sets it up at their next login, after an emailed code. |
| *(who can change this)* | The panel-login block is **super admin only**. Other roles see it, with a note saying so, but cannot change it. |
| **Also apply to branch panel users** | On by default. Turn it off to require the code from admins only, leaving branch users on a one-step login. |
| **Code validity (minutes)** | How long an emailed code stays usable. Between `1` and `60`; `10` when left empty. |

Switching the method back to **Email code** keeps users' authenticator apps stored but unused, so switching again later does not ask them to set it up again.

:::warning Delivery boys are always exempt
A rider's app is built against the one-step login and reads a reply with no access token as a failure. Riders are skipped whatever these switches say — turning 2FA on cannot lock your fleet out.
:::

### What the user sees

With **Email code**:

1. Email and password as usual.
2. The panel asks for a **6-digit code** instead of signing them in.
3. The code arrives by email from your SMTP server, worded by the `two_factor_code_admin` template.
4. Typing it correctly completes the login and issues the session.

With **Authenticator app**, the first login sets it up:

1. Email and password, then the **emailed code** — this proves the account before anything else.
2. **Set up your authenticator app**: scan the QR code with the app (or type the key), then enter the 6-digit code it shows.
3. **Save your backup codes**: 8 one-time codes, shown once. Each signs in once if the phone is lost. Tick **I have saved my backup codes** and continue.

Every later login asks for the code from the app. **Use a backup code** signs in with one of the backup codes instead. App codes are single use and allow 30 seconds of clock difference either way.

### Managing authenticator apps

| Where | What |
| --- | --- |
| **Account Settings** (own account) | **Replace authenticator app** (password plus a code from the new app), and **New backup codes** (the old ones stop working). Shows how many backup codes are left. |
| **System Users** | A super admin can **Reset authenticator app** for any user; they set it up again at their next login, after an emailed code |
| **Branches → Edit Branch** | Reset the branch owner's authenticator app |
| **Branch panel → Branch Users** | A branch owner resets their own branch users |

:::tip Locked-out super admin
If the super admin loses both the phone and the backup codes, run this on the server:

```bash
php artisan panel:reset-authenticator admin@example.com
```

The account then sets up the app again at its next login, after an emailed code.
:::

### Limits built into the challenge

| Limit | Value | Why |
| --- | --- | --- |
| Wrong codes allowed | **5** | The sixth wrong code burns the challenge — the password must be entered again |
| Emails per login attempt | **3**, the first included | A resend button cannot be used to flood an inbox |
| Wait between resends | **60 seconds** | Same reason |
| Requests per IP | **20 per minute** on verify and resend | Six digits is a small space; the counter alone is not enough |

Every code is single-use, and asking for a new one immediately kills the old one — a code glimpsed over someone's shoulder but never used cannot be revived by pressing resend. A resend also restarts the validity clock, so a late code never arrives already expired.

:::danger SMTP must work before you can turn this on
Saving with the switch on runs a live SMTP check first. If mail cannot be sent the page refuses to save: *"Two-factor could not be enabled because the login code cannot be emailed."* Configure [SMTP Mail Settings](/docs/admin/smtp-settings) and send a test mail first — this check is what stops you locking yourself out of your own panel.
:::

:::tip Leave yourself a way back in
Before enabling it, confirm the super admin account's email address is one you can actually read. Recovering from a wrong address means editing the `settings` table (`panel_two_factor`) directly in the database.
:::

## Password policy

Applies wherever customers set a password.

| Field | Meaning |
| --- | --- |
| **Min Length** | Shortest allowed password. Defaults to `5` if unset. |
| **Max Length** | Longest allowed. `0` means no limit. |
| **Require Uppercase** | At least one `A–Z` |
| **Require Lowercase** | At least one `a–z` |
| **Require Number** | At least one digit |
| **Require Special** | At least one symbol |

![Password policy settings](/images/panel/login-password-policy.png)

:::warning Changing the policy does not invalidate existing passwords
Customers who set a password under the old rules keep signing in with it. The new rules apply only to new passwords and resets. Tightening the policy does not force a reset.
:::

:::tip Length beats complexity
A 10-character minimum with no symbol requirement is both stronger and easier for customers than 6 characters with four character-class rules. Heavy complexity rules mostly generate password resets.
:::

## Mobile number length

Valid phone-number lengths are **not** set here — they come from the [country](/docs/admin/countries#phone-number-rules) record's min and max mobile length.

:::warning "Valid customers cannot log in"
When phone login rejects real numbers, the country's length range is nearly always the cause, not this page.
:::

## Social login prerequisites

| Method | Also requires |
| --- | --- |
| Google | OAuth client configured in the Firebase/Google console, with your domain authorised |
| Apple | Apple Developer account, Sign in with Apple capability, Service ID |
| Phone | Firebase phone auth enabled, **or** an SMS gateway configured |

Enabling a toggle here does not configure the provider — it only exposes the button.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Cannot save the page | Both phone and Google login disabled | Enable at least one |
| Cannot save with phone login on | Neither Firebase auth nor SMS gateway enabled | Enable one of them |
| OTP never arrives | Firebase quota exhausted, or gateway misconfigured | Check [Firebase](/docs/admin/firebase-settings) / [SMS Settings](/docs/admin/sms-settings) |
| Google button does nothing | Domain not in Firebase authorised domains | Add it under Authentication → Settings |
| Apple sign-in fails on iOS | Service ID or capability missing | Complete the Apple Developer setup |
| Real numbers rejected | Country min/max mobile length wrong | Fix it on the [country](/docs/admin/countries) |
| Customers cannot set a password | Policy too strict | Relax the requirements |
| Cannot enable panel 2FA | The SMTP check failed | Fix [SMTP Mail Settings](/docs/admin/smtp-settings), then save again |
| Authenticator codes are always refused | The phone's clock is wrong | Set the phone to automatic time; codes allow only 30 seconds of difference |
| A user lost their phone | — | Sign in with a backup code, or have an admin **Reset authenticator app** |
| Admin never gets the login code | Mail queued but not sent, or wrong address on the account | Check the cron is running ([Cron Jobs](/docs/admin/cron-jobs)) and the address on **System Users** |
| *"Resend limit reached. Please sign in again."* | Three codes already emailed for this attempt | Start the login over from the password screen |
| *"Too many incorrect codes. Please sign in again."* | Five wrong codes | Start over; nothing is locked permanently |
| Delivery boys asked for a code | Not possible — riders are exempt by design | Look elsewhere: an app build or token problem |

## Checklist

- [ ] At least one of phone or Google login enabled
- [ ] If phone login is on: Firebase auth **or** an SMS gateway configured
- [ ] Apple sign-in enabled if the iOS app offers other social logins
- [ ] Country mobile length range correct
- [ ] Password policy achievable
- [ ] Signed in successfully with every enabled method on a real device
- [ ] If panel 2FA is on: SMTP tested, and the super admin's email address is one you can read
