# Code fixes

Framework-neutral patterns first. Use the project's own framework and conventions. Read each file before changing it.

## 1. Gate trackers behind consent

Load non-essential scripts only after an explicit yes. Store the choice, and do not load scripts on later visits unless the choice is yes.

Plain JavaScript:

```javascript
const CONSENT_KEY = "cookie-consent";

export function getConsent() {
  return localStorage.getItem(CONSENT_KEY);
}

export function setConsent(value) {
  localStorage.setItem(CONSENT_KEY, value);
  if (value === "accepted") loadNonEssentialScripts();
}

export function loadNonEssentialScripts() {
  const s = document.createElement("script");
  s.src = "https://example-analytics.invalid/script.js";
  s.async = true;
  document.head.appendChild(s);
}

if (getConsent() === "accepted") loadNonEssentialScripts();
```

Replace the URL with the real provider. Do not add a provider the project does not use.

React:

```jsx
import { useEffect, useState } from "react";

export function useConsent() {
  const [consent, setConsentState] = useState(null);

  useEffect(() => {
    setConsentState(localStorage.getItem("cookie-consent"));
  }, []);

  const setConsent = (value) => {
    localStorage.setItem("cookie-consent", value);
    setConsentState(value);
  };

  return { consent, setConsent };
}
```

Load the analytics script in an effect that runs only when `consent === "accepted"`.

Next.js: use the `next/script` component inside a conditional render, with `strategy="afterInteractive"`, and render it only when consent is accepted.

## 2. Cookie banner with equal choices

Both buttons have the same size, style, and position. Neither is pre-selected. No dark-pattern wording such as "No, I like paying more."

```html
<div role="dialog" aria-modal="false" aria-labelledby="cookie-title" class="cookie-banner">
  <p id="cookie-title">We use cookies for analytics. You choose.</p>
  <p><a href="/cookie-policy">Cookie policy</a></p>
  <div class="cookie-actions">
    <button type="button" class="btn">Reject non-essential</button>
    <button type="button" class="btn">Accept analytics</button>
  </div>
</div>
```

The banner must be reachable by keyboard and must not trap focus unless it is a modal. Add a settings link in the footer that reopens it.

## 3. Session replay

Disable replay on sign-up, login, payment, and account pages. Mask every input.

Generic rule: configure the replay tool to mask all inputs and text by default, and exclude the sensitive routes. The exact setting names depend on the provider, so check the provider's current documentation and do not guess the option names.

## 4. Alt text and images

Every meaningful image gets descriptive alt text. Decorative images get `alt=""`.

```html
<img src="/team.jpg" alt="Three team members at a whiteboard">
<img src="/divider.svg" alt="">
```

Do not write alt text that repeats the filename or says "image of".

## 5. Labeled form fields

```html
<label for="email">Email address</label>
<input id="email" name="email" type="email" autocomplete="email" required aria-describedby="email-hint">
<p id="email-hint">We use this to send your receipt.</p>
```

Error messages go in text next to the field and are announced to screen readers:

```html
<p id="email-error" role="alert">Enter an email address like name@example.com.</p>
```

## 6. Skip link and heading structure

```html
<a class="skip-link" href="#main">Skip to main content</a>
<main id="main" tabindex="-1">
  <h1>Page title</h1>
</main>
```

```css
.skip-link {
  position: absolute;
  left: -9999px;
}
.skip-link:focus {
  left: 1rem;
  top: 1rem;
  background: #fff;
  color: #000;
  padding: 0.5rem 1rem;
  z-index: 1000;
}
```

## 7. Focus visible

```css
:focus-visible {
  outline: 3px solid #1a4fd6;
  outline-offset: 2px;
}
```

Do not remove focus outlines with `outline: none` unless a visible replacement is added.

## 8. Contrast

Check text and UI against 4.5:1 (body text) and 3:1 (large text and component boundaries). Adjust the color values in the stylesheet, not in each component.

## 9. Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

## 10. Subscribe button with price and cancel note

Show the price, the renewal period, and the cancel method next to the button:

```html
<button type="submit" class="btn-primary">Subscribe for $9/month</button>
<p class="fine-print">Renews automatically each month at $9 until you cancel. Cancel any time in Account settings, Billing, Cancel subscription.</p>
```

Replace the example price and path with the app's real values.

## 11. Unsubscribe link in marketing email

Every marketing email template includes a visible unsubscribe link with a signed or tokenized URL, and the unsubscribe handler removes the address from marketing lists without requiring login.

```text
You are receiving this because you opted in to product updates.
Unsubscribe: {{unsubscribe_url}}
```

## 12. Account export and delete

Export: return the user's own records as JSON, scoped to the authenticated user. Delete: remove the account and its records, and queue deletion in backups and third-party tools as the privacy policy states. Do not delete without an explicit confirmation step.

## 13. Security basics

- secrets come from environment variables, and the repo contains an `.env.example` with empty values
- the `.gitignore` excludes `.env` files
- server routes check the session before any privileged action, and check the object owner before reading or writing
- rate limits on sign-up, login, and password reset

## 14. Consent checkbox for terms

```html
<label>
  <input type="checkbox" name="terms" required>
  I agree to the <a href="/terms" target="_blank" rel="noopener">Terms of Service</a>
</label>
```

The checkbox is not pre-ticked. The form does not submit without it.

## 15. Age gate (only after a decision)

Do not add an age gate until the user has decided the approach with a lawyer. If approved, ask for date of birth, not a yes/no checkbox, and do not store a birth date beyond what the decision requires.
