# PRD: Improving NotebookLM's Handling of Authentication-Walled Web Sources

| | |
|---|---|
| **Product** | Google NotebookLM |
| **Author** | Mohd Yunus ([LinkedIn](https://www.linkedin.com/in/mr-yunus-3300492b3/) · [GitHub](https://github.com/Bitguy07)) |
| **Status** | Draft — external user proposal, submitted for product team review |
| **Date** | June 2026 |
| **Type** | Product Requirements Document |
| **Related docs** | [`02-feature-proposal.md`](./02-feature-proposal.md) · [`03-engineering-rfc.md`](./03-engineering-rfc.md) |

## Executive Summary

NotebookLM offers two distinct entry points for adding a URL as a source: a web-search-based tool and a direct "paste URL" dialog. Testing the same authentication-walled URL through both paths surfaces inconsistent behavior. The search-based path correctly fails and flags the source in red. The direct-paste path does not — it silently imports the target site's sign-in page and presents it as a normal, successfully-added source, with no error indicator anywhere in the interface.

This is not a hypothetical edge case. It directly contradicts NotebookLM's own published behavior for restricted content (Google's Help Center states that paywalled webpages aren't supported when adding sources) and its core trust promise, since NotebookLM markets itself on giving users clear citations grounded in their actual sources. A citation that points to a sign-in page is not grounded in anything the user intended to provide.

This document lays out the reproducible evidence, a root-cause hypothesis (written from an external, black-box perspective, since the author has no visibility into NotebookLM's internal architecture), the user impact, security considerations, and a phased recommendation that fixes the immediate trust gap before considering any larger, longer-term integration work.

## 1. Problem Statement

NotebookLM cannot access most authentication-walled pages without the user's credentials, and it is reasonable and expected that it shouldn't try to bypass a login wall on its own. That is not the problem this document raises.

The problem is that the product currently communicates this limitation inconsistently across its two source-import paths, and in the path most users are likely to reach first — pasting a URL directly — it does not communicate the limitation at all. A source that was never actually retrieved is displayed identically to one that was retrieved successfully, and the only way to discover the difference is to manually open the source and read its content.

## 2. Evidence

All evidence below is from a single reproducible test case, captured in the same NotebookLM notebook ("Associate Cloud Engineer" exam-prep notebook, containing three pre-existing legitimate sources) on both desktop and mobile, in Chrome.

**Test URL:** `https://www.skills.google/paths/11/course_templates/50/labs/619752` — a Google Cloud Skills Boost lab page that requires the visitor to be signed in to view.

### Method A — web-search-based source tool, queried with a `site:` prefix

The author entered a query using a `site:` prefix (a Google Search operator) into the "Search the web for new sources" field to target the specific lab URL.

**Result:** the new entry appears in the Sources list flagged in red with an info affordance.

![Method A fails and is flagged in red](../evidence/02-method-a-site-prefix-failed-red.png)
*Evidence 02 — the failed import is visually distinct: red background, info icon. Per the author's report, opening this entry surfaces the message "Upload failed due to an error fetching the URL. Please try again." This is correct, fail-closed behavior — the user is told immediately and unambiguously that nothing was imported.*

### Method B — "Add sources → Website and YouTube URLs" dialog, URL pasted directly

The same URL, with no `site:` prefix, is pasted into the standard website-import dialog and submitted.

![The website import dialog](../evidence/03-method-b-add-source-dialog.png)
*Evidence 03 — note the dialog's own caveats list, which already states "Paid articles are not supported" and links to a "common reasons" help article for failed uploads. The product already has user-facing language for content-access restrictions; the gap is that this specific restriction type (a hard authentication wall) isn't being caught here.*

**Result:** the source is added with no error indicator. It looks identical to a successfully-imported source.

![No warning shown after import](../evidence/04-method-b-source-added-no-warning.png)
*Evidence 04 — same notebook, same URL, but a plain checked row with no red flag, no info icon, nothing to distinguish it from a real source.*

Opening this "successful" source reveals what was actually imported:

![Source Guide identifies the page as a login interface](../evidence/05-source-guide-identifies-login-page.png)
*Evidence 05 — the source's title is literally "Sign in | Google Skills," and NotebookLM's own auto-generated Source Guide summary correctly and independently describes the page as a login interface offering both Google-account sign-in and email/password sign-in. The system clearly has enough signal to recognize this content for what it is — that recognition just never reaches the Sources list as a warning.*

The raw imported text, visible by scrolling the source viewer, consists entirely of sign-in page chrome: sign-in option labels, empty email and password fields, a "remember me / forgot password" control, account-creation and legal links, a reCAPTCHA notice, a 19-language locale switcher, and a long encoded token string consistent with a hidden reCAPTCHA or session value.

![Imported content: sign-in form fields](../evidence/06-scraped-content-signin-options.png)
*Evidence 06 — "Sign in," "Sign in with Google," "Sign in with email and password," "Create account," empty Email/Password fields.*

![Imported content: legal boilerplate and reCAPTCHA notice](../evidence/07-scraped-content-recaptcha-notice.png)
*Evidence 07 — Terms of Service, Privacy Policy, and reCAPTCHA notices. None of this is lab-specific content.*

![Imported content: language switcher and an encoded token](../evidence/08-scraped-content-boilerplate-token.png)
*Evidence 08 — a 19-language locale switcher followed by what appears to be an encoded reCAPTCHA/session token. This confirms the imported "source" is close to 100% template chrome with effectively zero unique, substantive text — a signal that is, in principle, cheap to detect.*

### Supplementary observation: how NotebookLM handled the missing content in chat

Separately, in the same notebook, the author asked NotebookLM to summarize the actions performed in the lab. Rather than fabricating an answer from the sign-in page text, NotebookLM's response explicitly stated that the provided sources did not contain the specific lab walkthrough, and instead summarized general Cloud Shell actions drawn from the other, legitimate sources already in the notebook (the ACE Exam Guide and course description documents).

![Chat response that did not fabricate from the login page](../evidence/01-chat-response-missing-lab-detail.png)
*Evidence 01 — this is a single observed instance, not a guarantee, and should not be generalized into a claim that NotebookLM never relies on low-quality imported content. But it does mean the core risk in this proposal is best framed as a transparency problem, not a confirmed hallucination problem: the user is told the answer is incomplete, but never told why — that the source they thought they'd added never actually loaded.*

## 3. Current Workflow

**Method A (search-based, `site:` query):**
1. Open Add sources → Search the web for new sources.
2. Enter a query with a `site:` prefix targeting the URL.
3. NotebookLM attempts to fetch/validate the target.
4. Fetch fails → source is added in a red, clearly-flagged failed state.

**Method B (direct paste):**
1. Open Add sources → Website and YouTube URLs.
2. Paste the URL directly, no prefix.
3. Click Insert.
4. The page (in this case, a sign-in redirect) loads successfully at the HTTP level → NotebookLM imports whatever rendered, with no content-type validation against what the user actually intended to add.
5. Source appears in the list with no error indicator.
6. The user only discovers the problem by manually opening the source and reading it — a step most users have no reason to take, since nothing in the interface suggests it's necessary.

## 4. Root Cause (Hypothesis — External, Black-Box Perspective)

The author has no access to NotebookLM's internal architecture, source code, or engineering documentation. The following is a reasonable hypothesis based purely on observed, external behavior, offered for the engineering team to confirm, refine, or correct — not a claim about how the system is actually built.

**Primary hypothesis:** the two entry points likely run different validation logic before accepting a source. The search-based path appears to validate that a fetch actually succeeded against the intended target before accepting it, which is why it can fail closed with a specific, visible error. The direct-paste path appears to accept any page that loads with a success-level HTTP response, without checking whether the rendered content's *type* matches what the user requested — so a same-host or redirected sign-in page that returns a normal 200 response is treated identically to the originally-requested content.

**Secondary observation (minor):** the `site:` prefix used in Method A is a Google Search operator that, in standard usage, restricts a search to a domain (`site:skills.google`) rather than wrapping a complete URL with its scheme. Using it to target one specific full URL is a slightly non-standard usage pattern. This is a minor, separate point about discoverability of the search-based path, not the central issue in this proposal, but may be worth a look by the team that owns the "Search the web for new sources" query syntax.

## 5. User Impact

- **Wasted time:** the entire value proposition of NotebookLM's web-source feature is that the user doesn't have to manually copy, screenshot, or PDF a page. Method B's silent failure forces exactly that manual verification step back onto the user, on every source they add this way, if they want to be sure.
- **False confidence:** a source that looks successfully added gives no visual cue that it's empty. There is nothing about Evidence 04 that would prompt a reasonable user to open and double-check it.
- **Undermined core trust promise:** NotebookLM's own product messaging emphasizes grounded answers with clear citations to user-provided sources. A citation pointing to a sign-in page is technically present but semantically empty — it satisfies the letter of "cited" while violating the spirit of "grounded."
- **Inconsistent with the product's own stated policy:** Google's NotebookLM Help Center already documents that paywalled webpages aren't supported. The behavior observed here is a related but distinct case — a hard authentication wall, not a soft paywall — that the same stated policy would reasonably be expected to cover, and currently doesn't, at least not via this entry point.
- **Disproportionate impact on exactly the use cases NotebookLM is most useful for:** authenticated learning platforms (Skills Boost, Coursera, Udemy), internal company knowledge bases (Confluence, Notion, SharePoint), and any subscription or institutional-login content.

## 6. Security Considerations

- Any future capability that helps users access authenticated content must not have NotebookLM directly handle, store, or transmit third-party credentials. The appropriate mechanism is per-service, user-consented OAuth ("Connect your X account"), the same pattern used by virtually every modern integration, not username/password capture or session/cookie injection.
- The classification step needed to fix the *current* bug (detecting that a fetched page is a login wall, not the requested content) does not require any new access or permission — it only needs to evaluate content NotebookLM is already fetching. It should be scoped and built independently of any future OAuth work.
- Evidence 08 shows that the current silent-failure path ends up persisting what appears to be an encoded reCAPTCHA/session token as if it were source content. Whatever the fix, failed or auth-walled fetches should not have their raw response body persisted, indexed, or embedded as a long-term source artifact. At minimum, this content should be discarded once classified as non-content.
- Any future content-classification step that reuses a model call (see the RFC) should be reviewed for whether sign-in page content — even though it contains no actual user data — needs any special handling in logging or retention, simply as a matter of hygiene.

## 7. Alternative Solutions Considered

| Option | Description | Effort | Resolves the core bug? |
|---|---|---|---|
| 1. Do nothing | Status quo | None | No — leaves a silent trust gap in the more commonly used path |
| 2. Unify error states | Apply Method A's existing red/error treatment to Method B whenever a fetch is blocked or redirected to a different host/path than requested | Low | Partially — catches redirect-based auth walls, not same-host SSO interstitials that return 200 |
| 3. Content-based classification at ingestion | Detect login-page characteristics (structural signals, not just keywords) and surface a distinct "Authentication required" state with guided next steps | Medium | Yes — addresses both the redirect case and the same-host interstitial case |
| 4. Connected Sources (OAuth integrations) | Let users pre-authorize NotebookLM to access specific services, starting with Google-owned properties | High | Eventually, for supported services only — does not fix the underlying detection gap for everything else |

Options 2 and 3 are not mutually exclusive; Option 2 is a fast, low-risk first step, and Option 3 is the more complete fix. Option 4 is a valuable, separate, larger initiative that should not block shipping a fix for the bug documented here — bundling them risks delaying a well-evidenced, scoped fix behind a much larger, less-validated ask.

## 8. Recommended Solution (Phased)

**Phase 1 — short term, low lift.** Apply the existing error/red-flag treatment consistently across both ingestion paths whenever the final fetch result doesn't match the requested resource. At minimum, this covers non-2xx responses and redirect chains that land on a different host or path than the one requested.

**Phase 2 — medium term.** Add a lightweight authentication-wall classifier at ingestion time that can catch same-host interstitials a pure redirect-chain check would miss (for example, an SSO page served at the same URL with a 200 status). This can reuse signals already being computed for the per-source Source Guide summary, since that step already appears to correctly recognize login pages (Evidence 05) — a cheap, structured classification ("does this look like an article, a login page, an error page, or something else?") could piggyback on the same pass rather than requiring an entirely separate pipeline. Surface a distinct "Authentication required" UI state — not a generic fetch error — with guided next steps (upload a PDF, paste the content manually, retry, or, once available, connect an account).

**Phase 3 — longer term, separate initiative.** Pilot a "Connected Sources" capability, where users can pre-authorize NotebookLM to access specific services via OAuth. Given feasibility is highest where Google controls both ends, this is most realistic starting with Google-owned properties (Drive, Docs, Classroom, and Google-operated learning platforms where an API exists) before any expansion to third-party platforms, each of which would require separate partner and API work.

## 9. Implementation Challenges

- **False positives:** a naive keyword classifier risks misflagging legitimate pages that merely mention "sign in" (a blog post about authentication, a page with a login link in its nav but substantial real content below it). A workable classifier needs to combine multiple signals — redirect/host mismatch, presence of password-type input fields, page-title patterns, and the ratio of unique substantive text to template/boilerplate content — rather than a single keyword match. Evidence 06–08 show that ratio is extremely low in a genuine auth-wall case, which is a strong, cheap-to-compute signal.
- **Coverage and variety:** every authenticated site has a different login page structure. A general-purpose classifier needs to be robust across a wide variety of real-world SSO and login implementations, not just the one tested here.
- **Cost and latency:** if classification leans on an additional model call, that adds inference cost and latency to every source import. A tiered approach — cheap structural heuristics first, model-based classification only for ambiguous cases — is the more cost-conscious design.
- **Adjacent edge cases:** bot-protection interstitials (for example, a "checking your browser" page) are a related-but-distinct case from an authentication wall and may need different guidance, even if the detection mechanics are similar.
- **Connected Sources (Phase 3) scope:** this requires partner agreements, API access, and dedicated engineering per third-party service. It's a meaningfully larger and slower-moving initiative than Phases 1–2, and largely outside NotebookLM's unilateral control where third-party platforms are involved.

## 10. Expected Benefits

- Removes a class of silent failures that currently erodes user trust in exactly the cases where NotebookLM is most useful.
- Saves users the manual verification time the current Method B path quietly reintroduces.
- Improves answer-grounding transparency: users understand what NotebookLM actually has access to, rather than assuming a source loaded when it didn't.
- Brings the product's actual behavior in line with what its own Help Center already documents about restricted content.
- Lays the groundwork (the classifier plus the guided-next-step UI) for Connected Sources later, without requiring that larger initiative as a prerequisite for shipping the immediate fix.

## 11. Success Metrics (Proposed)

These are suggested, forward-looking metrics to evaluate after a fix ships — not measurements that currently exist.

- Reduction in user-reported "wrong" or "empty" sources via the Send Feedback channel, pre/post launch.
- Share of URL-based source additions that hit the new "Authentication required" state versus silently succeeding, as a visibility metric for how common this scenario actually is at scale.
- Click-through rate on the guided next-step options (upload PDF / paste content / retry), as a measure of whether the new state actually helps users recover.
- False-positive rate of the classifier on a sampled set of legitimate, non-login pages, tracked during a shadow-mode rollout (see RFC).
- (Phase 3, future) Adoption rate of Connected Sources once available, and the resulting drop in manual PDF/copy-paste fallback behavior for supported services.

## 12. Conclusion

The underlying limitation here — NotebookLM can't read what it isn't authorized to read — is reasonable and not in question. What this document evidences is narrower and more fixable: the product currently tells the user the truth about that limitation through one entry point and hides it through another, and the entry point that hides it is the one most users will reach first. Closing that gap is a scoped, evidence-backed, security-respecting change that directly serves NotebookLM's own stated promise of grounded, trustworthy answers.
