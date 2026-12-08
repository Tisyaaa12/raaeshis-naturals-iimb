# Raaeshi's Naturals website

A student project: a static website for Raaeshi's Naturals (Ashok Vihar, Delhi). Plain HTML, CSS and JavaScript, no build step.

## Features

- Product grid with search, sorting, category filters and favourites (the heart on each card)
- Basket that turns into an enquiry email
- Millet cooker: water amount and timings for each millet
- Diet planner chat: a week of meal ideas built from the products, with safety stops
- Light and dark theme (follows your device, with a toggle)

## Run it

Open `index.html` in a browser. Keep the `images` folder next to it.

## Host it on GitHub Pages

1. Create a public repository and upload everything in this folder (`index.html`, `README.md`, `images/`).
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Notes on the data

- Prices come from the official shop (raaeshinaturals.com), checked on 8 December 2026. They change, so the site says to confirm price, pack size and stock before ordering. Products with no shop listing show "Price on enquiry".
- **Pack sizes:** where the shop lists a size, the site uses the shop's price and size together. Seeds are the main mismatch: the shop lists chia 250g, flax 275g, garden cress 300g, alfalfa 300g, basil 250g and pumpkin 250g, but the product photos show 100g packs. Check this with the shop and edit the `info` object in `index.html` if needed. Granola, tea, pancake mix and barley flour sizes are the ones printed on the packs, because the shop listing gave none.
- The diet planner gives meal ideas only. It refuses under-18s, anyone with a medical condition, medicine, pregnancy, breastfeeding or eating-disorder history, and any allergy it can't filter, and sends them to the shop's dietitians. It is not medical advice.

## Editing

All product data is in the `data` and `info` objects near the top of the script in `index.html`. Each product is `key: [price, pack size, description]`, and the image is `images/KEY.webp`.
