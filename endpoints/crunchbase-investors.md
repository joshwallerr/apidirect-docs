# Crunchbase Investor Search

Search Crunchbase investors by name, investor type, stages backed, location and number of investments or exits. Returns each investor's ranks, number of rounds invested in, industries, locations and headcount band, sorted by rank or number of investments.

## Endpoint

```
GET /v1/crunchbase/investors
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
| `investor_type` | No | Investor types, comma-separated: accelerator, angel, angel_group, co_working_space, corporate_venture_capital, entrepreneurship_program, family_investment_office, fund_of_funds, government_office, hedge_fund, incubator, investment_bank, investment_partner, micro_vc, pension_funds, private_equity_firm, secondary_purchaser, startup_competition, syndicate, university_program, venture_capital, venture_debt, individual |
| `investor_stage` | No | Stages the investor backs, comma-separated: seed, early_stage_venture, late_stage_venture, private_equity, debt, convertible_note, grant, crowdfunding, secondary_market, initial_coin_offering, post_ipo, non_equity_assistance |
| `location` | No | Place name (e.g. San Francisco, Germany or Berlin, Germany), location permalink or UUID |
| `min_investments` | No | Minimum number of investments made |
| `min_exits` | No | Minimum number of portfolio exits |
| `sort_by` | No | Sort order (rank puts the highest-ranked first): rank (default), investments |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 15 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `investors` | array | Array of matching investors |
| `investors[].aliases` | array | Other names |
| `investors[].num_investments_funding_rounds` | integer | Number of funding rounds invested in |
| `investors[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `investors[].name` | string | Investor's name |
| `investors[].permalink` | string | Crunchbase permalink |
| `investors[].uuid` | string | Crunchbase UUID |
| `investors[].url` | string | Crunchbase page URL |
| `investors[].image_url` | string | Image URL |
| `investors[].ipo_status` | string | `public`, `private` or `delisted` |
| `investors[].category_groups` | array | Industry groups |
| `investors[].category_groups[].type` | string | `category_group` |
| `investors[].category_groups[].name` | string | Industry group name |
| `investors[].category_groups[].permalink` | string | Crunchbase permalink |
| `investors[].category_groups[].uuid` | string | Crunchbase UUID |
| `investors[].short_description` | string | Short description |
| `investors[].rank_principal_investor` | integer | Rank among investors (1 is top) |
| `investors[].rank_org` | integer | Rank among all organizations (1 is top) |
| `investors[].num_employees_enum` | string | Headcount band (e.g. `11-50`, `1001-5000`, `10001+`) |
| `investors[].categories` | array | Industries |
| `investors[].categories[].type` | string | `category` |
| `investors[].categories[].name` | string | Industry name |
| `investors[].categories[].permalink` | string | Crunchbase permalink |
| `investors[].categories[].uuid` | string | Crunchbase UUID |
| `investors[].categories[].image_url` | string | Image URL |
| `investors[].locations` | array | Location, from city to continent |
| `investors[].locations[].type` | string | `location` |
| `investors[].locations[].name` | string | Place name |
| `investors[].locations[].permalink` | string | Crunchbase permalink |
| `investors[].locations[].uuid` | string | Crunchbase UUID |
| `investors[].locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `investors[].num_diversity_spotlight_investments` | integer | Number of investments in diversity spotlight companies |
| `investors[].facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `total` | integer | Total number of matching results |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `sort_by` | string | Sort order used |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/investors?location=Berlin%2C%20Germany" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/investors",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"location": "Berlin, Germany"}
)
print(response.json())
```

## Example Response

```json
{
  "investors": [
    {
      "aliases": [
        "Berlin Innovation Ventures"
      ],
      "num_investments_funding_rounds": 41,
      "type": "organization",
      "name": "Lunar Ventures",
      "permalink": "lunar-ventures",
      "uuid": "a9705c45-1cb0-4892-aa74-e886f3a7e453",
      "url": "https://www.crunchbase.com/organization/lunar-ventures",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/w5sovbmx9cvf7pvr9tlf",
      "ipo_status": "private",
      "category_groups": [
        {
          "type": "category_group",
          "name": "Artificial Intelligence (AI)",
          "permalink": "artificial-intelligence-e551",
          "uuid": "e5514a50-8200-7f6b-de87-b07990670800"
        },
        {
          "type": "category_group",
          "name": "Data and Analytics",
          "permalink": "data-and-analytics",
          "uuid": "701eef4f-18c1-4aff-b550-caf732cd575f"
        }
      ],
      "short_description": "Lunar Ventures is a deep-tech, seed-stage venture fund with a team of 3 deep-tech expert partners in Berlin.",
      "rank_principal_investor": 1489,
      "rank_org": 3272,
      "num_employees_enum": "1-10",
      "categories": [
        {
          "type": "category",
          "name": "Artificial Intelligence (AI)",
          "permalink": "artificial-intelligence",
          "uuid": "c4d8caf3-5fe7-359b-f9f2-2d708378e4ee",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/930c72a5a7b544999596ac1c0dc8b549"
        },
        {
          "type": "category",
          "name": "Cloud Computing",
          "permalink": "cloud-computing",
          "uuid": "7866a1c0-21ec-241c-c2a6-d263a6ef49dd",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/67c1968d91be4db984e28ed6edd9f633"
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
      "num_diversity_spotlight_investments": 2,
      "facet_ids": [
        "aberdeen",
        "ai_insight",
        "builtwith"
      ]
    }
  ],
  "total": 2213,
  "has_next_page": true,
  "pages": 1,
  "sort_by": "rank",
  "count": 15
}
```
