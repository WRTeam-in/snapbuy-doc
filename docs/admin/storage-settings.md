---
id: storage-settings
title: Storage
sidebar_position: 51
---

# Storage

Menu path: **Settings → Advanced → Storage** · **Super admin only**

Decides where uploaded images and files live: in this server's storage folder, or in a cloud bucket — Amazon S3, Cloudflare R2 or any S3-compatible service.

![Storage settings](/images/panel/storage-settings.png)

The two cards at the top say where files are **In use** right now. A fresh install uses **This server**.

:::info Moving to a bucket is three steps, in this order
**Save the details → copy the files → switch.** Saving changes nothing by itself; the switch is the moment customers start loading images from the new place. Doing it in this order is what keeps every stored path — `products/rice.webp` — resolving the same before and after.
:::

:::danger Only a super admin can open this page
Whoever points uploads at a bucket receives every file the store saves from then on. The permission cannot be granted to a role.
:::

## When to move to a bucket

| Reason | |
| --- | --- |
| **Disk space** | Product images outgrow a small VPS long before the database does |
| **Speed** | A bucket behind a CDN serves images from near the customer |
| **More than one server** | Two app servers cannot share a local storage folder |
| **Backups and rebuilds** | Reinstalling the panel no longer risks the images |

Staying on the server is perfectly fine for a single-server store. Nothing in SnapBuy needs a bucket.

## Step 1 — Cloud details

Create a bucket and an access key at your provider first. The panel shows a hint for the provider you pick, with a link to that provider's own guide.

### The providers

| Provider | Endpoint | Region example | File access it needs |
| --- | --- | --- | --- |
| **Cloudflare R2** (recommended) | You type it — shown on the bucket's settings page | `auto` | Bucket is public |
| **Amazon S3** | Filled in automatically | `ap-south-1` | Bucket is public |
| **DigitalOcean Spaces** | Filled in from the region | `blr1` | Make each file public |
| **Wasabi** | Filled in from the region | `ap-southeast-1` | Bucket is public |
| **Backblaze B2** | Filled in from the region | `us-west-004` | Bucket is public |
| **Akamai (Linode) Object Storage** | Filled in from the region | `in-maa-1` | Make each file public |
| **Vultr Object Storage** | Filled in from the region | `blr1` | Make each file public |
| **MinIO (self-hosted)** | You type your server's address | `us-east-1` | Bucket is public |
| **Other S3-compatible** | You type it | `us-east-1` | Whichever your service needs |

:::tip R2 is the recommendation because downloads are free
Most providers bill you for every image a shopper loads. Cloudflare R2 charges for storage and operations but not for egress, which for an image-heavy shop is usually the bigger bill.
:::

### The fields

| Field | Required | What it is |
| --- | --- | --- |
| **Access key** | Yes | The key id from your provider |
| **Secret Key** | Yes | Its secret. Stored encrypted and never shown again — the box reads **Saved. Leave empty to keep it.** when one is stored. |
| **Bucket name** | Yes | The bucket you created. Letters, numbers, dots, dashes and underscores. |
| **Region** | Yes | The bucket's region code. `auto` for R2. |
| **Endpoint** | For R2, MinIO and Other | The S3 API address. Left empty for the rest, the provider's own endpoint for your region is used. |
| **Public link** | For R2 and Other | The address shoppers' browsers and the apps load images from. Leave empty where the panel can work it out, or enter your **CDN or custom domain** for faster loading. |
| **Folder** | No | Keeps the store's files inside one folder of the bucket, so the bucket can hold other things too |
| **File access** | Yes | **Bucket is public** sends no per-file permission — you make the bucket public at the provider (Amazon S3, R2, B2, MinIO). **Make each file public** marks every upload readable (DigitalOcean Spaces, Akamai, Vultr). |
| **Use path-style addresses** | No | Puts the bucket name in the path instead of the host name. On for MinIO and some others; the preset sets it for you. |

Under the fields, **Images will load from:** shows a real example URL built from what you have typed. If that address is not what you would paste into a browser to open an image, the public link is wrong.

:::warning The public link is the one field a test cannot guess for you
Everything else is checked against the API. The public link is what customers' phones use, and a bucket that is private, or a link pointing at the API endpoint instead of the public domain, fails only at step 3 of the test — which is exactly why the test has that step.
:::

### Test connection

**Test connection** runs four checks and reports each one on its own:

| Step | Proves |
| --- | --- |
| **Upload** | The key, secret, bucket and endpoint are right, and the key may write |
| **Read** | The file comes back exactly as it went up |
| **Public** | The file opens from its public link, the way a shopper's browser will open it |
| **Delete** | The panel can remove files it replaces |

The test writes a tiny file into `.snapbuy-connection-test/` and deletes it again. It works on the values **in the form**, so you can test before saving.

## Step 2 — Copy the existing files

![Copy and switch](/images/panel/storage-settings-copy.png)

**Start copy** walks every uploaded image and file from this server into the bucket. It shows how many were **Copied**, were **Already there** and **Failed**, with the failed paths behind a toggle.

| | |
| --- | --- |
| **Safe to run again** | A file the target already holds at the same size is skipped, so a second run only picks up what is missing |
| **Can be stopped** | **Stop** halts it; starting again continues from where it stopped |
| **Survives a closed tab** | Progress is kept on the server, not in the browser |

:::tip A big store is faster from the command line
The page copies in short bursts driven by your browser. For tens of thousands of files, run it on the server instead and leave the page alone:

```bash
php artisan storage:copy to-cloud
# and, to come back
php artisan storage:copy to-server
```

It does exactly the same work and prints a progress bar — no queue worker needed.
:::

## Step 3 — Switch

**Switch to cloud storage** is the moment it goes live: new uploads go to the bucket and every image on the site and in the apps loads from it. The files on this server are left where they are, untouched.

The panel reloads itself afterwards, because links already on screen were built for the old place.

| Before it lets you switch | |
| --- | --- |
| The details must pass the connection test | Run automatically at the switch, not just when you press Test |
| The copy must have finished without failures | Otherwise you get **Files not copied yet** and must confirm **Switch anyway** |

:::danger "Switch anyway" means old images stop loading
Switching without copying is offered because a brand-new store has nothing to copy. On a store with products, every image that was never copied is a broken picture in the apps and on the website the moment you switch. Copy first, and check the failed count is zero.
:::

### Switching back

The same three steps in reverse: **Copy files back to this server** — which also brings down everything uploaded while the bucket was live — then **Switch back to this server**. The bucket is left as it is.

:::warning You cannot edit the bucket or the public link while cloud storage is in use
The page says **Cloud storage is in use. To change the bucket or link, switch back to this server first** and locks the form. Changing where a live store reads from, without a copy, would break every image already saved. Changing only the key or secret of the same bucket is allowed.
:::

## What does not move

| | |
| --- | --- |
| **Rider ID documents and other private files** | Always stay on this server. They must never sit in a bucket whose objects open from a link. |
| **Database backups and logs** | Server only — see [System Logs](/docs/admin/system-logs) |
| **Storage cleanup** | Works on this server's folder only. While cloud storage is in use it says so and does nothing. |

Uploads are sent with a one-month cache header, so browsers and your CDN keep images without asking again.

## Permissions

Super admin only — it is not a permission you can give a role. Every save and every switch is written to [Activity Logs](/docs/admin/activity-logs) with the provider, the bucket and the direction.

:::danger The secret key is encrypted with `APP_KEY`
Change `APP_KEY` and the stored secret can no longer be decrypted, so the panel reads "no credentials" and uploads fall back to this server. Never regenerate it on a live installation — the same applies to payment, SMS and AI keys. See [Environment Configuration](/docs/installation/environment-configuration).
:::

## Troubleshooting

| Message | Cause | Fix |
| --- | --- | --- |
| **Fill in the access key, secret key, bucket, region, endpoint and public link** | A required field is empty for this provider | Check the stars on the form; R2, MinIO and Other need an endpoint and a public link |
| Test fails at **Upload** | Wrong key or secret, wrong endpoint or region, bucket does not exist, or the key cannot write | Re-copy the key from the provider; check the bucket name spelling |
| Test fails at **Read** | The key may write but not read | Give the key read, write and delete on that bucket |
| Test fails at **Public** | The bucket is not public, or the public link is wrong | Make the bucket public (or switch File access to **Make each file public**), and paste the address you can open an image from |
| Test fails at **Delete** | The key has no delete permission | Add it — the panel deletes files it replaces |
| **Cloud storage is in use. Switch back to this server first** | You tried to change the bucket, folder, endpoint or public link while live | Switch back, change it, test, copy, switch again |
| **A copy is running** | Another tab or the artisan command is copying | Wait for it, or press **Stop** |
| **Copy the files first, or confirm switching without copying** | Switching before a clean copy | Run the copy; only use **Switch anyway** on an empty store |
| Images broken right after switching | Files were not copied, or the public link is not the one the test passed with | Switch back to this server, copy, test, switch again |
| Everything fell back to the server after a migration | `APP_KEY` changed, so the secret no longer decrypts | Enter the secret key again |
| Storage cleanup says it is unavailable | Cloud storage is in use | Expected — cleanup only scans the server folder |

## Checklist

- [ ] Bucket created, and an access key with read, write and delete on it
- [ ] Bucket made public, or **File access** set to **Make each file public** for providers that need it
- [ ] Details saved and **Test connection** green on all four steps
- [ ] Public link opens an image in a browser — a CDN or custom domain if you have one
- [ ] Copy run to the end, **Failed: 0**
- [ ] Switched, then the storefront and apps checked for images
- [ ] `APP_KEY` left alone
