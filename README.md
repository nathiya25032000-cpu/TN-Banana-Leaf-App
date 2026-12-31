# TN Banana Leaf Sales — updated prototype

## Included
- Shared server-assigned order numbers, delivery slots (6–9 AM, 9 AM–noon, noon–3 PM, 3–6 PM, 6–9 PM).
- English, Tamil and Hindi form labels; admin and invoice remain English.
- Quantity presets and manual entry; 5 free leaves per 50 purchased, including bundles (admin defines leaves per bundle).
- Razorpay checkout integration with server-side signature and captured-payment verification; webhook support.
- Paid order confirmation and bonus summary, WhatsApp invoice sharing, one-hour cancellation request, admin-initiated refund.
- Shared admin dashboard, stock and price settings, CSV export. Data stored on the server in a JSON file.

## Run locally
Requires Node.js 20 or later. In this folder run `node server.js`. Open http://localhost:3000 . For actual payments, configure the environment variables below before starting. No npm dependencies.

```
ADMIN_TOKEN=replace-with-a-long-random-secret-at-least-24-characters
RAZORPAY_KEY_ID=your_key_id
RAZORPAY_KEY_SECRET=your_key_secret
RAZORPAY_WEBHOOK_SECRET=your_webhook_secret
DATA_FILE=/persistent-volume/data.json
PORT=3000
```

Set these as environment variables in your hosting provider (or export them in your shell). Never put secrets in the HTML or share them. Use Razorpay test credentials first. Configure Razorpay webhook URL `https://YOUR-DOMAIN/api/webhook` for `payment.captured`, using the same webhook secret. Enable automatic capture in the gateway. A successful payment is confirmed only after capture; use Check status if verification is pending. Gateway setup and merchant approval are required.

## Multiple devices and cloud
Deploy the Node server to a single-instance HTTPS host with a persistent disk. Set DATA_FILE to a path on that disk, configure secrets, and open the same HTTPS URL on every device. The app does not provision hosting or cloud backup automatically. Schedule encrypted, access-controlled off-site backups of the data file and test restores. This file-based prototype is not suitable for multiple server instances or high traffic; use a transactional managed database, robust authentication, monitoring and backups before production.

## Workflow
1. Sign in to Admin using ADMIN_TOKEN. Set per-leaf prices, available stock and leaves per bundle. Bundle price is per-leaf price times bundle size.
2. Customer places order and pays. After verification, the order number, bonus and confirmation appear. Tap WhatsApp invoice to open a prefilled message; the user must send it in WhatsApp. Admin can also share invoices. Automatic WhatsApp delivery requires a separate approved WhatsApp Business API integration, not included.
3. Customer can request cancellation from the same browser within one hour of confirmed payment, before delivery. Admin processes the refund in the dashboard; gateway settlement may take time. Refunds are not automatic. Check gateway records if a refund needs review.

## Important limitations
This is a prototype, not a production-ready commerce system. The customer receipt token is stored in that browser; customers cannot retrieve it on another device without a secure account or receipt recovery flow. Unfinished checkouts reserve stock and require admin reconciliation; check gateway records before releasing reserved stock manually in settings. Configure real admin identity/OTP, rate limiting, privacy controls, transactional inventory, payment reconciliation and automated backup before public launch. Use a single server instance only. The original local browser orders are not automatically migrated; export the old app's CSV before switching. No live payment, WhatsApp account or cloud service has been connected by this package.


## Update notes
- Resume payment from the saved receipt on the same browser; Check status queries the gateway for captured payments.
- Orders reserve stock before checkout. Unpaid/abandoned orders currently retain reservations; an operator must reconcile them with Razorpay before manually adjusting stock. Do not release stock for a payment that could still be captured.
- Real payments, refunds, WhatsApp delivery and public hosting require external configuration and end-to-end testing. WhatsApp opens a prefilled message for manual sending; it is not automatic messaging.
- Use a persistent disk and HTTPS. Configure a strong ADMIN_TOKEN and Razorpay test credentials before testing. Do not expose secrets to customers.
