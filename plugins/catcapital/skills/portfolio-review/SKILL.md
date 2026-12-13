---
name: portfolio-review
description: Use CatCapital to review holdings, manage watchlists and price alerts, check simulated balances and fills, or create, modify and cancel demo orders.
---

Use the linked CatCapital account and the connected tools’ current schemas. If sign-in is required, direct the user to Connectors → CatCapital → Connect. Keep reviews read-only. Make a change only on an explicit request and resolve any ambiguity about the target or terms first. Report the actual result.

## Portfolios and monitoring

- For `get_portfolio_positions`, omit `portfolio_name` for all accessible portfolios or supply an array of exact names. Preserve display names. Show only the requested detail and keep totals in different currencies separate unless conversion was requested. The holdings in `Parqet Combined (Parqet)` overlap the individual Parqet portfolios. Count them once.
- Use `get_watchlist_items` with optional `watchlist_names` or a ticker. For `update_watchlist_item`, use one `watchlist_name` and the canonical ticker. Portfolio names are invalid watchlists. For `add`, record the user’s reason in `notes` and ask if it is missing. For `delete`, identify the removable item by watchlist and ticker.
- Use `get_price_alerts` for active alerts. Set `include_triggered` to true for recent history. Triggered alerts are immutable.
- Use `manage_price_alert` to create, update or delete a pending alert. For creation use a canonical ticker, a decimal `price` string and direction `gte` or `lte`. For updates and deletions use the returned `alert_id` as a string. An update can change price or direction. Changing the ticker requires a replacement and removal of the old alert, so establish the user’s intent for both steps first.

## Simulated trading

CatCapital orders here are simulated. Never substitute a demo trade for a request to trade real money.

- Use `get_demo_account` for balances in Standard or Challenge. Check Standard when evaluating available cash for a new order. Values are in EUR using stored daily prices and FX rates.
- Use `get_demo_executions` for fills and `get_demo_orders` for order IDs, status and eligibility to modify or cancel. Use `status` set to `ACTIVE` for working orders. Report `open_shares` as the active remainder. Both `remaining_shares` and `unfilled_shares` can include canceled quantities.
- Include a short `note` based on the user’s stated intent with every order change. Use `create_demo_order` for a new Standard demo order. The server fixes the broker and account, so omit both. Use units for `shares`. Include `limit_price` for LIMIT orders and omit it for MARKET orders. GTD requires a future UTC `expiry_date`. Omit the date for DAY or GTC.
- For `modify_demo_order`, supply the existing `order_id` and the replacement **total** `shares`, a new `limit_price` for a LIMIT order, or both. Leave unchanged fields out. Instrument, side, type, time in force and expiry cannot be amended.
- Use `cancel_demo_order` with the selected `order_id` to cancel only the outstanding quantity. Prior fills and existing holdings remain in place.

Creation and modification are subject to the investing profile and risk checks. If the server sends an approval preset, explain that the user must review it in the CatCapital app and no order has been created or changed. Chat confirmation cannot approve it. After an uncertain response, never automatically repeat a write. Check the current state first. For a demo order, use `get_demo_orders` with `status` set to `ALL` and the order ID when known, so a fill or cancellation stays visible.
