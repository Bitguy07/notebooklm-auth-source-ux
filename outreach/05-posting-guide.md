# Posting Guide: Strategy, Order, Timing, and Visibility

> This guide tells you exactly what to do, in what order, and why. Follow the sequence —
> each step builds on the one before it. Skipping ahead reduces the overall impact.

---

## Why sequence matters

The GitHub repository is the anchor for everything else. Every platform you post on links
back to it. If that repo isn't live yet, the links in your articles go nowhere. Do the GitHub
step first, always.

The NotebookLM feedback form is the most direct path to the team that can act on this —
send it while the repo is live but before you start getting public attention, so the team's
first encounter with this is through their own feedback channel, not someone forwarding
them a tweet.

Public posts come after both of those are done.

---

## Step-by-step posting order

### Step 1 — Publish the GitHub repository

**Do this first. Everything else links here.**

1. Create a new public repository at [github.com/Bitguy07](https://github.com/Bitguy07)
2. Name it exactly: `notebooklm-auth-source-ux`
3. Upload in this order so the README renders correctly from the start:
   - Upload the `evidence/` folder first (images must exist before the README references them)
   - Upload the `mockups/` folder
   - Upload the `docs/` folder
   - Upload `README.md` last — GitHub will render it as the landing page automatically
   - Upload the `outreach/` folder
4. Add these repository topics (the tags under the repo name) — they improve search discoverability:
   `notebooklm`, `google`, `ux-research`, `product-management`, `product-design`, `bug-report`, `ux-bug`, `google-ai`, `feature-proposal`
5. Check that the SVG wireframes render correctly in GitHub's preview before going live.
   If they don't, export them as PNGs using any SVG viewer (browser → File → Print → Save as PDF, or use Inkscape free).
6. Pin this repository to your GitHub profile so it appears at the top of your page.

**Time:** ~30 minutes

---

### Step 2 — Submit NotebookLM in-product feedback

**Do this second, on the same day as Step 1, after the repo is live.**

1. Open [notebooklm.google.com](https://notebooklm.google.com)
2. Click the **?** (Help) icon — usually at the bottom-left
3. Select **"Send feedback"**
4. Paste the text from `outreach/01-notebooklm-feedback.md`
5. Attach these 5 screenshots from your `evidence/` folder:
   - `02-method-a-site-prefix-failed-red.png`
   - `03-method-b-add-source-dialog.png`
   - `04-method-b-source-added-no-warning.png`
   - `05-source-guide-identifies-login-page.png`
   - `06-scraped-content-signin-options.png`
6. Submit.

> The in-product feedback channel is read by the product team. This is not the same
> as posting publicly. Sending through this channel first is both the most direct route
> and the most professional one — you're going to the right people before making the
> issue public.

**Time:** ~15 minutes

---

### Step 3 — Publish the X thread

**Publish 1–2 days after the repo goes live. Do not rush this step.**

Waiting 1–2 days gives you time to verify the repo looks correct with fresh eyes.

Detailed instructions in `outreach/04-x-thread.md`. Key points:
- Post Tuesday–Thursday, 9–11 AM IST for maximum IST tech audience reach
- Post all 8 tweets in one sitting as a continuous reply chain
- Retweet your own thread 4 hours later to catch a second audience wave

**Accounts to tag in tweet 1:** @NotebookLM, @Google, @GoogleAI

> With fewer than 10 followers currently, don't expect high organic reach right away
> from X alone. The main value here is searchability: tweets with specific product
> names (`NotebookLM`), reproducible URLs, and screenshot evidence are indexed and
> can surface when someone Google-searches the bug or the product name. Tag the
> official accounts — some product teams do monitor mentions — but the main value
> of the X thread is long-term discoverability, not immediate virality.

**Time:** ~20 minutes

---

### Step 4 — Publish the Medium article

**Publish 2–3 days after the X thread.**

Detailed instructions in `outreach/03-medium-article.md`. Key points:
- Publish first under your own profile at [medium.com/@mryunus2849855](https://medium.com/@mryunus2849855)
- After publishing, submit to **UX Collective** (largest UX publication on Medium, accepts pitches from new writers — go to their homepage, find the "Submit to UX Collective" link) and/or **Better Programming** (tech-focused, also open to external contributors)
- Getting accepted by a publication can multiply your readership 10–50× vs. self-publishing alone — it's worth the extra step

**Time:** ~1 hour including publishing and publication submission

---

### Step 5 — Publish the LinkedIn article

**Publish 1–2 days after the Medium article.**

Detailed instructions in `outreach/02-linkedin-article.md`. Key points:
- Use LinkedIn's **Write Article** feature (under the "Start a post" area → click "Write article") — this is different from a regular post
- Articles are indexed by Google and can surface in search results; regular posts generally aren't
- Export `mockups/current-state-inconsistency.svg` as a PNG and set it as the featured image
- After publishing, share the article URL as a regular LinkedIn post with a 2–3 line summary and the hashtags `#ProductManagement #UXDesign #NotebookLM #GoogleAI`

> With few connections currently, the LinkedIn article's value is less about organic reach
> right now and more about having a professional, polished, searchable artifact attached
> to your profile that a recruiter or hiring manager will find when they look you up.
> The article lives permanently on your profile and doesn't decay the way a post does.

**Time:** ~30 minutes

---

## How to maximize the chance that Google engineers or PMs notice this — ethically

There is no way to force a company to see a proposal from outside. These are realistic,
ethical ways to improve the probability.

**What works:**
- Submitting through the official in-product feedback channel (Step 2). This is the legitimate path. Do this.
- A well-structured, evidence-first GitHub repository. Recruiters and engineers search GitHub. Product repos with reproducible evidence, clear documentation, and wireframes stand out.
- X tags on @NotebookLM and @GoogleAI. Some product teams monitor these. Not guaranteed, but costs nothing.
- Medium articles submitted to publications. UX Collective and Better Programming articles regularly get read by people inside product companies.
- LinkedIn search. Google recruiters actively search LinkedIn. Your published article, your GitHub link in your profile, and the repo topics all improve your searchability.

**What doesn't work (and to avoid):**
- Sending cold emails to specific Google employees. Don't do this — it reads as intrusive, and even if one person sees it, it doesn't reach the right team.
- Reposting the same content repeatedly to game engagement. It signals low quality and risks being muted or filtered.
- Claiming the proposal is guaranteed to be implemented or that you've identified a "critical" or "dangerous" bug beyond what the evidence actually supports. Keep the framing honest — this is a UX trust issue, not a security vulnerability.
- Framing any of this as "I have a great idea, hire me." Let the quality of the work carry that signal on its own. The right readers will draw their own conclusion.

**The realistic timeline:**
Most external product proposals don't get a direct response. That's normal, not a failure. The value of doing this work is cumulative: each proposal you publish, structured like a professional document with real evidence, is a portfolio piece that gets more valuable as you build up a body of them. One proposal might get noticed. A repository of 10 well-documented proposals is a portfolio.

---

## Platform-by-platform summary

| Platform | File | When | Primary value |
|---|---|---|---|
| **GitHub** | `README.md` + all docs | **First** — everything else links here | Permanent, searchable portfolio anchor |
| **NotebookLM feedback** | `01-notebooklm-feedback.md` | Same day as GitHub | Reaches the actual team directly |
| **X thread** | `04-x-thread.md` | 1–2 days later | Searchability, chance of team discovery |
| **Medium article** | `03-medium-article.md` | 2–3 days after X | SEO reach, publication amplification |
| **LinkedIn article** | `02-linkedin-article.md` | 1–2 days after Medium | Recruiter/PM visibility, profile anchor |

---

## Updating this repo over time

If the NotebookLM team ships a fix — or if the behavior changes in any version update — add
a `UPDATES.md` file to the repo noting the change and when you observed it. This demonstrates
that you follow up on your own work, which is itself a positive signal for a product or
engineering role.

If you write more product proposals in the future, create a new top-level repository for
each one and link them to each other, or create a single index repository that lists all
your proposals with one-line summaries. Over time, that index becomes your public portfolio.
