# NinjaPear Error Handling Reference

## Error Response Format

Non-200 responses return JSON:

```json
{
  "error": "Description of what went wrong"
}
```

## Error Code Table

| HTTP Code | Charged? | Meaning | Action |
|-----------|----------|---------|--------|
| 400 | No | Invalid parameters | Fix input parameters |
| 401 | No | Invalid API key | Check `NINJAPEAR_API_KEY` |
| 403 | No | Out of credits | Top up at nubela.co/dashboard |
| 404 | **Sometimes** | Resource not found | See note below |
| 410 | No | Endpoint deprecated | Use the replacement endpoint |
| 429 | No | Rate limited | Retry with exponential backoff |
| 500 | No | Server error | Contact hello@nubela.co |
| 503 | No | Enrichment failed | Retry once or twice |

### 404 Charging Rules

Most 404s are free, but these endpoints charge on 404:
- `GET /company/details` -- charged (3 credits)
- `GET /company/funding` -- charged (2 credits)
- `GET /employee/profile` -- charged (3 credits)
- `GET /company/website` -- charged (1 credit) when no website match is found

All other 404s are not charged.

### 200-with-null Charging Rule (`/employee/work-email`)

`GET /employee/work-email` is unique: it returns HTTP 200 even on a miss (with `work_email: null`), and charges:
- **2 credits** on a successful lookup (`work_email` is a string)
- **0.5 credits** on a miss (`work_email` is `null`) -- a token anti-abuse charge

This is the only endpoint that charges sub-credit amounts.

## Rate Limiting

- **Standard accounts**: 300 requests/minute (5-minute sliding window = 1500 burst per 5 min)
- **Trial accounts** (before first top-up): 2 requests/minute
- **Free endpoints** depend on subscription tier:
  - PAYG: 2 req/min
  - $49/mo: 20 req/min
  - $299/mo: 50 req/min
  - $899/mo: 100 req/min
  - $1899/mo: 300 req/min

## Timeout Recommendations

| Endpoint | Recommended Timeout |
|----------|-------------------|
| Most endpoints | 100 seconds |
| `GET /employee/similar` | 300 seconds (streams for 1-5 min) |

## Retry Pattern with Exponential Backoff

### Python

```python
import time
from ninjapear.exceptions import ApiException

def call_with_retry(api_fn, *args, max_retries=3, **kwargs):
    for attempt in range(max_retries + 1):
        try:
            return api_fn(*args, **kwargs)
        except ApiException as e:
            if e.status == 429 or e.status == 503:
                if attempt < max_retries:
                    wait = 2 ** attempt  # 1s, 2s, 4s
                    time.sleep(wait)
                    continue
            raise
```

### JavaScript

```javascript
async function callWithRetry(apiFn, maxRetries = 3) {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await apiFn();
    } catch (err) {
      if ((err.status === 429 || err.status === 503) && attempt < maxRetries) {
        await new Promise(r => setTimeout(r, 1000 * 2 ** attempt));
        continue;
      }
      throw err;
    }
  }
}
```

## Credit Balance Check Before Expensive Operations

```python
# Check balance before a batch operation
balance = meta_api.get_credit_balance()
estimated_cost = len(companies) * 3  # 3 credits per company details call
if balance.credit_balance < estimated_cost:
    print(f"Need ~{estimated_cost} credits, have {balance.credit_balance}. Top up first.")
else:
    # Proceed with API calls
    ...
```

## Response Header

All charged endpoints return:
```
X-NinjaPear-Credit-Cost: <integer>
```

Use this to track actual costs per request.
