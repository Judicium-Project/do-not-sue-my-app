---
name: do-not-sue-my-app
description: Review and prepare a web app or website before launch to reduce legal and compliance risk. Use whenever the user is building, shipping, or auditing an app or site, especially a vibecoded one, and mentions avoiding lawsuits, privacy policies, cookie banners, GDPR, CCPA, COPPA, accessibility, WCAG, terms of service, refunds, subscriptions, auto-renewal, trackers, consent, or "is my app safe to launch". Also use for the command /do-not-sue-my-app. When triggered, ask the intake questions first and wait for answers before editing any file or drafting any document. Covers privacy and cookie disclosures, consent flows, security basics, accessibility, subscription and payment rules, third-party SDK and license checks, and policy drafts.
---

# do-not-sue-my-app

Reduce legal and compliance risk in an app before launch. Find what the app does, check it against the checklist, fix what code can fix, draft what needs a document, and flag what needs a lawyer.

Not legal advice. This skill does not replace a lawyer. Say so once at the start of a session that produces policy text, and once at the end.

## Workflow

Work through these stages in order. Do not skip the intake.

### 1. Intake

This stage is a hard gate. When the skill is triggered, the first reply asks the questions below and waits. Do not read, edit, or create any file, and do not draft any document, until the user has answered or chosen to skip.

Ask these first, in one message, grouped:

Legal scope (ask every time):
- COPPA: will children under 13 use the app, or can they sign up? Does the app collect data from anyone under 13? If yes, the skill stops code changes to the sign-up flow and flags it for a lawyer.
- Age gate: should the sign-up flow ask for age or date of birth? Which minimum age applies, and where are users located?
- Company names: what is the legal company name, trading name, address, and contact email to use in the policies and footer? Leave blank if unknown, and the skill will use placeholders.
- SOC 2, ISO, uptime, or SLA: do you hold any certification or have a written uptime commitment? If not, the skill will remove those claims from the copy and will not add them.

App facts (ask only what is missing from the prompt):
- What the app does, and what data it collects (accounts, email, payments, uploads, analytics, location, health, children's data).
- Who the users are: consumers, businesses, or both.
- Countries where users are: EU or UK, US states, Brazil, other.
- Payments: none, one-time, subscription, marketplace, or physical goods with shipping.
- Stack and hosting: framework, database (Supabase, Postgres, Firebase, other), auth provider, analytics, email tool, session replay, ad or pixel tools.
- Whether the repo is private or public.

If the user says "skip", "you decide", or gives no answer to a question, record it as unknown. Every item that depends on an unknown becomes a decision item, with the reason. Do not assume a company name, a certification, an age, or a country.

If the user's first message already answers a question, do not ask it again. Ask only what is missing.

### 2. Audit

Read the code and content. Use `references/checklist.md` as the list. For each item, report one of:
- pass: already correct, with the file and line that shows it
- fix: changed now (say what changed and where)
- decision: needs the user's answer or a lawyer
- n/a: does not apply to this app, with the reason

Read existing files before editing them. Do not rewrite working code for style. Do not add comments to code.

### 3. Fix in code

Apply fixes from `references/code-fixes.md`. Use the framework the project already uses. Priority order:

1. Trackers and scripts must not load before consent (analytics, pixels, session replay, chat widgets, ad SDKs).
2. Cookie banner with equal-weight accept and reject buttons, no pre-ticked boxes, and a way to change the choice later.
3. Session replay off, or all inputs masked, and no replay on login, payment, or health pages.
4. Data security: no secrets in client code, RLS on every table if Supabase is used (see `references/supabase.md`), auth checked on every privileged action, HTTPS, secure cookies, rate limits on sign-up, login, and password reset.
5. Account and data rights: export own data, delete account, cancel subscription online.
6. Subscriptions: price and cancel method shown next to the subscribe button, auto-renewal disclosed before checkout, no countdown timers that reset, no hidden fees, no pre-selected add-ons.
7. Marketing email: unsubscribe link in every marketing message, and no marketing email without opt-in where the law requires it.
8. Accessibility to WCAG 2.2 AA: alt text, labeled form fields, contrast of at least 4.5:1 for body text and 3:1 for large text and UI, keyboard access to every control, visible focus, skip link, one h1, logical heading order, captions on videos, and no screen-reader dead ends.
9. Copy: remove fake reviews, fake stats, unconfirmed certifications, uptime promises, and customer logos without written permission.
10. Licenses: check package licenses for compatibility with the project's license, and check font and image licenses. Self-host fonts. Replace unlicensed images.
11. Third parties: list every SDK, embed, and script. Note what data each one receives. Remove the ones not used.

Ask before deleting any feature, file, or dependency.

### 4. Draft documents

Use `references/templates/`. Fill placeholders only with facts the user gave. Leave `[PLACEHOLDER]` where a fact is missing, and list the missing facts at the end.

Documents:
- privacy-policy.md: required in most places where personal data is collected.
- cookie-policy.md: required if cookies or similar technologies are used.
- terms-of-service.md: include a liability cap only with a note that its enforceability depends on jurisdiction, and that consumer contracts in the EU and some US states may limit it. Include a clickwrap acceptance checkbox that is not pre-ticked.
- refund-policy.md: required if money is taken.
- shipping-policy.md: required if physical goods are sold.
- dpa.md and subprocessors.md: offer the DPA to business customers. Publish the subprocessor list.
- dmca-notice.md: for platforms that host user content. Note that the DMCA agent must be registered with the US Copyright Office separately.

Every draft ends with the same note: review by a qualified lawyer before publishing.

### 5. Flag what cannot be done in code

Report these as decisions, with the reason:
- COPPA or any child-directed flow. If the app is for under-13s or collects their data, stop before launch and get a lawyer. The skill can add an age gate and block sign-up for under-13 users, but the legal design needs review.
- Age verification requirements, which vary by country and by content type.
- Written consent for texts or calls. This is a consent and TCPA question, not only a code rule. Do not send SMS or calls without records of consent.
- DMCA agent registration with the US Copyright Office.
- Liability caps and disclaimers, whose enforceability depends on the jurisdiction.
- SOC 2, ISO, or other certifications. Do not claim them unless the user has them.
- Any use of customer logos or testimonials.
- Any data transfer outside the EU or UK, which needs a transfer mechanism.

### 6. Report

End with a short report:
- counts of pass, fix, decision, and n/a
- the list of files changed
- the list of documents drafted, with the placeholders still open
- the decisions and lawyer items, in priority order

Keep the report plain. Do not praise the app. Do not claim the app is compliant. Say what was checked and what was not.

## Rules

- Do not invent company names, addresses, contact emails, registration numbers, or any other fact.
- Do not state a legal conclusion as certain. Say "likely required" or "may be required" with the law named.
- Do not remove features, files, or dependencies without asking.
- Do not add comments to code.
- Do not use emojis in code, documents, or the report.
- Read a file before changing it. Change only the lines that need to change.
- When a fix would change how the app works for users, ask first.

## References

- `references/checklist.md`: full audit list, with the pass criteria for each item. Read it at stage 2.
- `references/code-fixes.md`: framework-neutral fixes with React and Next.js examples. Read it at stage 3.
- `references/supabase.md`: RLS and related steps. Read it when the stack includes Supabase.
- `references/templates/`: policy drafts with placeholders. Read the one you need at stage 4.

Not legal advice. Consult a lawyer before launch.
