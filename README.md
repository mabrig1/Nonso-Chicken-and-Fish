# Nonso Chicken and Fish

Online shop for **Udochukwu Nonso Chicken and Fish Colony**, the frozen chicken and fish cold room on Slaughter Road, directly opposite the meat stalls at Ogige Market, Nsukka, Enugu State.

WhatsApp orders: **0703 598 9700**

> Prices, delivery areas and delivery fees in this version are placeholders until the shop confirms them.

## Features

- **Product catalogue**: chicken, turkey and fish, sold by the kilo or by the carton, with category filters, search and sorting. Each size can show its own photo (tray for 1 kg, bag or box for cartons).
- **Cart and checkout**: quantities, a free-delivery progress bar (over ₦100,000), Nsukka delivery areas with fees, or free pick-up at the cold room. Customers choose a two-hour delivery or pick-up slot and pay on delivery (transfer or POS) or by transfer before dispatch.
- **WhatsApp ordering**: the order confirmation has a "Send on WhatsApp" button that sends the full order to the shop. A floating WhatsApp button appears on every screen.
- **Meet the CEO**: Don Williams Onyeka.
- **Find us**: step-by-step directions inside Ogige Market, a sketch of Slaughter Road, a simplified area map and an "Open in Google Maps" link.
- **Proof of delivery** (`#delivery`, linked from the footer): riders enter the order number, take a photo with the phone camera (stamped with the order number and time), collect the customer's signature on screen, and save. Records list with photo, status, rider and time; each can be sent to the shop on WhatsApp.

## Structure

```
index.html   markup and styles
app.js       all shop logic and data (products, zones, WhatsApp, proof of delivery)
fonts/       Archivo font files, self-hosted
img/         product, hero and CEO photos (JPEG, resized for mobile data)
README.md
```

## Live test copy

https://apptest.mabrigkorie.org/Nonso/ (served from the `public/Nonso/` folder of the APPTEST repo on Cloudflare).

## Running it

It is a static site with no build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

### Deploying to Vercel

Import this repository in Vercel with the **Other** framework preset, no build command, and the root directory as output. Every push to `main` redeploys.

## Editing shop details

All shop data sits near the top of `app.js`:

| Setting | What it controls |
|---|---|
| `SHOP` | Shop name, WhatsApp number (international format, `2347035989700`), free-delivery threshold, same-day cut-off hour |
| `CATS` | Product categories shown as filter chips |
| `PRODUCTS` | Each product: name, category, description, sizes as `[label, price, optional photo]`, popularity, optional tag and default photo |
| `ZONES` | Delivery areas and fees; the first entry is free pick-up at the cold room |
| `SLOTS` | Delivery time windows |

## Proof of delivery storage

Saving delivery records uses the Claude artifact runtime (`claude.use("db")`, `"assets"` and `"user"`), so records are stored only when the page runs as a Claude artifact and the rider has Contributor access. On any other host, such as Vercel or a local file, the screen works in fallback mode: the rider takes the photo and signature, then sends the proof summary to the shop on WhatsApp.

A standalone backend (for example Next.js API routes with MongoDB and image storage, plus rider logins by phone number) is the planned next step for saving proofs outside Claude.
