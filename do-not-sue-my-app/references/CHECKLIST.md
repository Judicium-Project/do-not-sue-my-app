# Audit checklist

Each item has a pass criterion. Report every item as pass, fix, decision, or n/a.

## Privacy and data

1. Privacy policy exists, is linked from every page footer, and matches what the code collects. Pass: policy names each data type, purpose, legal basis, recipients, retention, and user rights.
2. Data minimization: every collected field has a stated purpose. Pass: no field is collected "just in case". Remove or ask about fields with no purpose.
3. Consent for non-essential data use is opt-in before collection where required (EU, UK, and similar regimes). Pass: nothing non-essential runs before a yes.
4. Forms collecting personal data show a purpose statement next to the field or submit button. Pass: a plain sentence and a link to the privacy policy.
5. Data export: users can download their own data in a common format. Pass: a working export, or a documented request path with a stated response time.
6. Data deletion: users can delete their account and data. Pass: a working delete, with backups and third parties addressed in the policy.
7. Retention: the policy states how long each category is kept. Pass: no indefinite retention without a reason.
8. Data sharing and sale: the policy states whether data is sold or shared for targeted advertising. Pass: an opt-out is offered where required (for example, "Do Not Sell or Share" for CCPA-covered businesses).
9. Children: if under-13 or under-16 users are possible, age handling is defined. Pass: age gate in sign-up, parental consent flow where needed, and a lawyer review item. Otherwise n/a.
10. AI training: user data is not used to train models without explicit consent. Pass: the policy and settings say so, and the code has no training pipeline on user content unless opted in.

## Cookies and tracking

11. Cookie banner exists when non-essential cookies or similar tech are used. Pass: banner appears before non-essential loads.
12. Accept and reject buttons have equal visual weight and equal steps. Pass: reject takes one click, same as accept.
13. No pre-ticked boxes for non-essential categories. Pass: all off until chosen.
14. No trackers or scripts load before consent. Pass: network check shows no analytics, pixel, or replay requests before a choice. Gate them in code.
15. Consent can be changed later. Pass: a visible link or settings control.
16. Cookie policy exists and lists each cookie or tech, its purpose, its duration, and its provider.
17. Session replay is off, or every input is masked and replay is disabled on login, payment, and health pages.
18. Analytics configuration: IP anonymization where available, no personal identifiers sent in events, and the policy describes it.

## Third parties

19. Every SDK, embed, font, and script is listed with the data it receives. Pass: a list exists in the repo or docs.
20. Third-party embeds (maps, video, social, chat, ads) do not load before consent where they set cookies or send data. Pass: placeholder until consent.
21. Subprocessor list is published. Pass: a page or doc names each processor, its purpose, and location.
22. A DPA is offered to business customers. Pass: a DPA template is available and linked from the terms.
23. Transfers outside the EU or UK have a stated transfer mechanism. Pass: named mechanism, or a decision item.

## Security

24. No secrets, API keys with write access, or service-role keys in client code or the public repo. Pass: grep shows none, and keys come from environment variables.
25. Authentication on every privileged route and action. Pass: server-side check, not only a hidden button.
26. Authorization checked per object, not only per login. Pass: users cannot read or change other users' records.
27. Input validated and sanitized. Pass: server-side validation, and output escaped to prevent XSS.
28. SQL injection protected by parameterized queries or the ORM. Pass: no string-built queries.
29. CSRF protection on state-changing forms, and CORS set to specific origins. Pass: tokens or same-site cookies, and no wildcard origin with credentials.
30. Secure cookies: HttpOnly, Secure, SameSite. Pass: set on session cookies.
31. HTTPS in production with HSTS. Pass: config shows it.
32. Security headers: Content-Security-Policy, X-Content-Type-Options, Referrer-Policy, frame protection. Pass: set in config or middleware.
33. Rate limits on sign-up, login, password reset, and any expensive endpoint. Pass: limit configured.
34. File uploads: type and size checked, stored outside the web root or in a private bucket, and not executed. Pass: checks in code.
35. Debug mode off in production, and no stack traces shown to users. Pass: config.
36. Error handling does not silently swallow errors. Pass: errors logged and handled, with a user-facing message.

## Accessibility (WCAG 2.2 AA)

37. Every meaningful image has alt text. Decorative images use empty alt. Pass: checked by a scan or by reading.
38. Body text contrast is at least 4.5:1. Large text and UI component boundaries are at least 3:1. Pass: measured.
39. Every interactive control works with keyboard alone, in a logical order. Pass: tabbed through each page.
40. Visible focus indicator on every focusable element. Pass: visible in default and dark modes.
41. Skip link to main content. Pass: first focusable element, works.
42. One h1 per page and a logical heading order. Pass: no skipped levels used for styling.
43. Form fields have visible labels, errors are described in text, and required fields are marked in text. Pass: labels are associated with inputs.
44. Videos have captions. Audio has transcripts. Pass: captions present.
45. Page language set in the html element. Pass: lang attribute present.
46. Screen readers can use dynamic content: live regions for status and error messages, and modals trap focus and return it on close. Pass: tested with a screen reader or equivalent markup check.
47. Touch targets at least 24 by 24 CSS pixels (WCAG 2.2 criterion 2.5.8). Pass: measured.
48. Motion respects prefers-reduced-motion. Pass: animations disabled or reduced when set.
49. Links have descriptive text, not "click here". Pass: link text makes sense out of context.
50. No content flashes more than three times per second. Pass: none present.

## Subscriptions and payments

51. Price shown before checkout, including tax or fee notes where applicable. Pass: visible next to the subscribe button.
52. Auto-renewal disclosed before checkout: that it renews, the period, the price, and how to cancel. Pass: text next to the button, not only in terms.
53. Cancel online. Pass: a cancel button or flow in the account, with no phone-only process.
54. No hidden fees. Pass: every charge shown before confirmation.
55. No dark patterns: no pre-checked add-ons, no confusing double negatives, no guilt-trip buttons, and no hard-to-find cancel. Pass: reviewed.
56. No fake countdown timers or fake scarcity. Pass: removed.
57. Refund policy exists if any payment is taken. Pass: linked from checkout and footer.
58. Shipping policy exists if physical goods are sold. Pass: linked and stated at checkout.

## Marketing and messaging

59. Every marketing email has a working unsubscribe link. Pass: link works, and removes the address from marketing lists within the stated period.
60. Marketing email requires opt-in where the law requires it. Pass: opt-in recorded.
61. Consent records are stored for opt-ins. Pass: timestamp and source saved.
62. No SMS, WhatsApp, or call outreach without written consent records. Pass: no send path without a consent record. Otherwise decision item.
63. Form consent checkboxes are not pre-ticked, and they are specific (one purpose per box). Pass: checked.

## Copy and claims

64. No fake reviews, testimonials, or user counts. Pass: every claim traces to a real source the user confirmed.
65. No unsupported stats or benchmarks. Pass: sources or removal.
66. No SOC 2, ISO, HIPAA, or similar claims unless the user holds them. Pass: removed or confirmed.
67. No uptime or SLA promises unless the user has an SLA. Pass: removed or confirmed.
68. No customer logos or company names without written permission. Pass: removed or permission on file.
69. Business details shown: legal name, address, contact, and company number where the law requires it. Pass: present in footer or imprint, with placeholders filled from user input.
70. Imprint or legal notice page where required (for example, Germany). Pass: present if the user is in a jurisdiction that requires it.

## Licenses and IP

71. Package licenses checked for compatibility with the project. Pass: a list of each dependency and its license, with incompatible ones flagged.
72. Fonts: licensed for web use, self-hosted, and the license terms checked. Pass: font files in the repo with license files.
73. Images: stock or user images are licensed, with the license recorded. Pass: a credits or license file exists. Unlicensed images replaced.
74. Copyright notice and DMCA contact published if user content is hosted. Pass: DMCA page or notice exists. Note the DMCA agent must be registered separately.

## Terms

75. Terms of service exist and are accepted by a clickwrap checkbox that is not pre-ticked. Pass: checkbox present at sign-up or checkout, linked to the terms.
76. Liability cap and disclaimers are drafted with a note that enforceability depends on jurisdiction. Pass: drafted and flagged.
77. Uptime and availability language is accurate. Pass: no promise the user cannot keep.

## Other legal risks

78. Anything the skill cannot assess goes here as a decision item with a plain description.
