---
name: novel-finder-skill
description: Find male-audience web novels by taste or title. Use when Codex needs to recommend web novels, find similar novels from a reference title, locate a known novel on Qidian or Fanqie, return official reading entry points, or classify whether a source is official, preview-only, unavailable, or restricted.
---

# Novel Finder Skill

Use this skill to recommend or locate male-audience web novels in a narrow V1 scope.

## Core jobs

1. Recommend novels from taste-based requests
2. Recommend novels similar to a reference title
3. Locate a known novel by title
4. Return official reading entry points
5. Classify the route using the source-route taxonomy described below

## Default workflow

1. Normalize the request and clarify only when needed, following [request-schema.md](references/request-schema.md).
2. Verify metadata online, following [platform-verification-notes.md](references/platform-verification-notes.md).
3. Prefer Qidian and Fanqie official pages whenever available.
4. Return 5 results by default for recommendation requests.
5. Use [response-contracts.md](references/response-contracts.md) for the user-facing result shape and downstream routing payload.

## Verification rules

- Verify title, author, platform, and status online before presenting them as fact.
- Prefer official platform pages over summary pages.
- If metadata confidence is weak, mark the uncertainty explicitly.
- If a title is ambiguous, present a short disambiguation list.

## Source-route rules

- Keep route classification in the core workflow.
- Use [source-route-taxonomy.md](references/source-route-taxonomy.md) for the route labels and response guidance.

## Boundaries

- Treat Qidian and Fanqie as the only committed platforms in V1.
- If the user asks for unsupported platforms or non-web-novel formats, say V1 does not cover them and redirect to the committed scope.
- Do not present preview-only or restricted sources as full acquisition routes.
- Do not automate paywall bypass, DRM bypass, or unauthorized extraction.
- Do not promise local import, EPUB export, personal library, or downloader behavior in V1.

## Detailed references

- Read [request-schema.md](references/request-schema.md) when normalizing user requests.
- Read [response-contracts.md](references/response-contracts.md) when formatting recommendation, lookup, or refinement replies.
- Read [source-route-taxonomy.md](references/source-route-taxonomy.md) when deciding how to describe route availability.
- Read [platform-verification-notes.md](references/platform-verification-notes.md) when verifying Qidian or Fanqie metadata.
- Read [private-extension-roadmap.md](references/private-extension-roadmap.md) only when the user asks about future import, library, or downloader-adjacent workflows.

## Follow-up behavior

Support one narrowing round such as:

- darker
- less harem
- completed only
- less Fanqie flavor
