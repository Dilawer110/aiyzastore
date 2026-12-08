# Aiyza Fashion Boutique

Mobile-first boutique storefront with a local product catalog, shopping bag and checkout UI, plus a Supabase Edge Function for server-priced orders, private receipt uploads and passcode-guarded order review.

## Supabase connection

This project is connected to Supabase project `bobelsxocunmmxibfxsb`. The SQL schema, 12 catalog rows and private receipt bucket were applied. The `aiyza-store` Edge Function is deployed with JWT verification disabled for public checkout; it relies on Supabase’s default server-side `SUPABASE_SERVICE_ROLE_KEY` and the custom `AIYZA_ADMIN_PASSCODE` secret. The function endpoint is already set in `config.js`.

The Edge Function’s admin passcode is stored as an encrypted Supabase secret and is not included in the storefront bundle. Never add service role keys or admin passcodes to the storefront files. The dashboard is at `/admin`.

## Image map

- `assets/hero-desktop.jpg` is the 2400×1350 desktop hero crop; `assets/hero-mobile.jpg` is the 1200×1500 mobile crop. The page switches sources at 640 px.
- `assets/products/01.jpg` through `12.jpg` are the 1600×2133 product catalog images. The same product file is reused in the product card, detail dialog, bag and checkout thumbnails.
- `assets/categories/01.jpg` through `12.jpg` are the 1600×1200 category crop variants. The homepage category tiles currently use 02, 03, 09 and 05, respectively.
- `assets/story-desktop.jpg` (2000×1200) and `assets/story-mobile.jpg` (1200×1500) supply the Our Story section; the page switches sources at 640 px.
- The footer has no photo slot; it uses the text wordmark and contact information.

## Before launch

1. Replace the three “Details coming soon” wallet values in `index.html` with verified account details.
2. Update sample prices in `app.js` and the matching product rows in `supabase/migrations/001_store.sql` as needed.
3. Host this directory on a static HTTPS host. Configure the host to serve `index.html` for `/admin` (SPA fallback/rewrite).

Orders store their item names, selected size, quantity, server-derived unit prices, total, customer details and status in Supabase. Online-transfer receipts are stored in the private `aiyza-receipts` bucket; admin receipt links are signed for five minutes. The function has no payment gateway, automatic verification, or notifications. “Approve” and “Reject” are manual status changes. Cash on Delivery orders have no receipt field requirement.

The product photos and product names are based on the supplied filenames. All 12 supplied products are ladies’ unstitched occasionwear. Gents’ clothes, fancy shoes and home gadgets remain ready as collection filters but have no catalog items yet. Prices are editable sample values. The Supabase account details are deliberately placeholders until the boutique provides verified wallet numbers.
