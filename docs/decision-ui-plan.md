# Final Decision And UI Plan

## Final Score

The final score combines deterministic URL risk with LLM semantic risk.

```text
llmRiskScore:
  safe = 10
  suspicious = 55
  dangerous = 90

finalScore = (0.45 * urlRuleScore) + (0.55 * llmRiskScore)
```

The final score is capped to `0..100`.

## Local Signal Adjustments

Apply small deterministic adjustments after the weighted score:

| Condition | Adjustment |
| --- | ---: |
| Password field exists and brand-domain mismatch is true | +10 |
| Card field exists and form action is external | +15 |
| OTP field exists and brand-domain mismatch is true | +10 |
| LLM verdict is dangerous and URL score >= 50 | final score is at least 85 |
| LLM is unavailable and URL score >= 75 | final verdict is at least suspicious |

## Final Verdict Bands

| Final Score | Final Verdict |
| ---: | --- |
| 0-34 | safe |
| 35-64 | suspicious |
| 65-100 | dangerous |

## Result Object

```json
{
  "finalVerdict": "dangerous",
  "finalScore": 91,
  "urlRule": {
    "score": 73,
    "risk": "suspicious",
    "triggeredRules": []
  },
  "llm": {
    "status": "available",
    "verdict": "dangerous",
    "reason": "The page imitates PayPal while collecting credentials on a mismatched domain.",
    "confidence": 94
  },
  "ui": {
    "bannerTitle": "Dangerous page suspected",
    "bannerMessage": "The page imitates PayPal while collecting credentials on a mismatched domain.",
    "severityColor": "red"
  }
}
```

## Banner UI

### Safe

No in-page banner.

Popup text:

```text
No obvious phishing risk detected.
```

### Suspicious

Banner:

```text
Suspicious page
This page has signs commonly associated with phishing. Review the URL before entering sensitive information.
```

Visual style:

- Amber background.
- Dark text.
- Compact fixed top banner.
- Buttons: `Dismiss`, `Details`.

### Dangerous

Banner:

```text
Dangerous page suspected
This page may be trying to steal login or payment information.
```

Visual style:

- Red background.
- White text.
- Fixed top banner with strong contrast.
- Buttons: `Dismiss`, `Details`.

## Popup UI

The popup shows:

- Final verdict.
- Final score.
- URL rule score.
- LLM verdict and confidence.
- One-line reason.
- Top triggered URL rules.
- Last analyzed URL.

## UX Rules

- Do not block the page in the MVP.
- Do not display a banner for safe pages.
- Allow dismissing the current page warning.
- Show a loading state while analysis is pending.
- Show a degraded state when the LLM backend is unavailable.
- Keep all user-facing extension text concise.

