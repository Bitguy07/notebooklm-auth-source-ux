# NotebookLM Direct Feedback Submission

> **How to submit:** Open NotebookLM → click the **?** (Help) icon, bottom-left → choose
> **"Send feedback"** → paste the text below into the feedback field → attach screenshots
> from the `evidence/` folder in the order listed → submit.
>
> This is the highest-priority channel. The NotebookLM product team actively reads
> these submissions. Send this before anything else.

---

## Text to paste (keep under the character limit — trim at the dashed line if needed)

**Subject / Title field (if shown):**
Website URL import silently replaces requested content with login page — no error shown

---

**Feedback body:**

**Summary**
When a URL that requires authentication is added through "Add sources → Website and YouTube URLs," NotebookLM imports the site's sign-in page without showing any error. The source appears in the Sources list looking fully successful, identical in every way to a correctly imported source. The problem is only discoverable by manually opening the source and reading its content.

**Steps to reproduce**

1. Open any NotebookLM notebook.
2. Click Add sources → Website and YouTube URLs.
3. Paste this URL (requires Google Skills Boost sign-in):
   `https://www.skills.google/paths/11/course_templates/50/labs/619752`
4. Click Insert.

**Current behavior**
The source is added to the Sources list with a standard checked appearance and no error indicator of any kind. Opening it reveals the page title is "Sign in | Google Skills" and the entire content consists of the site's authentication form, legal boilerplate, a language switcher, and an encoded token string — no actual lab content.

Notably, NotebookLM's own auto-generated Source Guide correctly identifies the imported page as a login interface. That classification exists but never reaches the Sources list as a warning for the user.

**Expected behavior**
NotebookLM should detect that the fetched page is an authentication wall rather than the requested content, and surface a distinct state — "Authentication required" — that:
- Does not add the source to the list as if it were successfully imported.
- Clearly explains that the requested page could not be accessed.
- Offers the user actionable next steps: upload a PDF, paste the content manually, or retry.

**Comparison with the search-based path**
The same URL, submitted via the "Search the web for new sources" field using a `site:` prefix, fails correctly: it is flagged in red with a visible "Upload failed" message. The problem is specific to the direct-paste Website path, which applies weaker or no content validation before accepting the fetched result.

**Why this matters**
NotebookLM is built on grounded answers cited to user-provided sources. A source that looks successfully added but contains only a login page silently undermines that promise. Users who don't manually inspect every source cannot know whether their question is being answered from the content they intended to provide, or from nothing meaningful at all.

**Screenshots attached**
- Screenshot A: Method A (site: search) — source flagged in red with error message [attach evidence/02-method-a-site-prefix-failed-red.png]
- Screenshot B: Method B dialog — URL pasted, no warning at this step [attach evidence/03-method-b-add-source-dialog.png]
- Screenshot C: Method B result — source added with no error indicator [attach evidence/04-method-b-source-added-no-warning.png]
- Screenshot D: Source Guide summary — correctly identifies login page [attach evidence/05-source-guide-identifies-login-page.png]
- Screenshot E: Imported content — sign-in form [attach evidence/06-scraped-content-signin-options.png]

**Proposed solution (detailed)**
A full write-up including a UX proposal with wireframes and an engineering RFC is available at:
[https://github.com/Bitguy07/notebooklm-auth-source-ux](https://github.com/Bitguy07/notebooklm-auth-source-ux)

Happy to provide additional details or clarification.
