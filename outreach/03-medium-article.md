# Medium Article

> **Publication target:** self-publish under your own profile first at medium.com/@mryunus2849855
> **Submit to publications after:** "UX Collective" or "Better Programming" (both accept
>  pitches from new writers via their submission pages — link your published draft)
> **Optimal length:** 1,200–1,800 words
> **Tags (add up to 5):** UX Design, Google, Product Management, AI, Productivity
> **Canonical URL:** set this to your GitHub repo so it doesn't compete with itself in search
> **Featured image:** export `mockups/current-state-inconsistency.svg` as PNG (1400×800px recommended)

---

## Title

**How NotebookLM Silently Imports the Wrong Page — and What a Fix Looks Like**

## Subtitle

*A reproducible UX bug, a root-cause hypothesis, and a product proposal — from a student who found it while studying for a cloud certification*

---

## Article body

Last month, I was studying for the Google Associate Cloud Engineer exam. I'd just finished a hands-on lab on Google Cloud Skills Boost and wanted to use NotebookLM to make structured revision notes. The lab walked through Cloud Shell and Compute Engine — exactly the kind of procedural content NotebookLM handles well.

The lab page sat behind authentication. You need to be signed in to Skills Boost to view it. I pasted the URL into NotebookLM's website importer and clicked Insert.

What happened next is what this article is about.

---

### The happy path that wasn't

The source was added. No error message. No warning. A perfectly normal checked row in my Sources panel, visually identical to every other source in the notebook.

I started asking questions. The responses were coherent — but they drew on my other sources (the ACE Exam Guide and a course overview document), not the lab I'd just added. NotebookLM even acknowledged this, saying the sources didn't contain the specific step-by-step lab walkthrough.

That's when I opened the source to check it.

**Title: Sign in | Google Skills.**

NotebookLM had imported the login page.

Not a partial scrape. Not the first paragraph before a paywall. The *login page* — sign-in form, reCAPTCHA disclosure, Terms of Service links, a 19-language locale switcher, and a long encoded session token that's clearly not content. No original lab material anywhere.

---

### The comparison that made it interesting

Before writing this off as an expected limitation ("of course it can't access private pages"), I tried the same URL a different way. NotebookLM has two distinct entry points for adding a web source.

**Method A — search-based path:** using the "Search the web for new sources" field with a `site:` prefix to target the specific URL.

**Result:** the source was added in red, with an explicit error: *"Upload failed due to an error fetching the URL. Please try again."* Correct. Visible. Fail-closed.

**Method B — direct-paste path:** using Add sources → Website and YouTube URLs.

**Result:** no error. The source appears successfully added. The login page is silently imported as the content.

Same URL. Same product. Two completely different outcomes — and the worse one comes from the path most users will reach first, because "Add sources → Website" is the canonical workflow.

![Current state side-by-side](../mockups/current-state-inconsistency.svg)
*Method A fails visibly. Method B fails silently. See evidence/02 and 04.*

---

### The detail that sealed it

NotebookLM auto-generates a "Source Guide" summary for each source it imports. When I opened the silently-imported source and expanded the Source Guide, it read:

> "This source displays a digital login interface for the Google Skills platform, serving as a gateway for users to access educational services. It outlines a dual-method authentication process…"

The system correctly identified the page as a login interface. The classification already exists. It just never reaches the Sources list as a warning.

That tells you this isn't a hard engineering problem — the signal is already there. This is a product design gap: a classification that happens silently and is discarded rather than surfaced.

![Source Guide identifies login page](../evidence/05-source-guide-identifies-login-page.png)
*NotebookLM's own Source Guide correctly describes the imported content as a login interface.*

---

### Why a silent failure is worse than a visible one

NotebookLM's value proposition is explicit: grounded answers, clearly cited to the sources you've provided. If a source that looks loaded is actually just a sign-in page, that promise breaks — but invisibly.

Users who don't inspect every source will never know. They'll ask questions, get answers, and reasonably assume those answers are grounded in the material they meant to add. In some cases the system will acknowledge a gap (as it did for me). In others, depending on what else is in the notebook, it might not.

Google's own NotebookLM Help Center already says paywalled webpages aren't supported. This is a harder case — a full authentication wall, not a soft paywall — but the same stated policy should reasonably cover it. Currently, through the direct-paste path, it doesn't.

---

### A proposed fix

I've written this up as a full product proposal — PRD, UX design, and engineering RFC — available on GitHub. Here's the short version.

The system needs a **third distinct state** for URL sources, separate from both "imported successfully" and "fetch failed." Call it **"Authentication required."**

This state should:
1. Not add the source to the list as if real content was retrieved
2. Show a clear, specific message explaining what happened and why
3. Offer actionable recovery options: upload a PDF, paste the content directly, retry, or (as a future capability) connect an authorized account

![Proposed auth-required dialog](../mockups/proposed-auth-required-state.svg)
*Low-fidelity wireframe of the proposed state. See docs/02-feature-proposal.md for the full design and microcopy rationale.*

The detection logic can be layered cheaply:
- **First:** check whether following the URL's redirect chain landed on a different host or path than the one requested (the most common case, very cheap to detect)
- **Then:** for same-host 200 responses (an SSO interstitial that returns a success status code), check for structural signals — password input fields, common title patterns, a near-zero ratio of unique content to boilerplate text
- **Finally:** for genuinely ambiguous cases, a lightweight classification pass — potentially piggybacking on the same model call that already generates the Source Guide summary accurately

Longer-term, a "Connected Sources" feature — letting users pre-authorize NotebookLM to access specific services via OAuth, starting with other Google-owned properties — would be the most complete answer. But the immediate trust gap doesn't require that. It can be fixed independently, at lower cost, with faster impact.

---

### What I took away from this

The most interesting part of this exercise wasn't discovering that NotebookLM can't access private pages. That's expected and documented. What surprised me was that the product's own classification machinery already knows when it's looking at a login page — and that knowledge isn't making it back to the user.

A bug that looks like success is harder to catch than one that looks like a failure. Auditing for it requires deliberately opening and reading every source you add, which most users have no reason to do. And for an AI product built specifically on source-grounded answers, an invisible source is a meaningful trust problem.

I wrote this proposal both as a genuine attempt to flag something worth fixing, and as a way of practicing structured product thinking while I work toward my cloud engineering certification. The full write-up is at the GitHub link below.

If you're working on NotebookLM — or if this kind of analysis is something you find useful for your own product work — I'd be happy to hear your thoughts.

---

**Full proposal:** [github.com/Bitguy07/notebooklm-auth-source-ux](https://github.com/Bitguy07/notebooklm-auth-source-ux)
PRD · UX proposal with wireframes · Engineering RFC · Reproduction evidence

*Connect on LinkedIn: [linkedin.com/in/mr-yunus-3300492b3](https://www.linkedin.com/in/mr-yunus-3300492b3)*

---

> **Image placement summary (for Medium's editor):**
> 1. **Header image:** `mockups/current-state-inconsistency.svg` as PNG — upload as the story thumbnail
> 2. **After "Same URL. Same product.":** embed the SVG above (or its PNG export) — caption as shown
> 3. **After "The detail that sealed it":** embed `evidence/05-source-guide-identifies-login-page.png`
> 4. **After "A proposed fix":** embed `mockups/proposed-auth-required-state.svg` as PNG
