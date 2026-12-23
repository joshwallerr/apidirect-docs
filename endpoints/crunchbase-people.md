# Crunchbase People Search

Search people on Crunchbase by name, job title, current company, location, gender, investor type and number of investments. Returns each person's main job title and organization, rank, investment counts and locations.

## Endpoint

```
GET /v1/crunchbase/people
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
| `job_title` | No | Words in the person's main job title (e.g. CEO) |
| `company` | No | Company where the person's main job is: name, permalink, UUID or Crunchbase URL |
| `location` | No | Place name (e.g. San Francisco, Germany or Berlin, Germany), location permalink or UUID |
| `gender` | No | Gender: male, female, non_binary, other, not_provided |
| `investor_type` | No | Investor types the person invests as, comma-separated: accelerator, angel, angel_group, co_working_space, corporate_venture_capital, entrepreneurship_program, family_investment_office, fund_of_funds, government_office, hedge_fund, incubator, investment_bank, investment_partner, micro_vc, pension_funds, private_equity_firm, secondary_purchaser, startup_competition, syndicate, university_program, venture_capital, venture_debt, individual |
| `min_investments` | No | Minimum number of investments made |
| `sort_by` | No | Sort order (rank puts the highest-ranked first): rank (default), investments |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 15 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `people` | array | Array of matching people |
| `people[].aliases` | array | Other names |
| `people[].num_investments_funding_rounds` | integer | Number of funding rounds invested in |
| `people[].type` | string | `person` |
| `people[].name` | string | Full name |
| `people[].permalink` | string | Crunchbase permalink |
| `people[].uuid` | string | Crunchbase UUID |
| `people[].url` | string | Crunchbase page URL |
| `people[].image_url` | string | Image URL |
| `people[].primary_job_title` | string | Main job title |
| `people[].primary_organization` | object | Organization of the main job |
| `people[].primary_organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `people[].primary_organization.name` | string | Organization name |
| `people[].primary_organization.permalink` | string | Crunchbase permalink |
| `people[].primary_organization.uuid` | string | Crunchbase UUID |
| `people[].primary_organization.url` | string | Crunchbase page URL |
| `people[].primary_organization.image_url` | string | Image URL |
| `people[].num_diversity_spotlight_investments` | integer | Number of investments in diversity spotlight companies |
| `people[].facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `people[].short_description` | string | Short description |
| `people[].num_partner_investments` | integer | Number of investments led as a partner at a firm |
| `people[].rank_person` | integer | Rank among people (1 is top) |
| `people[].locations` | array | Location, from city to continent |
| `people[].locations[].type` | string | `location` |
| `people[].locations[].name` | string | Place name |
| `people[].locations[].permalink` | string | Crunchbase permalink |
| `people[].locations[].uuid` | string | Crunchbase UUID |
| `people[].locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `total` | integer | Total number of matching results |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `sort_by` | string | Sort order used |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/people?location=Berlin%2C%20Germany" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/people",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"location": "Berlin, Germany"}
)
print(response.json())
```

## Example Response

```json
{
  "people": [
    {
      "aliases": [
        "Dr. Jeannette zu Fürstenberg"
      ],
      "num_investments_funding_rounds": 4,
      "type": "person",
      "name": "Jeannette Furstenberg",
      "permalink": "jeannette-zu-fürstenberg",
      "uuid": "2c00dce2-c6ce-4228-80ce-366adae8cba4",
      "url": "https://www.crunchbase.com/person/jeannette-zu-fürstenberg",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/76d00b897f3e4945978fe1c8fe71b9f1",
      "primary_job_title": "President & Managing Director",
      "primary_organization": {
        "type": "organization",
        "name": "General Catalyst",
        "permalink": "general-catalyst-partners",
        "uuid": "34a9bb66-0984-8de0-e7fb-13e976b4a135",
        "url": "https://www.crunchbase.com/organization/general-catalyst-partners",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/2e14af31989642ea8b42e75137ed2dec"
      },
      "num_diversity_spotlight_investments": 3,
      "facet_ids": [
        "investor",
        "rank"
      ],
      "short_description": "Jeannette zu Furstenberg is based out of Berlin and is the President & Managing Director of General Catalyst. Jeannette zu Furstenberg atten...",
      "num_partner_investments": 4,
      "rank_person": 1539,
      "locations": [
        {
          "type": "location",
          "name": "Berlin",
          "permalink": "berlin-germany",
          "uuid": "dcc0539e-638a-fda2-0229-07d53b4e96a9",
          "location_type": "region"
        },
        {
          "type": "location",
          "name": "Germany",
          "permalink": "germany",
          "uuid": "6085b4bf-b18a-1763-a04e-fdde3f6aba94",
          "location_type": "country"
        }
      ]
    }
  ],
  "total": 12482,
  "has_next_page": true,
  "pages": 1,
  "sort_by": "rank",
  "count": 15
}
```
