# Trading Journal Pro 3.0

A responsive, installable, local-first trading journal for Indian F&O, MCX commodities, crypto futures, forex and stocks. Built as a static PWA so it can run on a desktop browser and be installed on supported phones.

## Included
- Dashboard with net/gross P&L, win rate, profit factor, expectancy, drawdown, equity curve and outcome breakdown.
- Manual trade entry/edit/delete with market, broker, direction, quantity, entry/exit, costs, planned risk, stop, target, timeframe, setup, session, plan adherence and notes.
- CSV import with common header detection; universal CSV template and export.
- Calendar heatmap, daily journal, setup/session/market analytics and local rule-based trading coach.
- Local browser storage, JSON backup/restore and optional Supabase cloud backup/restore.
- PWA manifest and service worker for installability and offline app-shell access.

## Run locally
1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000` (or any static web server).
4. Visit `http://localhost:8000`.

For PWA installation and service-worker offline caching, use HTTPS in production or localhost during development. Directly opening `index.html` works for basic local use but browsers disable service workers on `file://`.

## Install on phone
Deploy this folder to an HTTPS static host. On Android Chrome use **Install app** / **Add to Home screen**. On iPhone Safari use **Share → Add to Home Screen**. The app shell is cached after first successful visit; local records remain in that browser's storage.

## Supabase cloud backup
1. Create a Supabase project.
2. Run `supabase/schema.sql` in the Supabase SQL Editor.
3. Enable Email / Magic Link authentication and configure the deployed app URL in Auth URL Configuration and allowed redirect URLs.
4. In the app, open **Settings & data**, enter the Project URL and public anon/publishable key, and save.
5. Enter your email and choose **Send sign-in link**. Open the link on the same device/browser.
6. Use **Sync local data to cloud** to back up the workspace or **Restore from cloud** to replace local data with the cloud copy.

Only use the public anon/publishable key in the browser. Never use a Supabase `service_role` key. RLS policies restrict records to the authenticated owner. This first cloud version stores the workspace as one JSON payload per user; it is suitable for personal backup, not multi-user team collaboration or high-volume concurrent writes. The cloud restore replaces local data, so make a JSON backup first.

## Broker connections
CSV import is available for exported broker history. Zerodha Kite, Upstox, Dhan, Delta Exchange and SharkExchange are listed as integration targets, but live API trading/account sync is **not connected by default**. Each provider needs its own API application, OAuth flow, permissions, approved redirect URLs and a secure server-side adapter. Do not place broker secrets in `app.js` or browser storage. Use the provider's official developer documentation and test with read-only access first.

## AI coach
The included coach runs locally using transparent rules over your own recorded trades. It does not send trade data to a third party. An optional AI endpoint is described in the interface, but no private AI key or hosted AI service is bundled. If adding one, implement it on a server and authenticate requests; never expose provider API keys in frontend code.

## Calculation notes
- Gross P&L = (exit − entry) × quantity for Long; inverse for Short.
- Net P&L = gross P&L − recorded costs, unless a CSV row supplies a numeric net P&L. CSV exports preserve that override in the optional `net_pnl` column; a blank value keeps the calculated result.
- Profit factor = sum of winning trades' net P&L / absolute sum of losing trades' net P&L.
- Expectancy = average net P&L per recorded trade.
- Drawdown is measured on the cumulative net P&L series from its running peak, starting at zero.
- For options, futures, forex and leveraged products, quantity/multiplier conventions differ by broker. Enter the broker's effective quantity and prices so the calculated P&L matches the statement. Verify imports against broker records.

## Important limitations
- This is a journaling and analytics tool, not an order execution terminal, live market data feed, tax calculator or investment recommendation system.
- CSV formats vary. Check imported symbol, quantity, direction, prices, charges and realised P&L before relying on reports.
- Local data is tied to the browser profile and device. Use JSON and cloud backups.
- The included app has no production hosting, Supabase project, broker API credentials or AI provider credentials bundled.
