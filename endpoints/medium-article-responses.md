# Medium Article Responses

Get the responses to a Medium article by URL or ID. Returns each response's author username, title, text preview, claps, date and URL.

## Endpoint

```
GET /v1/medium/article/responses
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Article URL or ID (e.g. https://medium.com/signal-v-noise/reconsider-41adf356857f or 41adf356857f) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `responses` | array | Array of responses |
| `responses[].id` | string | Response ID |
| `responses[].title` | string | Response title |
| `responses[].text` | string | Preview of the response text |
| `responses[].claps` | integer | Number of claps |
| `responses[].author` | string | Username of the response's author |
| `responses[].created_at` | string | Date and time posted (UTC) |
| `responses[].url` | string | Response URL |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/article/responses?url=https%3A%2F%2Fmedium.com%2Fsignal-v-noise%2Freconsider-41adf356857f" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/article/responses",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://medium.com/signal-v-noise/reconsider-41adf356857f"}
)
print(response.json())
```

## Example Response

```json
{
  "responses": [
    {
      "id": "b477b3eb8122",
      "title": "DHH, Jason and the whole of Basecamp have always been a beacon of hope, that a different kind of…",
      "text": "Three years ago I was at a crossroads — whether to continue building a small, non-scalable business (as VC’s would say) or to found a…",
      "claps": 660,
      "author": "mateuszkubiczek",
      "created_at": "2015-11-05 08:51:23",
      "url": "https://medium.com/@mateuszkubiczek/dhh-jason-and-the-whole-of-basecamp-have-always-been-a-beacon-of-hope-that-a-different-kind-of-b477b3eb8122"
    },
    {
      "id": "e33e3e8295eb",
      "title": "Very inspiring and encouraging for me, after reading how rarely angels and venture capitalists fund…",
      "text": "Very inspiring and encouraging for me, after reading how rarely angels and venture capitalists fund…",
      "claps": 446,
      "author": "crazyidealist",
      "created_at": "2015-11-04 20:03:34",
      "url": "https://medium.com/@crazyidealist/very-inspiring-and-encouraging-for-me-after-reading-how-rarely-angels-and-venture-capitalists-fund-e33e3e8295eb"
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 50
}
```
