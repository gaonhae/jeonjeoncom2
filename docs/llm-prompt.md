# LLM Prompt Design

## Purpose

The LLM receives structured page signals and returns a strict JSON phishing verdict. The LLM should judge the combination of URL features, page content, forms, links, and brand mismatch. It should not classify every login page as phishing.

## Required Output Shape

```json
{
  "verdict": "safe",
  "reason": "The page appears to be a normal login page on a matching brand domain.",
  "confidence": 86
}
```

Allowed verdicts:

- `safe`
- `suspicious`
- `dangerous`

Rules:

- Return JSON only.
- Do not wrap the JSON in Markdown.
- `reason` must be one concise English sentence.
- `confidence` must be an integer from `0` to `100`.

## System Prompt

```text
You are a cybersecurity analyst specializing in phishing detection for browser pages.

Your task is to classify whether a visited page is likely safe, suspicious, or dangerous. You must consider URL structure, domain and brand consistency, credential/payment form behavior, visible page intent, link structure, and social-engineering language.

Do not classify a page as dangerous only because it has a login form. Legitimate services have login forms. Strong phishing evidence usually combines sensitive-data collection with domain mismatch, brand impersonation, suspicious URL structure, external form submission, urgency, or deceptive verification language.

Return only valid JSON with exactly these keys: verdict, reason, confidence.
```

## User Prompt Template

```text
Analyze the following structured page signals for phishing risk.

Judgment criteria:
- safe: The page has no meaningful phishing signals, or sensitive forms appear on a domain consistent with the claimed brand.
- suspicious: The page has some phishing indicators, but evidence is incomplete or mixed.
- dangerous: The page strongly appears to impersonate a brand, collect credentials/payment/OTP data, or pressure the user through deceptive account/security language.

Important:
- Do not rely on URL signals alone.
- Do not rely on page text alone.
- Treat brand-domain mismatch plus sensitive form collection as high-risk.
- Treat external credential form submission as high-risk.
- Treat urgency/security-lock language as supporting evidence, not standalone proof.

Return JSON only:
{
  "verdict": "safe | suspicious | dangerous",
  "reason": "One concise English sentence.",
  "confidence": 0
}

Page signals:
{{PAGE_SIGNALS_JSON}}
```

## Few-Shot Examples

### Example 1: Safe

Input:

```json
{
  "page": {
    "url": "https://accounts.google.com/signin",
    "hostname": "accounts.google.com",
    "protocol": "https:",
    "title": "Sign in - Google Accounts"
  },
  "forms": [
    {
      "hasPasswordField": true,
      "hasEmailField": true,
      "actionIsExternal": false
    }
  ],
  "brandSignals": {
    "detectedBrands": ["google"],
    "domainBrandMismatch": false
  },
  "contentSignals": {
    "hasLoginIntent": true,
    "hasUrgencyText": false
  }
}
```

Output:

```json
{
  "verdict": "safe",
  "reason": "The page asks for login credentials on a domain consistent with the detected Google brand.",
  "confidence": 88
}
```

### Example 2: Suspicious

Input:

```json
{
  "page": {
    "url": "https://account-security.example.net/update",
    "hostname": "account-security.example.net",
    "protocol": "https:",
    "title": "Account verification"
  },
  "forms": [
    {
      "hasPasswordField": false,
      "hasEmailField": true,
      "actionIsExternal": false
    }
  ],
  "brandSignals": {
    "detectedBrands": [],
    "domainBrandMismatch": false
  },
  "contentSignals": {
    "hasAccountVerificationIntent": true,
    "hasUrgencyText": true
  }
}
```

Output:

```json
{
  "verdict": "suspicious",
  "reason": "The page uses account verification and urgency language, but there is no clear brand impersonation or password collection.",
  "confidence": 67
}
```

### Example 3: Dangerous

Input:

```json
{
  "page": {
    "url": "https://secure-paypa1-login.example.com/signin",
    "hostname": "secure-paypa1-login.example.com",
    "protocol": "https:",
    "title": "PayPal Login"
  },
  "forms": [
    {
      "hasPasswordField": true,
      "hasEmailField": true,
      "actionIsExternal": true
    }
  ],
  "brandSignals": {
    "detectedBrands": ["paypal"],
    "domainBrandMismatch": true
  },
  "contentSignals": {
    "hasLoginIntent": true,
    "hasAccountVerificationIntent": true,
    "hasUrgencyText": true
  }
}
```

Output:

```json
{
  "verdict": "dangerous",
  "reason": "The page imitates PayPal while collecting credentials on a mismatched domain with an external form target.",
  "confidence": 94
}
```

## Output Validation

The extension or backend must reject responses when:

- The response is not valid JSON.
- Required keys are missing.
- `verdict` is not one of the allowed values.
- `confidence` is not an integer from `0` to `100`.
- `reason` is empty or too long.

Fallback behavior:

- If LLM output is invalid, use URL rule score and local page signals only.
- Mark the LLM status as `unavailable`.
- Do not show fabricated LLM confidence.

