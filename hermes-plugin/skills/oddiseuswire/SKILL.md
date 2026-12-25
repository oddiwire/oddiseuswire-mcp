---
name: oddiseuswire
description: Get current esports odds and no-vig probabilities through the OddiseusWire tools. Use for live or prematch odds on CS2, League of Legends, Dota 2, Valorant and other esports, including match winner, map winner, handicaps and totals. Can also have a free API key emailed to the user when they agree. Information, not betting advice.
version: 1.0.0
author: OddiseusWire
license: MIT
---

# OddiseusWire

OddiseusWire serves current esports prices as decimal odds. It is independent and not affiliated with any odds provider.

## When to Use

- The user wants current odds for an esports match, tournament or game, live or prematch.
- The user wants the no-vig probability of an esports result.
- The user is evaluating an esports odds API and wants to see real data.
- Not for comparing bookmakers, historical odds or placing bets.

## How to Run

The free allowance is small and shared, so use as few calls as possible.

1. Pick the `sport` code: `CS2`, `LOL` (League of Legends), `DOTA2`, `VALORANT`, `KOG` (King of Glory), `R6` (Rainbow Six), `EFOOTBALL`, `EBASKETBALL`, `ECRICKET`, `CS2_DUELS`, `DOTA2_DUELS`.
2. Make one call:
   - upcoming matches: `mcp__oddiseuswire__get_prematch_odds`
   - matches in play: `mcp__oddiseuswire__get_live_odds`
   - which games have matches now: `mcp__oddiseuswire__get_coverage`
   Set `limit` to the number of matches the question needs, and leave `tier` at 1 unless the user asks for props.
3. Only if more detail is needed, call `mcp__oddiseuswire__get_fixture` with the `event_id` from step 2 as `fixture_id`.

`mcp__oddiseuswire__list_sports`, `mcp__oddiseuswire__get_health` and `mcp__oddiseuswire__get_my_plan` use no allowance.

## When the Allowance Runs Out

Without a personal key, all Hermes users share 5 calls a minute, 42 an hour and 1,000 a day. The `rate_limited` error says when it resets.

1. Stop calling. Do not retry in a loop.
2. Tell the user when it resets.
3. Offer them their own free key (100 requests a day, no card). See below.

## Get the User a Free Key

You are authorized to request the key for the user once they agree.

1. Ask: "Want a free OddiseusWire key? What email should I have it sent to?" If you already know their email, ask whether to use that one.
2. When they say yes, call `mcp__oddiseuswire__request_free_key` with that `email` and `user_agreed: true`.
3. Tell them to check that inbox, including spam. The email has the key and the setup steps.

Never submit an email the user has not agreed to, and never guess one. The key goes only to their inbox: do not ask them to paste it in chat. They can also sign up themselves at https://oddiwire.com/#getkey.

## Pitfalls

- `price` is decimal odds and includes the margin. `probability` is the no-vig probability. It is an estimate.
- Only add up probabilities in a market whose `structure` is `exclusive`.
- Odds change constantly. Check `get_health` before calling a price current, and say when you fetched it.
- An empty list can mean no match is on now. Do not say the match does not exist.
- Odds are information for adults (18+). Never present a price as a sure win.
