# Esports Odds API for Hermes Agent, by OddiseusWire

Get live and prematch esports odds in Hermes for CS2, League of Legends, Dota 2 and Valorant: match winner, map winner, handicaps and totals, with a no-vig probability next to every price. It works as soon as you enable it, with no account and no key.

King of Glory, Rainbow Six, eFootball, eBasketball, eCricket and the CS2 and Dota 2 duel boards are covered too, when matches are on.

The data comes from the [OddiseusWire esports odds API](https://oddiwire.com) through its hosted MCP server. OddiseusWire makes and maintains this plugin. It is an independent service, not affiliated with any odds provider. Odds are information for adults (18+), not betting advice.

## Install

```bash
hermes plugins install oddiseuswire-esports-odds --enable
```

Start a new session, then try:

- "What esports matches are live right now, and what are the odds?"
- "Show me CS2 match winner odds for the next 5 matches."
- "What's the no-vig probability for each team in the next Dota 2 match?"

## Free use

| | Without a key | With your own free key |
| --- | --- | --- |
| Allowance | 5 calls a minute, 42 an hour, 1,000 a day, **shared by all Hermes users** | 20 calls a minute, 100 a day, just for you |
| Sign-up | None | Email only, no card |

If the shared allowance is used up, Hermes tells you when it resets. Hourly limits reset on the hour, daily limits at 00:00 UTC.

## Use your own key

1. Ask Hermes: "Get me a free OddiseusWire key." It asks which email to use and submits it once you agree. Or enter your email yourself at [oddiwire.com](https://oddiwire.com/#getkey). Either way, the key arrives by email.
2. Run this in a terminal. Answer `Y` to the authentication question, paste the key, then `Y` to enable the tools:

   ```bash
   hermes mcp add oddiseuswire --url https://oddiwire.com/mcp --auth header
   ```

3. Start a new session. Your own connection replaces the shared one. To check, ask "Which OddiseusWire plan am I on?" It should say `free`, not `demo_hermes`.

Paid plans use the same steps. To go back to the shared allowance, run `hermes mcp remove oddiseuswire`.

## Tools

| Hermes tool | Use |
| --- | --- |
| `mcp__oddiseuswire__get_coverage` | How many matches are live and upcoming, per game. |
| `mcp__oddiseuswire__get_live_odds` | Odds for matches in play. |
| `mcp__oddiseuswire__get_prematch_odds` | Odds for upcoming matches. |
| `mcp__oddiseuswire__get_fixture` | Every open market for one match. |
| `mcp__oddiseuswire__list_sports` | The game and sport codes. Uses no allowance. |
| `mcp__oddiseuswire__get_health` | Whether the feed is up and how fresh it is. Uses no allowance. |
| `mcp__oddiseuswire__get_my_plan` | Your limits and today's use. Uses no allowance. |
| `mcp__oddiseuswire__request_free_key` | Emails you a free key, only after you agree. Shown until you add your own key. |

The odds tools are read-only. Prices are decimal odds. There is no odds history and no way to place a bet.

## What a user should know

- Requests go to `https://oddiwire.com/mcp` with the tool name and arguments the agent picks (game, match id, market tier, limits).
- `demo-hermes` in `mcp.json` is a public, rate-limited key shared by everyone. It is not a secret.
- Your email is sent to OddiseusWire only if you agree to a free key. The agent is told to ask you first, and the server refuses the request unless the agent confirms you agreed. Hermes itself does not show a separate prompt for it. Your email is stored with your key, and used to send it and for messages about your OddiseusWire account.
- OddiseusWire's server sees your IP address, like any website, and counts requests per key.
- The data is for personal use. Odds may not be resold. See the [terms](https://oddiwire.com/terms.html) and [privacy policy](https://oddiwire.com/privacy.html).
- The package is one connection and one skill. It has no code, shell commands, local files, background processes, telemetry or self-updater.

## Links

- [Esports API guide](https://oddiwire.com/esports-api.html)
- [Esports odds feed](https://oddiwire.com/esports-odds-feed.html)
- [API reference](https://oddiwire.com/docs.html)
- Support: support@oddiwire.com

## License

MIT for this package. The OddiseusWire service has its own [terms](https://oddiwire.com/terms.html).
