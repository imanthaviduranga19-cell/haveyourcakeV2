# HaveYourCake — V4 website preview

A responsive, static multi-page website concept for HaveYourCake.

## Pages
- `index.html` — Home page with approved hero direction, featured creations, brand story, process, testimonials preview and enquiry CTA.
- `about.html` — Brand story and creative values.
- `gallery.html` — Dedicated event journal with event stories and category filters.
- `enquiry.html` — Detailed custom cake structure enquiry form covering occasion, event date, size/tiers, dimensions, shape, colours, flowers/floral decorations, inspiration and budget.

## Preview locally
Open `index.html` in a browser. For a local server, use VS Code Live Server or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Publish with GitHub Pages
Upload all files in this folder to the root of the existing GitHub repository, replacing older files. Ensure `index.html` is at the repository root. GitHub Pages can publish the static site from `main` / root.

## Before client launch
- Replace all Unsplash sample photographs with the client's actual cake and event photographs.
- Replace the sample event descriptions and clearly marked preview testimonials with approved real content.
- Replace the placeholder WhatsApp number `94770000000` in `script.js` and any WhatsApp links with the business's official number (country code, digits only).
- Confirm the business contact details, logo, social links, pricing/budget options and form fields with the client.
- The enquiry form creates a pre-filled WhatsApp message; it does not save submissions to a database. A production form with storage/email notifications requires a backend or form service.

## Design notes
Ivory, burgundy and champagne gold remain the core palette. Red/gold are accent details. The cake mascot is a small custom inline SVG sticker; it can be removed or replaced with the client's own character/brand illustration.
