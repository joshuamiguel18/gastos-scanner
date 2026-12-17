# Gastos Scanner

A free grocery spending tracker for iPhone and Android. You photograph a shelf price tag, the app reads the price and the product, you choose how many you're buying, and the amount is added to your running total (your *gastos*).

It needs no account, no API key and no server. The text reader runs on the phone, and your data is saved on the phone.

## Features

- **Scan price tags.** It reads the price from a photo of a shelf tag. It prefers the big printed price, ignores barcodes, sizes and "per 100g" prices, and detects items sold per kilo.
- **Product detection.** It reads the product name from the tag and matches it to products you've bought before. If it can't tell what the product is, it asks for a photo of the product name, or you can type it.
- **Quantity step.** Use the + and − buttons, or enter kilos for items sold by weight. The subtotal updates as you go, and it shows what you paid last time.
- **Today's list.** Shows a running total styled as a price tag, an optional budget meter, a receipt-style list with photos, quick quantity buttons, and undo after removing an item.
- **History.** Finished trips are grouped by month, with a 6-month spending chart. You can open any trip, buy it all again, or copy the list.
- **Products.** Lists everything you've bought, with search, the last price you paid, and a ▲/▼ marker when a price changes.
- **Backup.** Download or share a backup file, and restore it on any phone.
- **Installable and offline.** Add it to your Home Screen, and it works without internet after the first visit.

## Install on your phone

Host it with GitHub Pages: **Settings → Pages → Deploy from branch → `main` / root**. Then open the Pages URL on your phone:

- **Android (Chrome):** tap **⋮**, then **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** tap **Share**, then **Add to Home Screen**.

The first scan downloads the text reader (about 7 MB, one time only). After that, scanning works offline.

## How it works

| Part | How |
|---|---|
| Reading photos | [Tesseract.js](https://github.com/naptha/tesseract.js) 5.1.1, bundled in `vendor/`. Each photo is read twice (a black-and-white pass and a high-contrast grey pass), and the best price and name are kept. |
| Saving | IndexedDB on the device (with `localStorage` as a fallback), plus JSON backup and restore. |
| Offline | `sw.js` caches the app and the reader files. |

Files:

```
index.html             the whole app (HTML, CSS, JS)
manifest.webmanifest   app name, icons, colours
sw.js                  offline cache
icons/                 app icons
vendor/                Tesseract.js, its WebAssembly core and English language data
```

## Tips for better scans

- Hold the phone straight-on to the tag, close enough that the tag fills most of the photo.
- Avoid glare from shelf lights. Tilt the phone a little if the price is shiny.
- If a reading is wrong, just fix the number. The app remembers the product and its price for next time.

## Data model (backup file)

```json
{ "app": "gastos", "version": 1,
  "trips": [{ "id", "name", "created", "finished", "budget", "done" }],
  "items": [{ "id", "trip", "name", "price", "qty", "perKg", "ts", "thumb" }] }
```

`thumb` is a 112px JPEG data URL.

## Licence

The app code is yours to use. Tesseract.js is Apache-2.0 licensed (see `vendor/TESSERACT-LICENSE.md`).
