# Crunchbase Company Search

Search Crunchbase companies by name, description, domain, location, industry, headcount, funding stage and amount, investors, founders and scores. Returns each company's CB rank, growth and heat scores, industries, locations, founders, headcount band and last funding type.

## Endpoint

```
GET /v1/crunchbase/companies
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
| `description` | No | Words in the company description (e.g. drone) |
| `domain` | No | Website domain (e.g. stripe.com) |
| `location` | No | Place name (e.g. San Francisco, Germany or Berlin, Germany), location permalink or UUID |
| `category` | No | Industry name (e.g. FinTech), permalink or UUID |
| `category_group` | No | Industry group name (e.g. Health Care), permalink or UUID |
| `employees` | No | Headcount bands, comma-separated: 1-10, 11-50, 51-100, 101-250, 251-500, 501-1000, 1001-5000, 5001-10000, 10001+ |
| `funding_stage` | No | Funding stages, comma-separated: seed, early_stage_venture, late_stage_venture, private_equity, ipo, m_and_a |
| `last_funding_type` | No | Types of the last funding round, comma-separated: pre_seed, seed, angel, series_a, series_b, series_c, series_d, series_e, series_f, series_g, series_h, series_i, series_j, series_unknown, private_equity, debt_financing, convertible_note, grant, corporate_round, equity_crowdfunding, product_crowdfunding, secondary_market, post_ipo_equity, post_ipo_debt, post_ipo_secondary, non_equity_assistance, initial_coin_offering, undisclosed |
| `ipo_status` | No | IPO status: public, private, delisted |
| `operating_status` | No | Operating status: active, closed |
| `company_type` | No | Company type: for_profit, non_profit |
| `founded_after` | No | Founded on or after this date (YYYY-MM-DD) |
| `founded_before` | No | Founded on or before this date (YYYY-MM-DD) |
| `last_funding_after` | No | Last funding round announced on or after this date (YYYY-MM-DD) |
| `last_funding_before` | No | Last funding round announced on or before this date (YYYY-MM-DD) |
| `min_funding_total` | No | Minimum total funding raised, in US dollars |
| `max_funding_total` | No | Maximum total funding raised, in US dollars |
| `min_funding_rounds` | No | Minimum number of funding rounds raised |
| `min_investors` | No | Minimum number of investors |
| `min_acquisitions` | No | Minimum number of acquisitions made |
| `min_exits` | No | Minimum number of portfolio exits |
| `min_articles` | No | Minimum number of news articles |
| `min_growth_score` | No | Minimum growth score |
| `min_heat_score` | No | Minimum heat score |
| `investor` | No | Investor that backed the company, a firm or a person: name, permalink, UUID or Crunchbase URL |
| `founder` | No | Founder: name, permalink, UUID or Crunchbase URL |
| `acquired_by` | No | Acquiring company: name, permalink, UUID or Crunchbase URL |
| `hub_tag` | No | Hub tag: unicorn, exited_unicorn, emerging_unicorn |
| `stock_exchange` | No | Stock exchange code in lower case (e.g. nasdaq, nse, hkg) |
| `sort_by` | No | Sort order (rank puts the highest-ranked first): rank (default), growth_score, heat_score, employees |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 15 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `companies` | array | Array of matching companies |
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
| `companies[].diversity_spotlights` | array | Diversity spotlights |
| `companies[].diversity_spotlights[].type` | string | `diversity_spotlight` |
| `companies[].diversity_spotlights[].name` | string | Spotlight name (e.g. `Women Founded`) |
| `companies[].diversity_spotlights[].permalink` | string | Crunchbase permalink |
| `companies[].diversity_spotlights[].uuid` | string | Crunchbase UUID |
| `companies[].acquirer` | object | Company that acquired it |
| `companies[].acquirer.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `companies[].acquirer.name` | string | Acquiring company's name |
| `companies[].acquirer.permalink` | string | Crunchbase permalink |
| `companies[].acquirer.uuid` | string | Crunchbase UUID |
| `companies[].acquirer.url` | string | Crunchbase page URL |
| `companies[].acquirer.image_url` | string | Image URL |
| `companies[].acquirer.role` | string | `acquirer` |
| `total` | integer | Total number of matching results |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `sort_by` | string | Sort order used |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/companies?category_group=Artificial%20Intelligence%20%28AI%29" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/companies",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"category_group": "Artificial Intelligence (AI)"}
)
print(response.json())
```

## Example Response

```json
{
  "companies": [
    {
      "aliases": [
        "OpenAI LP",
        "OpenAI Group PBC"
      ],
      "num_investments_funding_rounds": 40,
      "type": "organization",
      "name": "OpenAI",
      "permalink": "openai",
      "uuid": "cf2c678c-b81a-80c3-10d1-9c5e76448e51",
      "url": "https://www.crunchbase.com/organization/openai",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/jjykwqqhsscreywea4gb",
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
      "growth_score": 72,
      "short_description": "OpenAI develops artificial intelligence models and deploys machine learning software tools, including ChatGPT.",
      "stock_exchange_symbol": null,
      "rank_principal_investor": 2,
      "rank_org": 3,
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
      "heat_score": 88,
      "website_url": "https://openai.com",
      "num_diversity_spotlight_investments": 5,
      "facet_ids": [
        "aberdeen",
        "ai_insight",
        "apptopia"
      ],
      "ipo_status": "private",
      "founders": [
        {
          "type": "person",
          "name": "Andrej Karpathy",
          "permalink": "andrej-karpathy-7d6e",
          "uuid": "f88fffe4-06f9-4f6d-8680-3e6bdf7d7d6e",
          "url": "https://www.crunchbase.com/person/andrej-karpathy-7d6e",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/wrm65szoq3ik4usfgxia"
        },
        {
          "type": "person",
          "name": "Durk Kingma",
          "permalink": "durk-kingma",
          "uuid": "e42f2c7e-9aac-d3d3-6cff-806fdb91f207",
          "url": "https://www.crunchbase.com/person/durk-kingma",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/mdjxfcjfcygaaapvlyqa"
        }
      ],
      "num_employees_enum": "1001-5000",
      "num_contacts": 1359,
      "last_funding_type": "series_unknown",
      "categories": [
        {
          "type": "category",
          "name": "Agentic AI",
          "permalink": "agentic-ai-17fa",
          "uuid": "400037b5-8546-4a2c-98e1-7e7a165957dd",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/b8046d3bdcdf4b3fad3ceeb7a860acb7"
        },
        {
          "type": "category",
          "name": "AI Infrastructure",
          "permalink": "ai-infrastructure",
          "uuid": "a1d9a1d5-5e17-4649-8499-a81d86357203",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/6609a5b223b44adfa510e6e509fed0bc"
        }
      ],
      "rank_org_company": 2,
      "funding_stage": null,
      "diversity_spotlights": [
        {
          "type": "diversity_spotlight",
          "name": "LGBTQ+ Founded",
          "permalink": "lgbtq-plus-founded",
          "uuid": "c3e9166d-b006-45f2-b4f9-2295d125e1ea"
        },
        {
          "type": "diversity_spotlight",
          "name": "LGBTQ+ Led",
          "permalink": "lgbtq-plus-led",
          "uuid": "b824ddba-1cf7-425e-a1c0-275ded49fe29"
        }
      ],
      "acquirer": null
    }
  ],
  "total": 345093,
  "has_next_page": true,
  "pages": 1,
  "sort_by": "rank",
  "count": 15
}
```
