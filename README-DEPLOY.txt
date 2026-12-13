MAXI MALL BD — CLOUDFLARE CMS PACKAGE

WHAT'S INCLUDED
- public/: existing storefront + /admin.html, with unchanged visual assets/layout.
- worker.js: API, admin authentication, product/content/order endpoints.
- schema.sql: Cloudflare D1 tables.
- seed.sql: original catalogue import (21 products).
- wrangler.toml: static assets + D1 binding template.

IMPORTANT HONEST STATUS
This is a deploy-ready project package, NOT a live deployment. The live site is not changed by this ZIP. You must create the D1 database and deploy it in your Cloudflare account. A valid database_id is required; it cannot be guessed.

CLOUDFLARE DEPLOY
1. Unzip this package on your computer. Install Node.js and Wrangler: npm install -g wrangler
2. In Cloudflare Dashboard > Workers & Pages > D1 SQL Database, create database named maxi-mall-bd-db.
3. Your supplied D1 Database ID is already configured in wrangler.toml. Confirm the database name in Cloudflare is maxi-mall-bd-db and that this ID belongs to that database.
4. In this folder run: wrangler d1 execute maxi-mall-bd-db --remote --file=schema.sql
5. Import initial products once: wrangler d1 execute maxi-mall-bd-db --remote --file=seed.sql
6. Login to Cloudflare: wrangler login
7. Deploy: wrangler deploy
8. Open https://YOUR-WORKER-DOMAIN/admin.html. First visit: create a username and password (minimum 12 chars), then login.
9. Test /api/health. It should return ok:true and db:true. Submit a test order and confirm it appears in Admin > Orders.

ADMIN FEATURES
- Secure first-time admin setup, password hashing (PBKDF2), bearer sessions.
- Product add/edit/delete, visibility, ordering, image path, category, price and details.
- Order database, customer info, order items, totals and status management.
- Editable main homepage headline/subtitle, About/Contact headings and About text, logo path, delivery fees and primary theme color.
- Storefront order submission goes to D1; it no longer redirects to WhatsApp.

BINDING REQUIREMENTS
- D1 binding name MUST be exactly DB.
- Static Assets binding MUST be exactly ASSETS (configured in wrangler.toml).
- Do not add a KV binding named DB; this API expects D1.
- The static asset root is ./public. index.html must remain inside public/.

LIMITATIONS
The CMS currently exposes the primary content and store controls listed above, plus full product/order management. It does not yet provide a visual drag-and-drop editor for every individual section, arbitrary page builder, image upload manager, inventory variants, payment gateway, OTP, or courier integration. Images can be changed by entering a valid asset path/URL; upload the image into public/assets first. The existing visual design and original assets are retained.

BACKUP
Keep a copy of the original ZIP and export D1 regularly. Never share admin password or API session token.
