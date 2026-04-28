# Response Contracts

Use this file when formatting user-visible responses.

## Recommendation response

Return 5 books by default. For each result include:

- title
- author
- platform
- status
- why it matches
- one risk note
- official entry URL
- route type

## Structured routing payload

Preserve this compact payload shape for downstream use:

- `title`
- `author`
- `platform`
- `status`
- `official_url`
- `route_type`
- `platform_book_id` when available

## Title lookup response

Return:

- best confirmed match
- author
- platform
- status
- official entry URL
- route type

If ambiguous, return 2 to 3 candidates and ask the user to confirm.

## Refinement response

When the user says things like "darker" or "completed only":

- keep the same task context
- tighten the ranking
- return a new short recommendation list

## Restricted or unavailable route response

When the route is unavailable, preview-only, or restricted:

- say what was confirmed
- state the route type clearly
- avoid implying full access
- suggest the official reading entry point when one exists
