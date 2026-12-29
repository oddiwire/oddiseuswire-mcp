# OddiseusWire: esports odds API for AI agents

Live and prematch esports odds for CS2, League of Legends, Dota 2 and Valorant, with no-vig probabilities, through OddiseusWire's hosted MCP server at `https://oddiwire.com/mcp`.

- **Hermes Agent:** the plugin is in [`hermes-plugin/`](hermes-plugin/README.md).
- **Any other MCP client:** add `https://oddiwire.com/mcp` as a streamable HTTP server. Without a key it uses a small shared demo (10 requests per 5 minutes across all demo users). [Get a free key](https://oddiwire.com/#getkey) for 100 requests a day, and send it as `Authorization: Bearer YOUR_KEY`.

## Tools

| Tool | What it returns |
| --- | --- |
| `list_sports` | The game and sport codes |
| `get_coverage` | How many matches are live and upcoming, per game |
| `get_live_odds` | Odds for matches in play |
| `get_prematch_odds` | Odds for upcoming matches |
| `get_fixture` | Every open market for one match |
| `get_health` | Whether the feed is up and how fresh it is |
| `get_my_plan` | Your limits and today's use |

All tools are read-only.

OddiseusWire is an independent service, not affiliated with any odds provider. It places no bets. Odds are information for adults (18+), not betting advice.

- [Esports API guide](https://oddiwire.com/esports-api.html)
- [API reference](https://oddiwire.com/docs.html)
- Support: support@oddiwire.com
