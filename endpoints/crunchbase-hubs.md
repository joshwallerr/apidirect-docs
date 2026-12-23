# Crunchbase Hub Search

Search Crunchbase hubs, the curated lists such as investor portfolios or top companies in a sector, by name. Returns each hub's description, number of organizations, people, events and funding rounds, industries and rank.

## Endpoint

```
GET /v1/crunchbase/hubs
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
| `name` | No | Text to match in the name |
| `name_match` | No | Whether name matches a whole word anywhere in the name, or the start of the name: contains (default), starts |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 15 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `hubs` | array | Array of matching hubs |
| `hubs[].org_num` | integer | Number of organizations in the hub |
| `hubs[].type` | string | `hub` |
| `hubs[].name` | string | Hub name |
| `hubs[].permalink` | string | Crunchbase permalink |
| `hubs[].uuid` | string | Crunchbase UUID |
| `hubs[].url` | string | Crunchbase page URL |
| `hubs[].image_url` | string | Image URL |
| `hubs[].short_description` | string | Short description |
| `hubs[].event_num` | integer | Number of events in the hub |
| `hubs[].org_num_funding_rounds` | integer | Number of funding rounds raised by the hub's organizations |
| `hubs[].person_num` | integer | Number of people in the hub |
| `hubs[].rank_hub` | integer | Rank among hubs (1 is top) |
| `hubs[].categories` | array | Industries |
| `hubs[].categories[].type` | string | `category` |
| `hubs[].categories[].name` | string | Industry name |
| `hubs[].categories[].permalink` | string | Crunchbase permalink |
| `hubs[].categories[].uuid` | string | Crunchbase UUID |
| `hubs[].categories[].image_url` | string | Image URL |
| `total` | integer | Total number of matching results |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/hubs" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/hubs",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "hubs": [
    {
      "org_num": 9820,
      "type": "hub",
      "name": "B2C Companies (Top 10K)",
      "permalink": "b2c-companies",
      "uuid": "ad872754-10c4-46b9-81c4-abcf4e293aa4",
      "url": "https://www.crunchbase.com/hub/b2c-companies",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/jksppbhigwphkhrjffih",
      "short_description": "The top 10,000 companies and startups in the B2C space, by Crunchbase rank.",
      "event_num": 14,
      "org_num_funding_rounds": 1753,
      "person_num": 989,
      "rank_hub": 3,
      "categories": [
        {
          "type": "category",
          "name": "B2C",
          "permalink": "b2c",
          "uuid": "2da9e9ae-e433-7d18-2e1b-4395d0cb14f4",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/d2bf1901674b4328ad114d69a3304acc"
        }
      ]
    },
    {
      "org_num": 9508,
      "type": "hub",
      "name": "Retail Companies (Top 10K)",
      "permalink": "retail-companies",
      "uuid": "4a84b79b-555c-400d-8baa-1a4922795c25",
      "url": "https://www.crunchbase.com/hub/retail-companies",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/c4ca9b3e39294ad8a99a6e0ef0012df8",
      "short_description": "The top 10,000 companies and startups in the retail space, by Crunchbase rank.",
      "event_num": 138,
      "org_num_funding_rounds": 13528,
      "person_num": 983,
      "rank_hub": 4,
      "categories": [
        {
          "type": "category",
          "name": "Retail",
          "permalink": "retail",
          "uuid": "b65acba5-b299-3990-6390-8be3e3833a07",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/2ec04bee09ac460992ea180f967d8106"
        }
      ]
    }
  ],
  "total": 128160,
  "has_next_page": true,
  "pages": 1,
  "count": 15
}
```
