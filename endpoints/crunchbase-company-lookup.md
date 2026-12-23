# Crunchbase Company Lookup

Find the Crunchbase companies whose website is on a domain. Returns each company's CB rank, growth and heat scores, industries, locations, founders, headcount band and last funding type.

## Endpoint

```
GET /v1/crunchbase/company/lookup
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
| `domain` | Yes | Website domain (e.g. stripe.com) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `companies` | array | Array of companies whose website is on the domain |
| `companies[].aliases` | array | Other names |
| `companies[].num_investments_funding_rounds` | integer | Number of funding rounds invested in |
| `companies[].type` | string | `organization` |
| `companies[].name` | string | Company name |
| `companies[].permalink` | string | Crunchbase permalink |
| `companies[].uuid` | string | Crunchbase UUID |
| `companies[].url` | string | Crunchbase page URL |
| `companies[].image_url` | string | Image URL |
| `companies[].category_groups` | array | Industry groups |
| `companies[].category_groups[].type` | string | `category_group` |
| `companies[].category_groups[].name` | string | Industry group name |
| `companies[].category_groups[].permalink` | string | Crunchbase permalink |
| `companies[].category_groups[].uuid` | string | Crunchbase UUID |
| `companies[].growth_score` | integer | Growth score |
| `companies[].short_description` | string | Short description |
| `companies[].stock_exchange_symbol` | string | Code of the stock exchange (e.g. `nasdaq`, `nse`) |
| `companies[].rank_principal_investor` | integer | Rank among investors (1 is top) |
| `companies[].rank_org` | integer | Rank among all organizations (1 is top) |
| `companies[].locations` | array | Location, from city to continent |
| `companies[].locations[].type` | string | `location` |
| `companies[].locations[].name` | string | Place name |
| `companies[].locations[].permalink` | string | Crunchbase permalink |
| `companies[].locations[].uuid` | string | Crunchbase UUID |
| `companies[].locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `companies[].heat_score` | integer | Heat score |
| `companies[].website_url` | string | Website URL |
| `companies[].num_diversity_spotlight_investments` | integer | Number of investments in diversity spotlight companies |
| `companies[].facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `companies[].ipo_status` | string | `public`, `private` or `delisted` |
| `companies[].founders` | array | Founders |
| `companies[].founders[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `companies[].founders[].name` | string | Founder's name |
| `companies[].founders[].permalink` | string | Crunchbase permalink |
| `companies[].founders[].uuid` | string | Crunchbase UUID |
| `companies[].founders[].url` | string | Crunchbase page URL |
| `companies[].founders[].image_url` | string | Image URL |
| `companies[].num_employees_enum` | string | Headcount band (e.g. `11-50`, `1001-5000`, `10001+`) |
| `companies[].num_contacts` | integer | Number of contacts listed |
| `companies[].last_funding_type` | string | Type of the last funding round (e.g. `seed`, `series_b`, `post_ipo_debt`) |
| `companies[].categories` | array | Industries |
| `companies[].categories[].type` | string | `category` |
| `companies[].categories[].name` | string | Industry name |
| `companies[].categories[].permalink` | string | Crunchbase permalink |
| `companies[].categories[].uuid` | string | Crunchbase UUID |
| `companies[].categories[].image_url` | string | Image URL |
| `companies[].rank_org_company` | integer | CB rank among companies (1 is top) |
| `companies[].funding_stage` | string | Funding stage (e.g. `early_stage_venture`, `late_stage_venture`, `ipo`) |
| `domain` | string | Echo of the domain searched |
| `total` | integer | Total number of matching results |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/company/lookup?domain=airbnb.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/company/lookup",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "airbnb.com"}
)
print(response.json())
```

## Example Response

```json
{
  "companies": [
    {
      "aliases": [
        "AirBed & Breakfast"
      ],
      "num_investments_funding_rounds": 23,
      "type": "organization",
      "name": "Airbnb",
      "permalink": "airbnb",
      "uuid": "bcb617c3-9e43-d5b0-1d14-82b795f2642f",
      "url": "https://www.crunchbase.com/organization/airbnb",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/bomkrvppqn1pssoqsxqy",
      "category_groups": [
        {
          "type": "category_group",
          "name": "Apps",
          "permalink": "apps-2683",
          "uuid": "26833aa6-0585-2aa7-8c69-63b4b14727c5"
        },
        {
          "type": "category_group",
          "name": "Commerce and Shopping",
          "permalink": "commerce-and-shopping",
          "uuid": "3805abe5-5b70-a4a1-a51e-bcda8257aca0"
        }
      ],
      "growth_score": 67,
      "short_description": "Airbnb is an online community marketplace for people to list, discover, and book accommodations through mobile phones or the Internet.",
      "stock_exchange_symbol": "nasdaq",
      "rank_principal_investor": 2653,
      "rank_org": 7052,
      "locations": [
        {
          "type": "location",
          "name": "San Francisco",
          "permalink": "san-francisco-california",
          "uuid": "528f5e3c-90d1-1111-5d1c-2e4ff979d58e",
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
      "heat_score": 48,
      "website_url": "https://www.airbnb.com",
      "num_diversity_spotlight_investments": 1,
      "facet_ids": [
        "aberdeen",
        "ai_insight",
        "apptopia"
      ],
      "ipo_status": "public",
      "founders": [
        {
          "type": "person",
          "name": "Brian Chesky",
          "permalink": "brian-chesky",
          "uuid": "650f8362-4182-b4db-20cd-cf58daa02214",
          "url": "https://www.crunchbase.com/person/brian-chesky",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1487986158/ims3v0evzgajfz3awvae.png"
        },
        {
          "type": "person",
          "name": "Joe Gebbia",
          "permalink": "joe-gebbia",
          "uuid": "6046f8c3-fcb1-144d-a32f-2fce5ac93fd2",
          "url": "https://www.crunchbase.com/person/joe-gebbia",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/5daa956953a443b381b615370f0fcef2"
        }
      ],
      "num_employees_enum": "5001-10000",
      "num_contacts": 7483,
      "last_funding_type": "post_ipo_debt",
      "categories": [
        {
          "type": "category",
          "name": "Hospitality",
          "permalink": "hospitality",
          "uuid": "e7d8b7ca-c72b-7793-5a6d-2801f6a0e8ee",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/3e2f9230b9fb42bc8fe050c1baf72d19"
        },
        {
          "type": "category",
          "name": "Marketplace",
          "permalink": "marketplace-772d",
          "uuid": "772da8fe-26d7-ea09-00ff-0fc7c8368b50",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/936e9200d2d64967bbb35c402de9cc39"
        }
      ],
      "rank_org_company": 5758,
      "funding_stage": "ipo"
    }
  ],
  "domain": "airbnb.com",
  "total": 4,
  "count": 4
}
```
