# Crunchbase Event Search

Search Crunchbase events by name, location, industry and start date. Returns each event's dates, short description, locations, industries and rank, sorted by rank or start date.

## Endpoint

```
GET /v1/crunchbase/events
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
| `location` | No | Place name (e.g. San Francisco, Germany or Berlin, Germany), location permalink or UUID |
| `category` | No | Industry name (e.g. FinTech), permalink or UUID |
| `starts_after` | No | Starts on or after this date (YYYY-MM-DD) |
| `starts_before` | No | Starts on or before this date (YYYY-MM-DD) |
| `sort_by` | No | Sort order (rank puts the highest-ranked first): rank (default), starts, starts_desc |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 15 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `events` | array | Array of matching events |
| `events[].ends_on` | string | End date (YYYY-MM-DD) |
| `events[].type` | string | `event` |
| `events[].name` | string | Event name |
| `events[].permalink` | string | Crunchbase permalink |
| `events[].uuid` | string | Crunchbase UUID |
| `events[].url` | string | Crunchbase page URL |
| `events[].image_url` | string | Image URL |
| `events[].short_description` | string | Short description |
| `events[].starts_on` | string | Start date (YYYY-MM-DD) |
| `events[].locations` | array | Location, from city to continent |
| `events[].locations[].type` | string | `location` |
| `events[].locations[].name` | string | Place name |
| `events[].locations[].permalink` | string | Crunchbase permalink |
| `events[].locations[].uuid` | string | Crunchbase UUID |
| `events[].locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `events[].rank_event` | integer | Rank among events (1 is top) |
| `events[].category_groups` | array | Industry groups |
| `events[].category_groups[].type` | string | `category_group` |
| `events[].category_groups[].name` | string | Industry group name |
| `events[].category_groups[].permalink` | string | Crunchbase permalink |
| `events[].category_groups[].uuid` | string | Crunchbase UUID |
| `events[].categories` | array | Industries |
| `events[].categories[].type` | string | `category` |
| `events[].categories[].name` | string | Industry name |
| `events[].categories[].permalink` | string | Crunchbase permalink |
| `events[].categories[].uuid` | string | Crunchbase UUID |
| `events[].categories[].image_url` | string | Image URL |
| `total` | integer | Total number of matching results |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `sort_by` | string | Sort order used |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/events?location=Berlin%2C%20Germany" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/events",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"location": "Berlin, Germany"}
)
print(response.json())
```

## Example Response

```json
{
  "events": [
    {
      "ends_on": "2026-09-08",
      "type": "event",
      "name": "IFA 2026",
      "permalink": "ifa-2026",
      "uuid": "ef1ccb84-00a8-46d6-a8e4-47e935b855c7",
      "url": "https://www.crunchbase.com/event/ifa-2026",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/83f56b0f62f5498694df130ce07e020f",
      "short_description": "IFA 2026 (Internationale Funkausstellung) is Europe's largest trade show for consumer electronics and home appliances.",
      "starts_on": "2026-09-04",
      "locations": [
        {
          "type": "location",
          "name": "Berlin",
          "permalink": "berlin-berlin",
          "uuid": "e61662e5-c5c2-c4d9-2a31-d0e6d6453375",
          "location_type": "city"
        },
        {
          "type": "location",
          "name": "Berlin",
          "permalink": "berlin-germany",
          "uuid": "dcc0539e-638a-fda2-0229-07d53b4e96a9",
          "location_type": "region"
        }
      ],
      "rank_event": 150,
      "category_groups": [
        {
          "type": "category_group",
          "name": "Administrative Services",
          "permalink": "administrative-services",
          "uuid": "a02d6141-a2f8-a33e-7131-4b13f355b206"
        },
        {
          "type": "category_group",
          "name": "Consumer Goods",
          "permalink": "consumer-goods-b39a",
          "uuid": "b39a4770-faef-71f0-66f8-711b7461be02"
        }
      ],
      "categories": [
        {
          "type": "category",
          "name": "Consumer Goods",
          "permalink": "consumer-goods",
          "uuid": "38029a58-e0d2-1249-883f-7c8da9db32b7",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/57010265d9184573ba4a2b4ed73333db"
        },
        {
          "type": "category",
          "name": "Events",
          "permalink": "events",
          "uuid": "d4a7bfe6-59ed-ae17-e043-1a7415745a0e",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/4935543a82d34d6f82df08a74c1751f4"
        }
      ]
    }
  ],
  "total": 434,
  "has_next_page": true,
  "pages": 1,
  "sort_by": "rank",
  "count": 15
}
```
