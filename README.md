# DineThread

DineThread lets guests order from a restaurant’s QR menu and follow their order. Staff manage dishes, prices and incoming orders from the dashboard.

- [Open the live DineThread website](https://dinethread-group7.vercel.app/)
- [View the five studies and test results](research-records/)

## Team contributions

| Group member | Contribution | Results |
| --- | --- | --- |
| Aby Daniel Varghese | Tested checkout recovery when a customer lost the order confirmation. Verified that a retry returned the same order reference and approved price, while a separate purchase of the same items received a new reference. | [Order recovery results](research-records/order-recovery/RESULTS.md) |
| Muhammad Fahad Akhtar | Tested how price changes to selected portions and modifiers affected checkout. Checked when the customer had to confirm a revised price and whether existing orders kept their accepted totals. | [Catalogue and price reconfirmation results](research-records/catalogue/RESULTS.md) |
| Talha Khan Ghauri | Compared immediate and buffered updates in the theme preview. Measured message counts and rendering time, and checked that the saved theme matched the final settings selected in the editor. | [Theme preview results](research-records/theme/RESULTS.md) |
| Bibek Rai | Tested the customer menu using a keyboard, NVDA Speech Viewer and 200% browser zoom. Checked that focus returned to the dish after closing its dialog, that NVDA announced order updates and the bill request, and that a dish could be added at 200% zoom. | [Accessibility results](research-records/accessibility/RESULTS.md) |
| Ali Raza | Tested what happened when two staff members updated the same order from the same starting version. Checked the accepted action, the rejection of the outdated update, and whether the bill request and original total were preserved. | [Kitchen workflow and billing results](research-records/workflow/RESULTS.md) |

## Run locally

1. Start MongoDB and create a `.env.local` file in the project root. Set `MONGODB_URI` to the connection string for your DineThread database and `AUTH_SECRET` to a private, randomly generated value.
2. Run `npm ci`, then `npm run dev`.
3. Open the local address printed in the terminal. On a fresh database, sign up, create a restaurant, and add a category, a dish and a table. The dashboard provides the link to that restaurant’s public menu.

## Public URL

For a custom domain, set `SITE_URL` to the public origin for this DineThread deployment. On Vercel the app can use the project URL automatically. Restaurant accounts and menus come from the database configured for that deployment.

Set `NEXT_PUBLIC_CONTACT_EMAIL` to a monitored DineThread inbox before building. The contact and account-help pages open an email addressed to that inbox. After changing the address on Vercel, rebuild the deployment.
