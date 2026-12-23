# Crunchbase Fund Details

Get a Crunchbase investment fund by permalink, UUID or URL. Returns the fund's name, the firm that raised it and its news count.

## Endpoint

```
GET /v1/crunchbase/fund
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
| `fund` | Yes | Fund permalink (e.g. accolade-partners-raised-accolade-partners-growth-i--ce90548f), UUID or Crunchbase URL |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `name` | string | Fund name |
| `permalink` | string | Crunchbase permalink |
| `uuid` | string | Crunchbase UUID |
| `url` | string | Crunchbase page URL |
| `image_url` | string | Image URL |
| `owner` | object | Firm that raised the fund |
| `owner.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `owner.name` | string | Name of the firm that raised the fund |
| `owner.permalink` | string | Crunchbase permalink |
| `owner.uuid` | string | Crunchbase UUID |
| `owner.url` | string | Crunchbase page URL |
| `owner.image_url` | string | Image URL |
| `owner.role` | string | Role of the firm (e.g. `investee`) |
| `title` | string | Title of the profile page |
| `lists` | object | First items of each list on the profile |
| `lists.news_and_activity` | object | News and activity |
| `lists.news_and_activity.count` | integer | Total number of news and activity items |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/fund?fund=accolade-partners-raised-accolade-partners-growth-i--ce90548f" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/fund",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"fund": "accolade-partners-raised-accolade-partners-growth-i--ce90548f"}
)
print(response.json())
```

## Example Response

```json
{
  "facet_ids": [
    "rank"
  ],
  "type": "fund",
  "name": "Accolade Partners Growth I",
  "permalink": "accolade-partners-raised-accolade-partners-growth-i--ce90548f",
  "uuid": "ce90548f-a1af-4dab-b0a6-dd419d4cb52a",
  "url": "https://www.crunchbase.com/fund/accolade-partners-raised-accolade-partners-growth-i--ce90548f",
  "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1421338072/fh9skjtaotgm5ui6s4ab.jpg",
  "owner": {
    "type": "organization",
    "name": "Accolade Partners",
    "permalink": "accolade-partners",
    "uuid": "bd541137-fcf7-072c-5464-9299aecc274b",
    "url": "https://www.crunchbase.com/organization/accolade-partners",
    "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1421338072/fh9skjtaotgm5ui6s4ab.jpg",
    "role": "investee"
  },
  "title": "Accolade Partners raises new Accolade Partners Growth I Fund - 2018-07-20",
  "lists": {
    "news_and_activity": {
      "count": 0
    }
  }
}
```
