# Fern Lane Cafe

A one-page static site: hero with opening hours, menu grid and footer. No build step.

## Deploy on Vercel

1. In Vercel, choose **Add New > Project** and import this repository.
2. Set **Framework Preset** to **Other**. Leave the build command and output directory empty.
3. Click **Deploy**.

## Preview locally

    python3 -m http.server 8000

Then open http://localhost:8000.

## Before going live

The name, address, phone, hours, menu and prices are placeholders. Edit them in `index.html`.
If the hours change, also update the `var h=` line in the script at the bottom, which drives the "Open now" label (Singapore time).
