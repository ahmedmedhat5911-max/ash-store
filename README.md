# ASH — Luxury Streetwear

Independent React + Vite storefront connected to the separate Supabase project `fxbvhrfnwrmzuzknjoiq`.

## Local setup
1. Copy `.env.example` to `.env`.
2. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` from Supabase project settings.
3. Run `npm install`, then `npm run dev`.
4. Run `npm run build` before deployment.

## Current functionality
- Product and category listing, search and category filtering.
- Cart preview and WhatsApp order handoff.
- Email/password sign-in.
- Staff product create/edit/delete and image upload.
- Seed catalog of 15 draft products and 180 color/size variants in Supabase.

## Launch requirements
- Create the first owner user in Supabase Auth and promote its profile to `owner` using a trusted SQL session.
- Configure production environment variables in hosting.
- Add secure order creation, variant selection/stock handling, and payment integration before treating checkout as live. This starter does not yet process orders or payments.
