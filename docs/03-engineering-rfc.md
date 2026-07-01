# RFC: Detecting Authentication-Walled Content at Source Ingestion

| | |
|---|---|
| **Product** | Google NotebookLM |
| **Author** | Mohd Yunus ([LinkedIn](https://www.linkedin.com/in/mr-yunus-3300492b3/) · [GitHub](https://github.com/Bitguy07)) |
| **Status** | Draft RFC — external proposal |
| **Date** | June 2026 |
| **Related docs** | [`01-PRD.md`](./01-PRD.md) · [`02-feature-proposal.md`](./02-feature-proposal.md) |

> **Scope note:** this RFC is written entirely from an external, black-box perspective. The author has no visibility into NotebookLM's actual ingestion pipeline, infrastructure, or codebase. Every technical recommendation below is a proposal based on observable product behavior, intended as a starting point for the engineering team to validate, correct, or replace with whatever the real implementation requires.

## Goal

Ensure that a URL-based source is only marked as successfully imported when the retrieved content actually matches what the user requested — and that both existing ingestion paths (search-based and direct-paste) apply the same standard.

## Non-Goals

- Building OAuth-based "Connected Sources" (PRD Phase 3). Tracked as a separate, future initiative.
- Supporting authenticated access to any specific third-party platform.
- Solving soft-paywall metering (NotebookLM's Help Center already documents that paywalled pages aren't supported; this RFC is about hard authentication walls specifically).

## Background

See the PRD for full evidence. In short: pasting a URL directly into the Website-import dialog can result in NotebookLM importing a sign-in redirect page as if it were the requested content, with no error surfaced anywhere in the UI. The search-based (`site:`) path does not have this problem — it appears to validate the fetch before accepting the source.

## Proposed Design

A tiered classification check, run once per URL at ingestion, shared by both ingestion paths:

**Tier 0 — redirect/host check (cheap, no new infra).** If the final URL after following redirects differs from the requested URL in host or path in a way inconsistent with normal canonicalization (e.g., `skills.google/paths/.../labs/619752` → `accounts.skills.google/signin`), flag as `auth_required` immediately. This alone would have caught a meaningful share of cases and is the lowest-risk, fastest-to-ship piece of this proposal.

**Tier 1 — structural heuristics (cheap, no model call).** For same-host 200 responses (the case Tier 0 can't catch — an SSO page served directly at the requested URL), check for a combination of low-cost signals rather than any single one:
- Presence of `<input type="password">` or equivalent sign-in form structure.
- Page `<title>` matching common patterns ("Sign in," "Log in," "Authentication required").
- Ratio of unique, non-boilerplate text to total extracted text. Evidence 06–08 show this ratio near zero for a genuine sign-in page — the entire extracted text is navigation, legal links, a language switcher, and a token string, with no original content. A reasonable threshold here would catch this case without needing to understand the page semantically.

If two or more independent Tier 1 signals fire, flag as `auth_required`. Single-signal matches (e.g., a legitimate article that happens to have a "Sign in" link in its nav) should not be enough on their own, to keep false positives low.

**Tier 2 — model-assisted classification (only for ambiguous cases).** NotebookLM already generates an accurate per-source Source Guide summary at ingestion (Evidence 05 shows it correctly described the test page as a login interface). For the subset of pages that don't clearly resolve in Tiers 0–1, a structured classification field (e.g., `content_type: article | login | paywall | error | other`) could be requested as part of that same existing model call rather than standing up a separate pipeline — provided this doesn't meaningfully change the latency or cost profile of source ingestion, which the team is better positioned to judge than this author.

Running cheap heuristics first and reserving any model call for genuinely ambiguous cases keeps the added cost and latency proportional to how often it's actually needed.

## UI Contract

A new `auth_required` outcome, distinct from both the existing `failed` and `success` states:
- The source is **not** added to the Sources list.
- The user sees the "Authentication required" dialog defined in the feature proposal, with next-step actions (upload PDF, paste content, retry, future: connect account).
- No raw response content from the blocked fetch is persisted, indexed, or embedded once classified as `auth_required` — this includes discarding the kind of encoded token content visible in Evidence 08, which has no value as source material and shouldn't be retained as one.

## Security & Privacy

- No credentials are captured, stored, or transmitted by this change. Detection only inspects content NotebookLM is already fetching.
- Failed/auth-walled fetch attempts should follow a clear, short retention policy — classify, surface the result to the user, then discard the raw content rather than storing it as a dormant "source."
- If Tier 2 reuses an existing model call, confirm that doing so doesn't introduce any new data-handling surface beyond what that call already covers under NotebookLM's existing feedback/data-handling policies.

## Rollout Plan

1. **Shadow mode.** Ship Tiers 0–1 logging-only: classify every new URL source, log how often `auth_required` would have fired, without changing user-facing behavior. This validates the false-positive rate against real traffic before any UX change ships.
2. **Tier 0 + 1 live, gated to high-confidence cases.** Enable the new dialog only where confidence is high (Tier 0 redirect mismatches, and Tier 1 multi-signal matches).
3. **Tier 2 for ambiguous cases**, once Tiers 0–1 are validated in production and the team has a cost/latency budget for the additional classification step.
4. **Unify the search-based path** behind the same classification logic, so both entry points produce identical outcomes for identical URLs — directly closing the inconsistency documented in the PRD.

## Open Questions

- Should bot-protection/CDN interstitials (e.g., "checking your browser" pages) share this same detection path, or get their own distinct state? They're structurally similar to auth walls but conceptually different (temporary vs. permanent access restriction).
- What threshold of Tier 1 signal agreement minimizes false positives without missing too many real cases? This needs empirical tuning against real traffic, not a guess from this author.
- Does Tier 0's redirect-chain check have access to the necessary signal at the point sources are ingested, or does the current fetch implementation discard redirect history before that point? Unknown without access to the actual pipeline.
