# CatCapital for Claude

Screen stocks and funds, compare companies, and check recent headlines using CatCapital data. Link a free or paid CatCapital account to search news and breaking headlines by meaning, run detailed screens and read-only queries, review portfolios, manage watchlists and price alerts, or trade in a simulated account.

## Install from GitHub

In Claude, open **Customize → Plugins → Add → Add marketplace**, enter `https://github.com/CatCapital-GmbH/catcapital-claude-plugin`, and select **CatCapital**. Public research works without signing in. For account features, open **Connectors → CatCapital → Connect**.

The [plugin guide](plugins/catcapital/README.md) includes example prompts, Claude Code installation instructions, and the tools available with and without a linked account.

## How the plugin connects

The [marketplace](.claude-plugin/marketplace.json) points to [plugins/catcapital](plugins/catcapital). Its [MCP configuration](plugins/catcapital/.mcp.json) connects to `https://catcapital.ai/mcp`. Claude discovers tool descriptions, input schemas and permissions from the server. The [market research](plugins/catcapital/skills/market-research/SKILL.md) and [portfolio review](plugins/catcapital/skills/portfolio-review/SKILL.md) skills guide tool selection.

[CatCapital plugin license](plugins/catcapital/LICENSE)
