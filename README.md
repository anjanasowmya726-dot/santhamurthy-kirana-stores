# Santhamurthy Kirana Stores

A colourful, mobile-friendly website for **Santhamurthy Kirana Stores**, a general grocery store in Surya Narayana Puram, Bhimavaram 2. Customers can browse groceries, search for products, build a basket and send their order to the shop on WhatsApp.

## Features

- Colourful, responsive design that works on phones, tablets and computers
- Light and dark mode support
- Product categories: rice and grains, dals and pulses, oils and spices, shampoo and soaps, home care, snacks and biscuits, dry fruits, tea, coffee and drinks, packaged food
- Search bar in the header and in the products section
- Basket with item totals
- "Send order on WhatsApp" button that sends the full basket list to the shop
- Offers, "why shop with us" and contact sections

## Project structure

```
santhamurthy-kirana-stores/
├── index.html   (the whole website: HTML, CSS and JavaScript)
└── README.md
```

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in any web browser.

No installation or build step is needed.

## Deploy with GitHub Pages

1. Go to **Settings > Pages** in this repository.
2. Under **Source**, choose the `main` branch and the `/ (root)` folder.
3. Save. The site will be live at `https://<your-username>.github.io/santhamurthy-kirana-stores/`.

## Customise

All shop details are inside `index.html`:

| What to change | Where to look |
| --- | --- |
| WhatsApp number | `var PHONE` near the top of the `<script>` section (country code, no spaces) |
| Product names and prices | The `ITEMS` list in the `<script>` section |
| Categories and colours | The `CATS` list in the `<script>` section |
| Address, timings, phone | The "Visit or call us" section |
| Weekly offers | The section with `id="offers"` |

Product prices in this project are sample prices. Update them to match the shop's current rates.

## Contact

**Santhamurthy Kirana Stores**
Surya Narayana Puram, Bhimavaram 2
Phone: 91107 11217

## Licence

All rights reserved by Santhamurthy Kirana Stores.

