# MarketHub

A responsive single-file local classifieds and marketplace UI prototype.

## Run locally

Open `index.html` in any modern browser. The application uses Tailwind CSS via CDN and Google Fonts, so an internet connection is required for those external assets.

## Included views

- Marketplace homepage and featured listings
- Electronics category and browsing filters
- MacBook Pro listing details
- Post-an-ad form with browser-side validation and local draft storage

All views are contained in `index.html`; no separate HTML routes are required. Listing submissions are saved only in the current browser until a backend is connected.

## Deployment

The repository root `index.html` is the entry point for static hosting such as Vercel.
