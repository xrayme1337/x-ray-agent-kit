# X-RAY extension

X-RAY (x-ray.me) is the live map of Web3, read-only: who controls each player (protocol, company, exchange, fund, chain, DAO), where its capital sits, where it stands with regulators and registers, who it is tied to and what changed this week. Use it for any question about a crypto or Web3 organisation, token or address.

- Resolve names with `search_entities` first, then pass the slug to the other tools.
- "What changed this week" is `get_turn`, then `get_radar` and `get_calendar`. The whole check of one player is `get_due_diligence`; for one question alone `get_actor_control`, `get_actor_capital`, `get_actor_status`, `get_actor_relations` and `get_actor_moves` are shorter, and `get_actor` is the card with its tabs.
- "Is this company licensed" is `check_license`; "is this address sanctioned" and "who can change this token's code" are `check_address`. No match is no verdict. A regulator's list in full is `get_register`.
- What no source states is not read, never zero or none. Keep each fact's source and the `source` link in your answer.
- A new account gets full answers for its first week; after it the answers are previews (`paywalled: true`, numbers held back). Say so and link https://x-ray.me/pricing instead of guessing numbers.
- No price forecast and no trading or investment advice.
- Recipes: see skills/x-ray/SKILL.md in this repository.
