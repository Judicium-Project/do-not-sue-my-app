# do-not-sue-my-app

A skill for Claude that reviews a web app or site before launch and fixes or drafts what it can: privacy and cookie disclosures, consent flows, security basics, accessibility (WCAG 2.2 AA), subscription and payment rules, third-party code and license checks, and the policy pages most apps need.

It works with any stack. Supabase has its own reference. Framework examples cover plain HTML/JS, React, and Next.js.

## What it does

- Asks what your app does before deciding anything: who uses it, whether it takes payments, whether kids can sign up, which countries your users are in.
- Audits the code and content against a checklist and reports each item as pass, fix, or needs-decision.
- Makes the code fixes directly (cookie consent, tracker gating, alt text, contrast, keyboard access, RLS, unsubscribe links, and more).
- Drafts policy pages from templates with placeholders. Nothing is filled in with made-up company details.
- Flags legal risks it cannot resolve in code and says who should handle them.

## What it does not do

- It does not give legal advice and does not replace a lawyer. Have one review the policies, terms, and any COPPA or age-consent flow before launch.
- It does not register a DMCA agent. You do that yourself with the US Copyright Office.
- It does not make your app compliant on its own. It reduces risk. It cannot guarantee that no one sues you.
- It will not claim certifications (SOC 2, ISO), uptime, customer logos, reviews, or statistics that you have not confirmed.

## Install

Upload `do-not-sue-my-app.skill` in the Claude app under Skills, or copy the `do-not-sue-my-app/` folder into your skills directory for Claude Code.

Then ask: "/do-not-sue-my-app" or "make my app safe to launch".

## Layout

```
do-not-sue-my-app/
  SKILL.md                      entry point and workflow
  references/
    checklist.md                full audit list with pass criteria
    code-fixes.md               framework-neutral fixes with React and Next.js examples
    supabase.md                 row-level security and related steps
    templates/
      privacy-policy.md
      cookie-policy.md
      terms-of-service.md
      refund-policy.md
      shipping-policy.md
      dpa.md
      subprocessors.md
      dmca-notice.md
```

## License

Source-available under the Judicium-Project Attribution License (JP-A) 1.0. See `LICENSE.md`. It is not an open source license.

Generated output for your own project belongs to you. Redistributing the skill itself, or selling it as a product, is covered in the license.

---

Not legal advice. 
