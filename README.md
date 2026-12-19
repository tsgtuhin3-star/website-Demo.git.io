# Tuhin Enterprise storefront demo

A static storefront interface built with HTML, CSS, and browser JavaScript. It has no application server, database, admin API, or payment processing.

## Open the storefront

Open `index.html` in a browser or publish the project files to any static web host. No Node.js installation or build step is required.

The catalog, product filters, cart, wishlist, profile preview, and sample checkout are handled in the browser. The profile, cart, wishlist, and sample orders use that browser's local storage, so they are not shared between visitors or devices. Checkout does not send customer details, process payments, or arrange delivery.

Product photos are looked up on Wikimedia Commons when they are needed. Exact brand/model matches are preferred and link to their source and attribution. If an exact match is unavailable, the storefront may show a freely licensed photo of the same brand and product type, or a category-level representative photo for mobiles, laptops, audio and wearables, fashion, and beauty; these are visibly labeled because the pictured model may differ. Photo lookup requires an internet connection. Product prices, ratings, reviews, and catalog specifications remain sample storefront data.

## Project files

- `index.html` — storefront markup
- `style.css` — storefront styles and animations
- `app.js` — catalog interactions and browser-only demo behavior
- `dist/app.dev.js` — legacy frontend bundle, not loaded by `index.html`
