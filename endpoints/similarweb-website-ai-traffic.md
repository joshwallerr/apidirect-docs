# Similarweb Website AI Traffic

Get the visits a website receives from AI chatbots, by domain or URL. Returns estimated AI visits, their share of all traffic, the chatbots that send them with each one's share by month, prompts related to the website and company details.

## Endpoint

```
GET /v1/similarweb/website/ai-traffic
```

**Price:** $0.0075 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `domain` | Yes | Website domain or URL (e.g. `shopify.com`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `domain` | string | Website domain |
| `url` | string | Similarweb page URL |
| `snapshot_date` | string | First day of the month the data covers |
| `description` | string | Website description |
| `ai_visits` | integer | Estimated visits from AI chatbots in the month |
| `ai_share_of_traffic` | number | Share of all visits that come from AI chatbots, as a fraction |
| `ai_visits_scale` | string | Size bracket the AI visits fall in (e.g. `<20K`) |
| `chatbots` | array | Array of AI chatbots that send visits |
| `chatbots[].domain` | string | Chatbot domain (e.g. `chatgpt.com`) |
| `chatbots[].rank` | integer | Rank of the chatbot by visits sent |
| `chatbots[].share` | number | Share of the AI visits that come from the chatbot, as a fraction |
| `chatbots[].share_history` | array | The chatbot's share by month |
| `chatbots[].share_history[].month` | string | Month (YYYY-MM) |
| `chatbots[].share_history[].share` | number | The chatbot's share in the month, as a fraction |
| `chatbots[].favicon` | string | Favicon URL |
| `top_prompts` | array | AI chatbot prompts related to the website |
| `company` | object | The company behind the website |
| `company.name` | string | Company name |
| `company.year_founded` | integer | Year the company was founded |
| `company.headquarters_country` | string | 2-letter code of the headquarters country |
| `company.headquarters_state_code` | integer | Numeric code of the headquarters state (e.g. `8406` for California) |
| `company.headquarters_city` | string | Headquarters city |
| `company.employees_min` | integer | Lower end of the employee range |
| `company.revenue_min` | integer | Lower end of the annual revenue range |
| `company.category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/website/ai-traffic?domain=allbirds.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/website/ai-traffic",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "allbirds.com"}
)
print(response.json())
```

## Example Response

```json
{
  "domain": "allbirds.com",
  "url": "https://www.similarweb.com/ai-traffic/allbirds.com/",
  "snapshot_date": "2026-11-01",
  "description": "The world’s most comfortable shoes, made with natural materials like merino wool, eucalyptus tree fiber, and sugar cane, Allbirds has created the comfiest shoes on the planet.",
  "ai_visits": 11079,
  "ai_share_of_traffic": 0.007977,
  "ai_visits_scale": "<20K",
  "chatbots": [
    {
      "domain": "chatgpt.com",
      "rank": 1,
      "share": 0.972409,
      "share_history": [
        {
          "month": "2026-09",
          "share": 0.351848
        },
        {
          "month": "2026-10",
          "share": 0.281217
        }
      ],
      "favicon": "https://site-images.similarcdn.com/image?url=chatgpt.com&t=2&s=1&h=a31616ae3cdef12fcfc664127563e6092e7531e7b4c3cde7e0c8c5fd3310dfc0"
    },
    {
      "domain": "gemini.google.com",
      "rank": 2,
      "share": 0.027591,
      "share_history": [
        {
          "month": "2026-09",
          "share": 0.005398
        },
        {
          "month": "2026-10",
          "share": 0.006987
        }
      ],
      "favicon": "https://site-images.similarcdn.com/image?url=gemini.google.com&t=2&s=1&h=ec0ae7eb3432025135e3658db1edf54cfa2710c74ca7f113d026db33002def01"
    }
  ],
  "top_prompts": [
    "What are the sustainability features to look for when choosing everyday casual shoes made from natural materials?",
    "How do wool-based sneakers compare to traditional leather or synthetic sneakers in terms of odor control, breathability, and durability?",
    "Which types of eco-friendly casual shoes are best for someone who prioritizes comfort, low maintenance, and natural fiber materials?"
  ],
  "company": {
    "name": "AllBirds",
    "year_founded": 2015,
    "headquarters_country": "US",
    "headquarters_state_code": 8406,
    "headquarters_city": "San Francisco",
    "employees_min": 201,
    "revenue_min": 200000000,
    "category_id": "lifestyle/fashion_and_apparel"
  }
}
```
