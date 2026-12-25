# OddiseusWire: esports odds API for AI agents

Live and prematch esports odds for CS2, League of Legends, Dota 2 and Valorant, with no-vig probabilities, through OddiseusWire's hosted MCP server at `https://oddiwire.com/mcp`.

- **Hermes Agent:** the plugin is in [`hermes-plugin/`](hermes-plugin/README.md).
- **Any other MCP client:** add `https://oddiwire.com/mcp` as a streamable HTTP server. Without a key it uses a small shared demo (10 requests per 5 minutes across all demo users). [Get a free key](https://oddiwire.com/#getkey) for 100 requests a day, and send it as `Authorization: Bearer YOUR_KEY`.

OddiseusWire is an independent service, not affiliated with any odds provider. It places no bets. Odds are information for adults (18+), not betting advice.

- [Esports API guide](https://oddiwire.com/esports-api.html)
- [API reference](https://oddiwire.com/docs.html)
- Support: support@oddiwire.com
