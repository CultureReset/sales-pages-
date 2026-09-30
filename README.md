# sales-pages-

A folder of static sales and sample-profile web pages for CyberCheck and Gulf Coast Radar.

## What it is

Sixteen plain HTML marketing pages plus a redirect `index.html`, with no build step and no server code. They pitch the products (a homepage hub, restaurant QR platform, booking platform, Trip Swipe, structured-data engine) and show example business profiles (restaurant, artist, fishing charter, photographer, rental, service). Prices and claims on the pages are marketing copy and were not verified.

## How it works

- `index.html` redirects with a meta refresh to `gulf-coastal-hub-homepage.html`.
- Pitch pages: `gulf-coastal-hub-homepage.html`, `cybercheck_clean_homepage 4.html`, `cybercheck_sales_page.html`, `restaurant-qr-platform-sales-page.html`, `cybercheck_restaurant_sales_page 2.html`, `booking-platform-cybercheck-gulf-coast-radar.html`, `gulf-coast-radar-trip-swipe-sales-page.html`, `structured-data-engine-cybercheck-gcr.html`.
- Sample profile pages: `restaurant-profile-`, `artist-profile-cybercheck-page`, `fishing-charter-profile-`, `photographer-profile-`, `rental-business-profile-` and `service-business-profile-gulf-coast-radar.html`.
- Eight pages (`cybercheck_sales_page`, `artist-profile-cybercheck-page`, `booking-platform-...`, `fishing-charter-...`, `photographer-...`, `rental-...`, `restaurant-profile-...`, `service-...`) carry the same inline script: a contact form that POSTs JSON (name, phone, email, business type, message, source) to `/api/gcr/lead-notify` on `https://cybercheck-api-database.vercel.app`. That route is defined in `gcr-api` (`routes/gcr.js`); I did not check whether the live host still serves it.
- Duplicates: `gulf-coast-radar-trip-swipe-sales-page 2.html` is byte-identical to the unnumbered file; `artist-profile-cybercheck-page 2.html` and `cybercheck_restaurant_sales_page 2.html` are near-copies of their siblings.
- Outbound links point at `gulfcoastalhub.com`, `gulfcoastradar.com`, `cybercheckinc.com` and `cybercheck-links.vercel.app/directory`.

## Run it

No install, no env vars. Open `index.html` in a browser or serve the folder with any static host, for example `npx serve .`. The lead forms only work while the remote API is reachable.

## Status

Asset dump: static sales and profile mockups with a working lead-form hook. They are useful as copy and design, not an app, and several files are duplicates.

## Where it fits

```mermaid
flowchart LR
  Prospect([Prospect]) --> Pages[sales-pages-: static HTML]
  Pages -->|POST /api/gcr/lead-notify| API[cybercheck-api-database.vercel.app]
  API --> GCR[gcr-api routes/gcr.js]
  Pages -.links.-> Sites[gulfcoastalhub.com, gulfcoastradar.com, cybercheckinc.com]
```

## Related repos

- Calls the API served from `gcr-api`; feeds nothing.
- Its Trip Swipe page describes the product built in `gcr-tripswipe`.
- Same static-marketing style as `ghost-os-fresh`.
