# Page Signal Schema

## Purpose

The content script extracts a compact JSON object that describes phishing-relevant page features without collecting user-entered values.

## Schema

```json
{
  "page": {
    "url": "https://secure-paypa1-login.example.com/signin",
    "hostname": "secure-paypa1-login.example.com",
    "protocol": "https:",
    "title": "PayPal Login",
    "referrer": "",
    "language": "en",
    "hasMixedContentHints": false
  },
  "url": {
    "length": 49,
    "hostnameLength": 32,
    "subdomainCount": 2,
    "dotCount": 3,
    "hyphenCount": 2,
    "containsAtSymbol": false,
    "containsIpAddress": false,
    "containsPunycode": false,
    "usesHttps": true,
    "suspiciousKeywords": ["secure", "login"],
    "brandTokensInHostname": ["paypal"],
    "registeredDomain": "example.com"
  },
  "forms": [
    {
      "index": 0,
      "action": "https://example.com/submit",
      "actionHostname": "example.com",
      "actionIsExternal": false,
      "method": "post",
      "inputCount": 4,
      "passwordFieldCount": 1,
      "emailFieldCount": 1,
      "telFieldCount": 0,
      "hiddenFieldCount": 1,
      "hasPasswordField": true,
      "hasEmailField": true,
      "hasCardField": false,
      "hasOtpField": false,
      "submitText": "Log in",
      "autocompleteTokens": ["username", "current-password"]
    }
  ],
  "links": {
    "total": 18,
    "sameOrigin": 6,
    "external": 12,
    "emptyOrJavascript": 2,
    "externalHostnames": ["help.example.net"],
    "hasManyExternalLinks": true
  },
  "brandSignals": {
    "titleBrands": ["paypal"],
    "textBrands": ["paypal"],
    "imageAltBrands": ["paypal"],
    "hostnameBrandTokens": ["paypal"],
    "detectedBrands": ["paypal"],
    "domainBrandMismatch": true
  },
  "contentSignals": {
    "visibleTextSample": "PayPal account login. Verify your account to continue...",
    "visibleTextLength": 520,
    "hasLoginIntent": true,
    "hasPaymentIntent": false,
    "hasAccountVerificationIntent": true,
    "hasUrgencyText": true,
    "hasSecurityWarningText": true
  },
  "collectionMeta": {
    "collectedAt": "2026-06-24T00:00:00.000Z",
    "schemaVersion": "0.1.0"
  }
}
```

## Signal Definitions

### URL Signals

- `length`: Long URLs can hide the real host or create deceptive context.
- `subdomainCount`: Many subdomains can imitate trusted page paths.
- `dotCount`: Excessive dots often indicate deceptive nesting.
- `hyphenCount`: Multiple hyphens are common in brand impersonation domains.
- `containsAtSymbol`: `@` can obscure the real destination in URLs.
- `containsIpAddress`: Legitimate consumer login pages rarely use raw IP hosts.
- `containsPunycode`: Punycode may indicate lookalike internationalized domains.
- `suspiciousKeywords`: Words such as `login`, `verify`, `secure`, and `update` are common in phishing lures.
- `brandTokensInHostname`: Brand names in non-brand domains may indicate impersonation.

### Form Signals

- `hasPasswordField`: Credential capture intent.
- `hasEmailField`: Account identifier capture intent.
- `hasCardField`: Payment data capture intent.
- `hasOtpField`: Multi-factor code capture intent.
- `actionIsExternal`: Submitting sensitive forms to a different host is a strong risk signal.
- `hiddenFieldCount`: Hidden fields are normal, but many hidden fields can support suspicious scoring.

### Link Signals

- `external`: High external link counts can indicate copied or incomplete pages.
- `emptyOrJavascript`: Many inert links can indicate a fake static clone.
- `externalHostnames`: Useful for explaining form or link mismatches.

### Brand Signals

- `detectedBrands`: Brands inferred from title, visible text, image alt text, and hostname tokens.
- `domainBrandMismatch`: True when the page strongly references a known brand but the registered domain does not match that brand.

### Content Signals

- `hasLoginIntent`: Page asks the user to sign in.
- `hasPaymentIntent`: Page asks for payment, card, billing, or checkout details.
- `hasAccountVerificationIntent`: Page asks for account confirmation, reactivation, or verification.
- `hasUrgencyText`: Page uses urgency or account loss pressure.
- `hasSecurityWarningText`: Page references suspicious login, account lock, unusual activity, or security verification.

## Privacy Rules

The collector must not read:

- `input.value`
- `textarea.value`
- Password manager-filled values
- Cookies
- Web storage
- Full raw HTML

The collector may read:

- Input `type`, `name`, `id`, `placeholder`, `autocomplete`, and `aria-label`.
- Form `action` and `method`.
- Anchor `href`.
- Visible text samples after length truncation.
- Image `alt`, `title`, and accessible labels.

