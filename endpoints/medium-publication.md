# Medium Publication Details

Get a Medium publication's details by slug. Returns the name, description, URL and follower count.

## Endpoint

```
GET /v1/medium/publication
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
| `slug` | Yes | Publication slug (e.g. towards-data-science) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `publication` | object | The publication |
| `publication.id` | string | Publication ID |
| `publication.name` | string | Publication name |
| `publication.slug` | string | Publication slug |
| `publication.description` | string | Publication description |
| `publication.url` | string | Publication URL or custom domain |
| `publication.subscriber_count` | integer | Number of followers |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/publication?slug=towards-data-science" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/publication",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"slug": "towards-data-science"}
)
print(response.json())
```

## Example Response

```json
{
  "publication": {
    "id": "7f60cf5620c9",
    "name": "TDS Archive",
    "slug": "data-science",
    "description": "An archive of data science, data analytics, data engineering, machine learning, and artificial intelligence writing from the former Towards Data Science Medium publication.",
    "url": "https://medium.com/data-science",
    "subscriber_count": 827823
  }
}
```
