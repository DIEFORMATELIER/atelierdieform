ATELIER DIE FORM — Version 3.3

Fix:
- Editorial image keeps its original aspect ratio (no stretching). Videos remain 16:9 with cover fit.

Editing without downtime:
1) Create a GitHub repo named 'atelierdieform' and upload this folder.
2) Netlify → Add new site → Import from Git → pick that repo.
3) Netlify → Identity → Enable; then Identity → Services → Enable Git Gateway.
4) Go to https://atelierdieform.com/admin → log in → add/edit products and banner.

Snipcart features:
- app.snipcart.com → Settings → Domains & URLs → add https://atelierdieform.com
- app.snipcart.com → Payments → connect Stripe (or another gateway)
- Then: Settings → Cart & Checkout → Customer Accounts (enable)
- Settings → Discounts (create codes)
- Settings → Products/Inventory → Enable preorders

Files of interest:
- /data/products.json (product list)
- /data/banner.json (image/video for homepage banner)
- /img/* (media uploaded via admin goes here)
