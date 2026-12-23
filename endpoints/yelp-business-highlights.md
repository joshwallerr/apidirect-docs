# Yelp Review Highlights

Get a Yelp business's review highlights by business ID: the recurring phrases in its reviews, each with a snippet from a review that uses it. Returns up to 30 highlights.

## Endpoint

```
GET /v1/yelp/business/highlights
```

**Price:** $0.004 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `business_id` | Yes | Yelp business ID (e.g. `mSMZJj2pFvttWLpcDmgrEA`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `highlights` | array | Array of review highlights |
| `highlights[].phrase` | string | Phrase that recurs in the reviews (e.g. `New Yorker`) |
| `highlights[].snippet` | string | Sentence from a review that uses the phrase |
| `slug` | string | Business's Yelp slug, the part of its URL after /biz/ |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/yelp/business/highlights?business_id=mSMZJj2pFvttWLpcDmgrEA" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/yelp/business/highlights",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"business_id": "mSMZJj2pFvttWLpcDmgrEA"}
)
print(response.json())
```

## Example Response

```json
{
  "highlights": [
    {
      "phrase": "New Yorker",
      "snippet": "We've probably dined at Tony's about 15 times, and the New Yorker remains our favorite of the pizzas we've tried."
    },
    {
      "phrase": "Cal Italia",
      "snippet": "We had the Cal Italia pizza -- fig preserves, balsamic vinegar, ham, Gorgonzola -- an unusual blend of flavors."
    }
  ],
  "slug": "tonys-pizza-napoletana-san-francisco",
  "count": 8
}
```
