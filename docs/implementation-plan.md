# Implementation Plan

## Phase 1: Project Scaffold

Create the following structure:

```text
extension/
  manifest.json
  background.js
  content.js
  popup.html
  popup.js
  popup.css
  banner.css
  data/
    brands.json
backend/
  package.json
  server.js
test-pages/
  safe-login.html
  suspicious-verification.html
  dangerous-paypal-clone.html
docs/
  product-spec.md
  signal-schema.md
  url-scoring.md
  llm-prompt.md
  decision-ui-plan.md
  implementation-plan.md
```

## Phase 2: Content Signal Collector

Implement `extension/content.js`:

- Extract page metadata.
- Extract URL-derived raw values.
- Extract form metadata without reading values.
- Extract link summary.
- Extract visible text sample.
- Detect login, payment, OTP, verification, urgency, and security language.
- Detect brand tokens from title, text, image alt text, and hostname.
- Send signals to the background service worker.
- Receive final verdict and render or remove banner.

## Phase 3: URL Rule Scorer

Implement URL scoring in `extension/background.js` or a separate module if bundling is introduced later.

Requirements:

- Score all rules from `docs/url-scoring.md`.
- Return triggered rules with ids, points, and messages.
- Cap score at 100.
- Keep the scorer deterministic and unit-testable.

## Phase 4: Backend LLM Proxy

Implement `backend/server.js`:

- Expose `POST /analyze`.
- Validate incoming page signal JSON.
- Build the prompt from `docs/llm-prompt.md`.
- Call the configured LLM provider.
- Validate JSON response shape.
- Return normalized analysis.

Environment variables:

```text
PORT=8787
OPENAI_API_KEY=...
OPENAI_MODEL=...
```

## Phase 5: Decision Layer

Implement final verdict calculation:

- Convert LLM verdict to numeric risk.
- Combine with URL score.
- Apply local adjustments.
- Return final result object.
- Store latest tab result for popup access.

## Phase 6: UI

Implement:

- In-page banner for suspicious and dangerous verdicts.
- Popup for current tab result.
- Loading, unavailable, safe, suspicious, and dangerous states.

## Phase 7: Test Pages

Create local test pages:

- `safe-login.html`: brand/domain-consistent login page.
- `suspicious-verification.html`: urgency and verification language, but no clear brand impersonation.
- `dangerous-paypal-clone.html`: brand mismatch, credential form, and deceptive language.

## Phase 8: Validation

Manual validation:

- Load unpacked extension in Chrome.
- Start local backend proxy.
- Open each test page.
- Confirm the expected verdict appears.
- Confirm input values are never read or sent.
- Confirm popup matches the latest tab result.
- Confirm extension behaves gracefully when backend is offline.

## Initial Implementation Order

1. Scaffold extension and backend directories.
2. Implement content signal collection.
3. Implement URL scorer.
4. Implement mock LLM mode for local development.
5. Implement banner and popup UI.
6. Implement backend proxy.
7. Wire real LLM provider.
8. Add test pages and manual verification notes.

