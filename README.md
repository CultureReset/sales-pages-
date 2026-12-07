# sales-pages-

**What it is:** static HTML sales and example profile pages for the "Gulf Coastal Hub" pitch of 2026-05-01, covering Gulf Coast Radar, Trip Swipe and CyberCheck. **What it does:** the pages are marketing mock-ups. `index.html` redirects to the hub homepage. The example profile pages have a contact or lead form that POSTs to `https://cybercheck-api-database.vercel.app/api/gcr/lead-notify`. **Status:** static snapshot. The pages were added in a single commit on 2026-05-01, and only README commits came after that. Per the earlier README, it is the same set of pages as [`live-sales-pages-`](https://github.com/CultureReset/live-sales-pages-). Nothing is deployed from here.

## Where it fits

These are the sales materials for the owner surfaces of A NEXT GENT:

- **CyberCheck**, the business side: "One QR Code. Your Whole Business." Includes a restaurant QR platform, a booking platform and a "structured data engine".
- **Gulf Coast Radar + Trip Swipe**, the public visitor guide.

Example business profiles show what a listing looks like for each industry. They contain no product logic beyond the lead form.

## How it works

1. Open `index.html`. A `meta refresh` sends you to `gulf-coastal-hub-homepage.html`.
2. Each page is self-contained HTML with inline CSS and JS.
3. Eight pages send their form to `https://cybercheck-api-database.vercel.app/api/gcr/lead-notify`. Seven of them hold the host in a `const API`: the six current profile pages (artist, fishing charter, rental business, photographer, restaurant, service business) and the booking-platform page. `cybercheck_sales_page.html` calls the full URL directly. Nothing else calls a backend.

## What's inside

| File | What it is |
|---|---|
| `index.html` | Redirect to the hub homepage. |
| `gulf-coastal-hub-homepage.html` | "Gulf Coastal Hub" homepage: GCR + Trip Swipe + CyberCheck ("Find the coast."). |
| `cybercheck_clean_homepage 4.html` | CyberCheck homepage ("One QR Code. Your Whole Business. All in One Place."). |
| `cybercheck_sales_page.html` | General CyberCheck sales page ("One smart page."), with a lead form. |
| `restaurant-qr-platform-sales-page.html` | CyberCheck for Restaurants (QR platform). |
| `cybercheck_restaurant_sales_page 2.html` | Earlier draft of the restaurant sales page. |
| `booking-platform-cybercheck-gulf-coast-radar.html` | Booking platform sales page, with a lead form. |
| `structured-data-engine-cybercheck-gcr.html` | "The structured data engine behind" CyberCheck/GCR. |
| `gulf-coast-radar-trip-swipe-sales-page.html` | GCR + Trip Swipe sales page ("Find It."). |
| `gulf-coast-radar-trip-swipe-sales-page 2.html` | Byte-for-byte copy of the file above. |
| `restaurant-profile-gulf-coast-radar.html`, `fishing-charter-profile-…`, `rental-business-profile-…`, `photographer-profile-…`, `service-business-profile-…` | Example GCR business profiles by industry, each with a lead form. |
| `artist-profile-cybercheck-page.html`, `artist-profile-cybercheck-page 2.html` | Artist profile, current version with a lead form plus an earlier draft. |
| `README.md` | This file. |

## Run / deploy

Open `index.html` in a browser, or serve the folder with any static host. No build step and no config are needed. The lead forms only work if `cybercheck-api-database.vercel.app` is up.

## Last month

- 2026-11-11: two README commits. The first created a file with a broken name, `{"message":"Not…` (an API error response saved as the file name). The second renamed it to `README.md`.
- Not merged: branch `claude/repo-code-analysis-y4n1k7` (2026-09-30), a README rewrite.

## Gaps and risks

- **Duplicates.** The ` 2.html` files are drafts or copies, and the Trip Swipe one is identical to its twin. The earlier README says the whole set is duplicated in `live-sales-pages-`.
- **Placeholder content.** Profile pages use example copy, such as "Artist Name".
- **Hard-coded API host.** The lead-form endpoint is hard-coded, and `cybercheck-api-database` is a different API from `gcr-api-clean`. Check that it still exists before using these pages.
- **No secrets found.**
