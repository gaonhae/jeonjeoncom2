# LLM-Based Phishing Detection Chrome Extension Product Spec

## Goal

Build a Chrome extension that detects likely phishing pages by combining URL risk signals with structured page-content signals and an LLM judgment.

The extension should warn users when a visited page appears to imitate a legitimate brand and attempts to collect login, payment, account verification, OTP, or other sensitive information.

This project is not a block-list matcher. Block lists or allow lists may be used only as supporting test data or low-weight context.

## User Problem

Users can be tricked by pages that look similar to legitimate login, checkout, or verification pages. URL-only detection misses many attacks, while content-only detection can confuse legitimate login pages with phishing pages. A useful browser extension should evaluate both the address and the page structure.

## MVP Scope

The MVP includes:

- Manifest V3 Chrome extension.
- Content script that extracts structured page signals.
- Rule-based URL risk scoring.
- LLM-based page risk classification.
- Final decision layer combining URL and LLM signals.
- Warning banner for suspicious and dangerous pages.
- Popup summary for the current tab.
- Local backend proxy for LLM API calls.
- Test pages for safe, suspicious, and dangerous examples.

The MVP excludes:

- Reading or transmitting user-entered input values.
- Full raw HTML upload.
- Real-time packet inspection.
- Automatic page blocking or redirecting.
- Large-scale model training.
- Production-grade threat intelligence feeds.

## Target Verdicts

The system returns one of three verdicts:

- `safe`: No obvious phishing indicators.
- `suspicious`: Some meaningful risk signals exist, but the evidence is not strong enough for a high-risk warning.
- `dangerous`: Strong evidence suggests the page may be impersonating a brand or collecting sensitive data fraudulently.

## High-Level Architecture

```text
Visited page
  -> content script
  -> structured page signal JSON
  -> background service worker
  -> URL rule scorer
  -> backend LLM proxy
  -> LLM JSON verdict
  -> decision layer
  -> banner UI and popup UI
```

## Chrome Extension Components

### Content Script

Responsibilities:

- Read safe DOM metadata from the current page.
- Extract form, link, text, title, image alt, and brand-related signals.
- Never read `input.value`, `textarea.value`, cookies, local storage, or session storage.
- Send structured signals to the extension background service worker.

### Background Service Worker

Responsibilities:

- Receive page signals from the content script.
- Compute URL rule score.
- Call the backend LLM proxy.
- Merge URL and LLM results.
- Store the latest result per tab.
- Send warning state back to the content script and popup.

### Popup

Responsibilities:

- Show the current tab verdict.
- Show final score, URL score, LLM confidence, and one-line reason.
- Show a compact list of triggered risk signals.

### Warning Banner

Responsibilities:

- Show an in-page warning for `suspicious` and `dangerous` verdicts.
- Use severity-specific color, title, and reason.
- Allow dismissal for the current page.

### Backend LLM Proxy

Responsibilities:

- Hold the LLM API key outside the extension.
- Receive structured page signals only.
- Build or validate the LLM prompt.
- Return strict JSON to the extension.

## Security And Privacy Requirements

- Do not collect typed user input.
- Do not send raw full-page HTML by default.
- Limit visible text samples to a fixed maximum length.
- Strip scripts, styles, and hidden content from text extraction.
- Store only the latest analysis result unless explicit logging is enabled for development.
- Keep all API keys outside the extension package.
- Treat LLM output as untrusted and validate its JSON shape before use.

## Key References

- Chrome Manifest: https://developer.chrome.com/docs/extensions/reference/manifest
- Content scripts: https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts
- Message passing: https://developer.chrome.com/docs/extensions/develop/concepts/messaging
- Extension service workers: https://developer.chrome.com/docs/extensions/develop/concepts/service-workers

