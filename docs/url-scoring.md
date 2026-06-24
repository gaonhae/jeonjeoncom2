# URL Rule-Based Risk Scoring

## Purpose

The URL scorer produces a deterministic `0..100` risk score from URL-level signals. It is not the final verdict. It is one input into the final decision layer.

## Score Table

| Rule | Condition | Points |
| --- | --- | ---: |
| Long URL | URL length > 75 | +8 |
| Very long URL | URL length > 120 | +15 |
| Raw IP host | Hostname is IPv4 or IPv6 | +25 |
| At symbol | URL contains `@` | +20 |
| Punycode | Hostname contains `xn--` | +15 |
| No HTTPS | Protocol is not `https:` | +8 |
| Many subdomains | Subdomain count >= 3 | +10 |
| Many hyphens | Hostname hyphen count >= 3 | +8 |
| Many dots | URL dot count >= 5 | +8 |
| Suspicious keyword | Each keyword hit | +5, max +20 |
| Brand in non-brand domain | Known brand token appears but registered domain does not match | +20 |
| Typosquatting | Hostname is edit-distance-close to known brand domain | +20 |
| External credential form | Login form action hostname differs from page hostname | +15 |

The final URL score is capped at `100`.

## Suspicious Keywords

Initial keyword set:

```text
login
signin
verify
secure
account
update
confirm
wallet
payment
billing
unlock
recovery
support
auth
oauth
session
```

## Known Brand Seeds

The MVP should include a small local brand seed list for demonstration:

```json
[
  {
    "name": "Google",
    "tokens": ["google", "gmail"],
    "domains": ["google.com", "gmail.com"]
  },
  {
    "name": "Microsoft",
    "tokens": ["microsoft", "office", "outlook", "live"],
    "domains": ["microsoft.com", "office.com", "outlook.com", "live.com"]
  },
  {
    "name": "Apple",
    "tokens": ["apple", "icloud"],
    "domains": ["apple.com", "icloud.com"]
  },
  {
    "name": "PayPal",
    "tokens": ["paypal"],
    "domains": ["paypal.com"]
  },
  {
    "name": "Amazon",
    "tokens": ["amazon"],
    "domains": ["amazon.com"]
  },
  {
    "name": "Meta",
    "tokens": ["facebook", "instagram", "meta"],
    "domains": ["facebook.com", "instagram.com", "meta.com"]
  }
]
```

## Typosquatting Heuristic

The MVP should implement a conservative typosquatting heuristic:

- Normalize hostname labels to lowercase.
- Remove common separators such as `-`.
- Compare each label against known brand tokens.
- Flag when edit distance is 1 for tokens with length >= 5.
- Flag when common substitutions appear, such as `0` for `o`, `1` for `l` or `i`, `rn` for `m`.

Examples:

- `paypa1-login.example.com` resembles `paypal`.
- `micros0ft-secure.example.com` resembles `microsoft`.
- `arnazon-support.example.com` resembles `amazon`.

## Score Bands

| URL Score | URL Risk |
| ---: | --- |
| 0-24 | low |
| 25-49 | elevated |
| 50-74 | suspicious |
| 75-100 | dangerous |

## Triggered Rule Output

The scorer should return both score and explanations:

```json
{
  "score": 73,
  "risk": "suspicious",
  "triggeredRules": [
    {
      "id": "brand_in_non_brand_domain",
      "points": 20,
      "message": "The hostname contains a PayPal-like token but the registered domain is not paypal.com."
    },
    {
      "id": "suspicious_keywords",
      "points": 10,
      "message": "The URL contains login and secure keywords."
    }
  ]
}
```

