GearNest Storefront & Password-Protected Admin
==============================================

1. Files Included:
   - public/index.html     -> Customer Shop (Products, Cart, Address Checkout, Razorpay UPI/Card only, No COD, 5-6 days estimated delivery confirmation)
   - public/admin.html     -> Admin Panel (Dashboard, Add/Edit Products & Photos, Order Details, Customers, Razorpay Settings)
   - public/store-data.js  -> Shared catalog, orders, and cart store
   - netlify/edge-functions/protect-admin.js -> Password protection for /admin and /admin.html
   - netlify.toml          -> Netlify publish & edge function routing

2. Deploying on Netlify (Browser Drag & Drop - No Terminal Required):
   - Go to Netlify -> Site configuration -> Environment variables
   - Add GEARNEST_ADMIN_PASSWORD = <your chosen password>
   - Add GEARNEST_SESSION_SECRET = <any random 32+ character secret>
   - Go to Deploys -> drag and drop this extracted folder onto Netlify.

3. Connecting Live Razorpay Payments:
   - Log into /admin.html -> open "Razorpay & Store Settings"
   - Paste your Razorpay Key ID (rzp_test_... or rzp_live_...) and click Save Settings.

4. Razorpay backend integration (Netlify Functions):
   - In Netlify Site configuration -> Environment variables, add RAZORPAY_KEY_ID and RAZORPAY_KEY_SECRET (Test keys first).
   - Functions are in netlify/functions/create-order.js and verify-payment.js.
   - Deploy the entire GearNest_Website folder, preserving its structure. Do not upload only the public folder.
   - Test using Razorpay Test Mode. Never place RAZORPAY_KEY_SECRET in public frontend files.
   - Customer orders still use browser local storage; this prototype does not provide cross-device order syncing or webhook-based reconciliation.
