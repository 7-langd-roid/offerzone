# OfferZone – CPA Offer Discovery Landing Page

A responsive React + TypeScript + Vite landing page using Tailwind CSS, Framer Motion, and Lucide icons.

## Run locally

1. Install Node.js (18+ recommended).
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL shown by Vite.
5. Run `npm run build` to create a production build in `dist/`.

## Configure the CPA destination

Edit `CPA_TRACKING_URL` near the top of `src/App.tsx`. All primary CTA links use this centralized value. The current value is the tracking URL supplied in the project brief.

## Before publishing

- Replace the placeholder contact email (`contact@example.com`) with a monitored address.
- Publish real Privacy Policy and Terms pages; footer paths are placeholders.
- Verify the CPA destination, offer description, country/device eligibility, and network rules.
- Confirm that the tracking provider permits this pre-landing page and traffic sources.
- Replace illustrative category cards or hide categories that do not correspond to live offers.
- Add a cookie consent mechanism if required for your jurisdictions and analytics/ad technologies.

Images are loaded from Unsplash URLs and require an internet connection. No reviews, earnings claims, fake statistics, or guaranteed outcomes are included.
