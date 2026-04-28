# Request Schema

Use this file when normalizing a user request before searching.

## Supported intents

- `taste_recommendation`
- `similar_recommendation`
- `title_lookup`
- `route_availability_check`
- `refine_results`

## Core normalized fields

- `genre`
- `tone`
- `pacing`
- `length`
- `status`
- `deal_breakers`
- `reference_titles`
- `platform_preference`
- `discovery_bias`

## Defaults

- audience: male-audience web novels
- platforms: Qidian plus Fanqie
- result count: 5
- mix: 3 safer picks plus 2 discovery picks

## Clarification gate

Ask at most one focused follow-up question when:

- the request has no genre and no anchor title
- the constraints conflict
- the request is too vague to rank candidates
