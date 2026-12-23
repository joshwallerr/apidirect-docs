# Crunchbase School Search

Search schools and universities on Crunchbase by name and location. Returns each school's short description, website, locations, industries, headcount band and rank.

## Endpoint

```
GET /v1/crunchbase/schools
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
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 15 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `schools` | array | Array of matching schools |
| `schools[].aliases` | array | Other names |
| `schools[].facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `schools[].type` | string | `organization` |
| `schools[].name` | string | School name |
| `schools[].permalink` | string | Crunchbase permalink |
| `schools[].uuid` | string | Crunchbase UUID |
| `schools[].url` | string | Crunchbase page URL |
| `schools[].image_url` | string | Image URL |
| `schools[].short_description` | string | Short description |
| `schools[].rank_org` | integer | Rank among all organizations (1 is top) |
| `schools[].num_employees_enum` | string | Headcount band (e.g. `11-50`, `1001-5000`, `10001+`) |
| `schools[].categories` | array | Industries |
| `schools[].categories[].type` | string | `category` |
| `schools[].categories[].name` | string | Industry name |
| `schools[].categories[].permalink` | string | Crunchbase permalink |
| `schools[].categories[].uuid` | string | Crunchbase UUID |
| `schools[].categories[].image_url` | string | Image URL |
| `schools[].locations` | array | Location, from city to continent |
| `schools[].locations[].type` | string | `location` |
| `schools[].locations[].name` | string | Place name |
| `schools[].locations[].permalink` | string | Crunchbase permalink |
| `schools[].locations[].uuid` | string | Crunchbase UUID |
| `schools[].locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `schools[].rank_org_school` | integer | Rank among schools (1 is top) |
| `schools[].website_url` | string | Website URL |
| `total` | integer | Total number of matching results |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/schools?location=Berlin%2C%20Germany" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/schools",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"location": "Berlin, Germany"}
)
print(response.json())
```

## Example Response

```json
{
  "schools": [
    {
      "aliases": [
        "CODE",
        "CODE University",
        "CODE Berlin"
      ],
      "facet_ids": [
        "aberdeen",
        "ai_insight",
        "builtwith"
      ],
      "type": "organization",
      "name": "CODE University of Applied Sciences",
      "permalink": "code-university-of-applied-sciences",
      "uuid": "a3ef023e-c73c-9b90-8064-343e0aa3b122",
      "url": "https://www.crunchbase.com/organization/code-university-of-applied-sciences",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1505812538/tzjrg1si9twxlawoc8hy.png",
      "short_description": "CODE is a private state-recognized University of Applied Sciences in Berlin educating the digital pioneers of tomorrow.",
      "rank_org": 48235,
      "num_employees_enum": "101-250",
      "categories": [
        {
          "type": "category",
          "name": "Education",
          "permalink": "education",
          "uuid": "025caab7-3e54-98f0-061c-73e7af159cd1",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/c67889dbff324d9f841fd6d5ad35a4a2"
        },
        {
          "type": "category",
          "name": "Higher Education",
          "permalink": "higher-education",
          "uuid": "3ced088e-84de-330f-443a-1aa6cd3cc29f",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/855f818f92ef4727972e0daf36d7af5d"
        }
      ],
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
      "rank_org_school": 172,
      "website_url": "https://code.berlin"
    }
  ],
  "total": 161,
  "has_next_page": true,
  "pages": 1,
  "count": 15
}
```
