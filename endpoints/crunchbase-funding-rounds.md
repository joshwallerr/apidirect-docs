# Crunchbase Funding Round Search

Search Crunchbase funding rounds by company, investor, lead investor, round type, announced date, amount raised and the company's location or industry. Returns each round's type, funded company, lead investors and rank.

## Endpoint

```
GET /v1/crunchbase/funding-rounds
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
| `company` | No | Company that raised the round: name, permalink, UUID or Crunchbase URL |
| `investor` | No | Investor that took part in the round, a firm or a person: name, permalink, UUID or Crunchbase URL |
| `lead_investor` | No | Investor that led the round: name, permalink, UUID or Crunchbase URL |
| `funding_type` | No | Round types, comma-separated: pre_seed, seed, angel, series_a, series_b, series_c, series_d, series_e, series_f, series_g, series_h, series_i, series_j, series_unknown, private_equity, debt_financing, convertible_note, grant, corporate_round, equity_crowdfunding, product_crowdfunding, secondary_market, post_ipo_equity, post_ipo_debt, post_ipo_secondary, non_equity_assistance, initial_coin_offering, undisclosed |
| `announced_after` | No | Announced on or after this date (YYYY-MM-DD) |
| `announced_before` | No | Announced on or before this date (YYYY-MM-DD) |
| `min_money_raised` | No | Minimum amount raised, in US dollars |
| `max_money_raised` | No | Maximum amount raised, in US dollars |
| `company_location` | No | Where the funded company is: place name, location permalink or UUID |
| `company_category` | No | Industry of the funded company: name, permalink or UUID |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 15 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `funding_rounds` | array | Array of matching funding rounds |
| `funding_rounds[].num_relationships` | integer | Number of records linked to the round |
| `funding_rounds[].investment_type` | string | Round type (e.g. `seed`, `series_a`, `post_ipo_debt`) |
| `funding_rounds[].lead_investors` | array | Lead investors |
| `funding_rounds[].lead_investors[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `funding_rounds[].lead_investors[].name` | string | Lead investor's name |
| `funding_rounds[].lead_investors[].permalink` | string | Crunchbase permalink |
| `funding_rounds[].lead_investors[].uuid` | string | Crunchbase UUID |
| `funding_rounds[].lead_investors[].url` | string | Crunchbase page URL |
| `funding_rounds[].lead_investors[].image_url` | string | Image URL |
| `funding_rounds[].funded_organization` | object | Company that raised the round |
| `funding_rounds[].funded_organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `funding_rounds[].funded_organization.name` | string | Name of the company that raised the round |
| `funding_rounds[].funded_organization.permalink` | string | Crunchbase permalink |
| `funding_rounds[].funded_organization.uuid` | string | Crunchbase UUID |
| `funding_rounds[].funded_organization.url` | string | Crunchbase page URL |
| `funding_rounds[].funded_organization.image_url` | string | Image URL |
| `funding_rounds[].funded_organization.role` | string | `investee` |
| `funding_rounds[].type` | string | `funding_round` |
| `funding_rounds[].name` | string | Round name (e.g. `Series A - Resy`) |
| `funding_rounds[].permalink` | string | Crunchbase permalink |
| `funding_rounds[].uuid` | string | Crunchbase UUID |
| `funding_rounds[].url` | string | Crunchbase page URL |
| `funding_rounds[].image_url` | string | Image URL |
| `funding_rounds[].rank_funding_round` | integer | Rank among funding rounds (1 is top) |
| `funding_rounds[].funded_organization_diversity_spotlights` | array | Diversity spotlights of the company that raised the round |
| `funding_rounds[].funded_organization_diversity_spotlights[].type` | string | `diversity_spotlight` |
| `funding_rounds[].funded_organization_diversity_spotlights[].name` | string | Spotlight name (e.g. `Women Founded`) |
| `funding_rounds[].funded_organization_diversity_spotlights[].permalink` | string | Crunchbase permalink |
| `funding_rounds[].funded_organization_diversity_spotlights[].uuid` | string | Crunchbase UUID |
| `total` | integer | Total number of matching results |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/funding-rounds" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/funding-rounds",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "funding_rounds": [
    {
      "num_relationships": 36,
      "investment_type": "series_f",
      "lead_investors": [
        {
          "type": "organization",
          "name": "Coatue",
          "permalink": "coatue",
          "uuid": "d41a176d-2d63-8120-abdd-09962ffac419",
          "url": "https://www.crunchbase.com/organization/coatue",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/c64b7b90b82a42289fa344920c8e6c4c"
        },
        {
          "type": "organization",
          "name": "Founders Fund",
          "permalink": "founders-fund",
          "uuid": "fb2f8884-ec07-895a-48d7-d9a9d4d7175c",
          "url": "https://www.crunchbase.com/organization/founders-fund",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1492059725/laapckobytinuv9azdps.png"
        }
      ],
      "funded_organization": {
        "type": "organization",
        "name": "Ramp",
        "permalink": "ramp-financial",
        "uuid": "159a3a6e-b93c-468a-8161-2d89aba460ad",
        "url": "https://www.crunchbase.com/organization/ramp-financial",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/sshwc4pe2wfsfsm102id",
        "role": "investee"
      },
      "type": "funding_round",
      "name": "Series F - Ramp",
      "permalink": "ramp-financial-series-f--a848035d",
      "uuid": "a848035d-d88a-4f8a-8989-6e4586cba997",
      "url": "https://www.crunchbase.com/funding_round/ramp-financial-series-f--a848035d",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/sshwc4pe2wfsfsm102id",
      "rank_funding_round": 2,
      "funded_organization_diversity_spotlights": []
    }
  ],
  "total": 853516,
  "has_next_page": true,
  "pages": 1,
  "count": 15
}
```
