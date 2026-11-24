---
name: portfolio-review
description: Use when someone asks to list their CatCapital portfolios, summarize holdings, or review their watchlists, alerts or simulated trading activity.
---

Use the CatCapital connector with the user's linked account. If a tool asks for authorization, direct the user to connect CatCapital in Claude and retry after sign-in.

1. For portfolio names or positions, use `get_portfolio_positions`. Omit `portfolio_name` for all accessible portfolios, or pass an array of exact names for a narrower request. Preserve each portfolio's display name. The combined Parqet view overlaps its individual portfolios. Count a holding only once when aggregating across those views.
2. Show the fields the user asked for. A request for portfolio names can be answered without listing holdings. Give position values with their currencies and available dates. Show totals separately when currencies differ and no conversion was requested.
3. Use `get_watchlist_items` or `get_price_alerts` for monitoring questions. For demo trading, use `get_demo_account`, `get_demo_orders`, or `get_demo_executions` according to whether the user needs balances, order status, or fills. Identify simulated activity in your answer.
4. A review is read-only. Use account-changing tools only for an explicit request to change a watchlist or alert, or to create, modify or cancel a demo order. Resolve any ambiguous account, instrument, quantity or order identifier before acting. Report the result returned by the tool.
