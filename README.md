# DTG Upload & Print Website Starter

A Next.js starter site for a custom DTG apparel business. Customers can upload artwork, preview it on a shirt, select size/color/quantity, and start checkout. Backend routes are prepared for Stripe and Printful/Printify fulfillment.

## Run locally

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

## Connect payments

1. Create a Stripe account.
2. Add your test secret key to `.env.local`.
3. In `app/api/checkout/route.ts`, replace demo price data with your real product pricing.

## Connect DTG fulfillment

The app includes `app/api/fulfillment/route.ts` with safe placeholder payloads for Printful and Printify. Final production requires your exact product variant IDs, print placement coordinates, shipping method, and provider settings.

Recommended launch path:
- Start with Printful for stronger API + predictable quality.
- Add Printify later if you want lower-cost provider routing.
- Move in-house DTG later once you have consistent order volume.

## Production notes

For real orders, add:
- Cloud image storage such as S3 or Cloudflare R2.
- Artwork quality rules: minimum pixels, transparent PNG recommendation, safe print area.
- Webhook from Stripe: only create fulfillment order after successful payment.
- Customer order database: Postgres/Supabase.
- Admin dashboard for reprints, cancellations, support, and tracking.
