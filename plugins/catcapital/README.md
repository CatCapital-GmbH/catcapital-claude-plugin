# CatCapital

![CatCapital logo](assets/catcapital.png)

Use CatCapital in Claude to look up stocks and funds, compare companies, search SEC filings, and chart intraday prices for equities, currency pairs and futures. You can ask for a US stock's last reported pre-market or after-hours trade alongside its regular-session data.

Open **Connectors → CatCapital → Connect** to sign in to CatCapital and choose which account permissions to grant. With the corresponding permissions, Claude can show your portfolio positions, update your watchlists, manage price alerts, and create, modify or cancel simulated orders in your CatCapital demo account.

Run the following in Claude Code to install from CatCapital's marketplace.

```text
/plugin install catcapital --marketplace CatCapital-GmbH/catcapital-claude-plugin
```

## Try it

- “Compare Apple's latest regular-session close with its latest after-hours trade. Show the date and time of each price where available.”
- “Chart EURUSD in 15-minute intervals for the last 24 hours.”
- “Show my portfolio names and the number of positions in each.”
- “Which price alerts do I already have?”

The plugin sends the arguments needed for each requested tool call to CatCapital at `https://catcapital.ai/mcp`. Results, including any account information you request, return to the Claude conversation. You can also explore the market database catalog and, with a linked account, run supported read-only queries. Account sign-in takes place at `https://auth.catcapital.ai`.

[CatCapital privacy policy](https://catcapital.ai/legal/#privacypolicy) · [Terms of service](https://catcapital.ai/legal/#termsandconditions)
