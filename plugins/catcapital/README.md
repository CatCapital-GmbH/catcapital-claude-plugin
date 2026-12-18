# CatCapital

![CatCapital logo](assets/catcapital.png)

Use CatCapital in Claude to find and screen stocks and funds, compare peers, chart prices, and investigate market moves using news, events and SEC filings. Link a free or paid account to search news and breaking headlines by meaning, review holdings, manage watchlists and alerts, and place simulated orders. All trading in this plugin is simulated.

## Get started

If you added the CatCapital connector from Claude’s directory, you can start with the public research prompts below. For the plugin with both skills, install from [CatCapital’s GitHub marketplace](https://github.com/CatCapital-GmbH/catcapital-claude-plugin) or run this in Claude Code.

```text
/plugin install catcapital --marketplace CatCapital-GmbH/catcapital-claude-plugin
```

Open **Connectors → CatCapital → Connect** to sign in and choose which account permissions to grant. Sign-in takes place at `https://auth.catcapital.ai`.

## Try without signing in

- “Show me the latest market headlines from the past hour, newest first.”
- “Find US stocks with positive off-session returns at least 60% of the time over the stored 90-day window. Rank them by mean off-session return.”
- “Which stocks moved unusually far in either direction this session? Use observations from the last 30 minutes and show their timestamps.”
- “Compare Apple’s latest regular-session close with its latest after-hours trade. Show when each price was observed.”
- “Chart EURUSD in 15-minute intervals for the last 24 hours.”
- “Find passages in SEC filings about semiconductor supply risks and link to each filing.”

| Task | Tools |
| --- | --- |
| Identify a listing or search by theme | `resolve_asset`, `semantic_asset_search` |
| Review company or fund data and compare peers | `get_asset_snapshot`, `get_company_peers` |
| Screen historical performance and unusual session moves | `screen_historical_performance`, `screen_unusual_session_moves` |
| Check daily prices and intraday charts for equities, FX and futures | `get_market_data`, `get_intraday_chart` |
| Read recent headlines and research events and filings | `get_news_headlines`, `get_asset_events`, `sec_filings_semantic_search` |
| Browse research tables and columns | `list_tables`, `get_table_structure` |

## With a linked account

- “Which news and breaking headlines from the past quarter discuss chipmakers cutting capital spending?”
- “Find news about data center power constraints involving Microsoft or Amazon. Include summaries where available.”
- “Find ETFs with an expense ratio of at most 0.30% and rank them by assets under management.”
- “List my portfolios and the number of positions in each. Show the combined Parqet view separately.”
- “Which of my alerts have triggered recently, and which are still pending?”
- “Show my active simulated orders and how many shares are still open.”

| Task | Tools |
| --- | --- |
| Search news and breaking headlines by topic or event, ranked by relevance | `news_semantic_search` |
| Screen stocks and funds by fundamentals, valuation or technical indicators | `screen_stocks_and_funds` |
| Run read-only SQL on published research tables | `run_select` |
| View portfolio positions | `get_portfolio_positions` |
| Review watchlists and price alerts | `get_watchlist_items`, `get_price_alerts` |
| Add or remove watchlist items and manage pending alerts | `update_watchlist_item`, `manage_price_alert` |
| Review simulated balances, orders and executions | `get_demo_account`, `get_demo_orders`, `get_demo_executions` |
| Create, modify or cancel simulated orders | `create_demo_order`, `modify_demo_order`, `cancel_demo_order` |

Claude discovers available tools from the connected server. In either news response, the `delay_minutes` field indicates whether the user has live news access.

New simulated orders use the Standard demo account. Your investing profile may require approval in the CatCapital app. A request awaiting approval has not created or modified an order.

## Data and privacy

Claude sends the arguments for each requested tool call to `https://catcapital.ai/mcp`. Results, including any account information you request, return to the Claude conversation. Market data can be delayed. Check the observation times when comparing prices.

[Support](https://catcapital.ai/#contact) · [Privacy policy](https://catcapital.ai/legal/#privacypolicy) · [Terms of service](https://catcapital.ai/legal/#termsandconditions)
