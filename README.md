# CatCapital for Claude

CatCapital connects Claude to market data and to the portfolios, watchlists, price alerts and demo account you authorize. The [plugin guide](plugins/catcapital/README.md) includes examples and explains which features use your account.

To install from GitHub, open **Customize → Plugins → Add → Add marketplace** in Claude, enter `https://github.com/CatCapital-GmbH/catcapital-claude-plugin` and select **CatCapital**. Open the plugin's **Connectors** tab to connect your CatCapital account.

The marketplace manifest is in `.claude-plugin/marketplace.json`. The plugin folder for Anthropic's directory is `plugins/catcapital`, and the remote MCP server is `https://catcapital.ai/mcp`.

The bundle uses the [CatCapital plugin license](plugins/catcapital/LICENSE).
