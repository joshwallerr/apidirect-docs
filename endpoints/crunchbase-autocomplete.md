# Crunchbase Autocomplete

Complete a name on Crunchbase. Pass the start of a company, investor, person, school, event, hub, funding round, acquisition, industry or location name and get matching records with their permalinks, best rank first.

## Endpoint

```
GET /v1/crunchbase/autocomplete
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
| `query` | Yes | Text to complete (e.g. stri or sequoia) |
| `type` | No | Kind of record to search: company (default), investor, person, school, event, hub, funding_round, acquisition, category, category_group, location |
| `match` | No | Whether query matches the start of the name, or a whole word anywhere in the name: starts (default), contains |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `results` | array | Array of matching records, best rank first |
| `results[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `results[].name` | string | Name |
| `results[].permalink` | string | Crunchbase permalink |
| `results[].uuid` | string | Crunchbase UUID |
| `results[].url` | string | Crunchbase page URL |
| `results[].image_url` | string | Image URL |
| `results[].short_description` | string | Short description |
| `results[].rank_org` | integer | Rank among all organizations (1 is top) |
| `results[].locations` | array | Location, from city to continent |
| `results[].locations[].type` | string | `location` |
| `results[].locations[].name` | string | Place name |
| `results[].locations[].permalink` | string | Crunchbase permalink |
| `results[].locations[].uuid` | string | Crunchbase UUID |
| `results[].locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `results[].rank_org_company` | integer | CB rank among companies (1 is top) |
| `results[].primary_job_title` | string | Main job title |
| `results[].primary_organization` | object | Organization of the main job |
| `results[].primary_organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `results[].primary_organization.name` | string | Organization name |
| `results[].primary_organization.permalink` | string | Crunchbase permalink |
| `results[].primary_organization.uuid` | string | Crunchbase UUID |
| `results[].primary_organization.url` | string | Crunchbase page URL |
| `results[].primary_organization.image_url` | string | Image URL |
| `results[].rank_person` | integer | Rank among people (1 is top) |
| `results[].rank_principal_investor` | integer | Rank among investors (1 is top) |
| `total` | integer | Total number of matching results |
| `query` | string | Echo of the search query |
| `type` | string | Echo of the kind of record searched |
| `match` | string | Echo of how the query was matched |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/autocomplete?query=stri" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "stri"}
)
print(response.json())
```

## Example Response

```json
{
  "results": [
    {
      "type": "organization",
      "name": "Stripe",
      "permalink": "stripe",
      "uuid": "6f83ddd7-d637-61f8-06b2-438a0037605f",
      "url": "https://www.crunchbase.com/organization/stripe",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/82700c1a09d149ef87c707c065d73317",
      "short_description": "Stripe provides financial infrastructure that supports online and in-person payments, billing, money movement, and financial services.",
      "rank_org": 103,
      "locations": [
        {
          "type": "location",
          "name": "South San Francisco",
          "permalink": "south-san-francisco-california",
          "uuid": "e3409735-6075-d2fd-fec4-669b4f9c9979",
          "location_type": "city"
        },
        {
          "type": "location",
          "name": "California",
          "permalink": "california-united-states",
          "uuid": "eb879a83-c91a-121e-0bb8-829782dbcf04",
          "location_type": "region"
        }
      ],
      "rank_org_company": 71,
      "primary_job_title": null,
      "primary_organization": null,
      "rank_person": null,
      "rank_principal_investor": null
    }
  ],
  "total": 2044,
  "query": "stri",
  "type": "company",
  "match": "starts",
  "count": 10
}
```
