---
name: market-research
description: Use when someone asks CatCapital for a market price, an intraday chart, company comparisons, or the news and filings behind a price move.
---

Use the CatCapital connector. Pick the fewest calls that answer the question.

- For an unfamiliar equity or fund, use `resolve_asset` and preserve the listing's CatCapital ticker, including its exchange suffix. If multiple listings fit and currency or venue matters, ask which listing the user means.
- For the latest daily data, call `get_market_data` with the asset class and a list of symbols. Group symbols of the same asset class. Use six-letter FX tickers such as EURUSD. For futures, a root such as ES selects the current active contract. Name the dated contract returned when reporting its price.
- For a US equity or fund pre-market or after-hours price, use the same tool with `extended_session` set to `pre_market`, `post_market`, or `latest`. Report the regular close and extended trade with their own dates and available timestamps. If the requested trade is unavailable, say so. For FX and futures the extra value is the latest stored session price. Label it with its session date.
- For an intraday chart, use `get_intraday_chart` for one symbol and the requested interval. Chart the returned candles in timestamp order, label the time zone and currency when known, and identify an incomplete window. Describe FX candles as quote-based. A futures root uses today's active contract throughout the window. Use a dated symbol for a specific expiry.
- For context, use `get_company_peers`, `get_news_headlines`, `get_asset_events`, or `sec_filings_semantic_search` as the question warrants. Cite dates and source links when returned. Distinguish what a filing or article reports from your explanation of a price move.
