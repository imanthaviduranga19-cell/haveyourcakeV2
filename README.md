# HaveYourCake V5 — two design concepts

## Concept A (refined original)
The root folder is the refined ivory / burgundy / champagne-gold website. It retains the approved hero direction and includes Home, About, Events and a rebuilt Enquiry page. Pip and decorative flower icons have been removed.

## Enquiry page
Customers can now choose between:
- **Personalise a signature design:** select a pre-designed concept, then choose size, tiers, shape, colour direction and decorative details.
- **Create a custom structure:** send a separate bespoke brief with occasion, date, venue, size, tiers, shape, palette, floral/decorative direction and inspiration.

The three preset cards currently use sample stock imagery and concept names. Replace them with the client's actual pre-designed structures before launch.

## WhatsApp setup
Open `script.js` and replace `947XXXXXXXX` in `WHATSAPP_NUMBER` with the business WhatsApp number using digits only (country code included, no plus sign or spaces). Until this is configured, the form remains in preview mode and will not open a live WhatsApp chat. The forms do not store submissions.

## Concept B — maximalist experiment
Open `concept-b/index.html` locally, or after publishing use `/concept-b/`. This is a separate visual direction with its own CSS and JS. It does not overwrite Concept A. It uses bold editorial typography, warm coral, butter yellow and plum, oversized layouts and dramatic cake imagery.

## GitHub Pages
Upload the full contents of this folder to the existing repository, preserving the `concept-b` folder. Keep `index.html` at the repository root. Pages will publish both concepts.

- Concept A: `https://USERNAME.github.io/REPOSITORY/`
- Concept B: `https://USERNAME.github.io/REPOSITORY/concept-b/`

## Before client approval / launch
- Replace all stock images with approved client photography.
- Replace the sample preset names and images with the client's real pre-designed structures.
- Replace preview testimonials with genuine, approved testimonials or remove them.
- Configure the WhatsApp number.
- Confirm the final size options, available colours, decoration choices, and budget bands with the client.
- Test the site on mobile and desktop.
