# Crunchbase Hub Details

Get a Crunchbase hub by permalink, UUID, URL or name. Returns the hub's description, number of organizations, people and events, its organizations' funding, IPO and acquisition totals, and its top movers, investors, recent rounds, acquisitions, people, events and news.

## Endpoint

```
GET /v1/crunchbase/hub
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
| `hub` | Yes | Hub permalink (e.g. travel-companies), UUID, Crunchbase URL or name |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `name` | string | Hub name |
| `permalink` | string | Crunchbase permalink |
| `uuid` | string | Crunchbase UUID |
| `url` | string | Crunchbase page URL |
| `image_url` | string | Image URL |
| `short_description` | string | Short description |
| `event_num` | integer | Number of events in the hub |
| `categories` | array | Industries |
| `categories[].type` | string | `category` |
| `categories[].name` | string | Industry name |
| `categories[].permalink` | string | Crunchbase permalink |
| `categories[].uuid` | string | Crunchbase UUID |
| `categories[].image_url` | string | Image URL |
| `person_num` | integer | Number of people in the hub |
| `title` | string | Title of the profile page |
| `rank_hub` | integer | Rank among hubs (1 is top) |
| `facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `org_num` | integer | Number of organizations in the hub |
| `org_percent_acquired` | number | Share of the hub's organizations that were acquired, as a fraction |
| `org_num_company_non_profit` | integer | Number of non-profit organizations in the hub |
| `org_num_company_for_profit` | integer | Number of for-profit organizations in the hub |
| `org_percent_public` | number | Share of the hub's organizations that are public, as a fraction |
| `org_top_funding_types` | array | Most common round types among the hub's organizations (e.g. `seed`, `series_a`) |
| `org_top_investor_types` | array | Most common investor types in the hub (e.g. `accelerator`, `venture_capital`) |
| `org_percent_non_profit` | number | Share of the hub's organizations that are non-profits, as a fraction |
| `org_founded_on_avg` | string | Average founding date of the hub's organizations (YYYY-MM-DD) |
| `org_num_founders` | integer | Number of founders of the hub's organizations |
| `org_rank_avg` | number | Average rank of the hub's organizations |
| `org_ipo_valuation_total` | object | Total valuation at IPO of the hub's public organizations |
| `org_ipo_valuation_total.value` | integer | Amount in the original currency |
| `org_ipo_valuation_total.currency` | string | Currency code (e.g. `USD`) |
| `org_ipo_valuation_total.value_usd` | integer | Amount in US dollars |
| `org_went_public_on_avg` | string | Average IPO date of the hub's public organizations (YYYY-MM-DD) |
| `org_ipo_valuation_median` | object | Median valuation at IPO of the hub's public organizations |
| `org_ipo_valuation_median.value` | integer | Amount in the original currency |
| `org_ipo_valuation_median.currency` | string | Currency code (e.g. `USD`) |
| `org_ipo_valuation_median.value_usd` | integer | Amount in US dollars |
| `org_ipo_amount_raised_median` | object | Median amount raised at IPO by the hub's organizations |
| `org_ipo_amount_raised_median.value` | integer | Amount in the original currency |
| `org_ipo_amount_raised_median.currency` | string | Currency code (e.g. `USD`) |
| `org_ipo_amount_raised_median.value_usd` | integer | Amount in US dollars |
| `org_percent_delisted` | number | Share of the hub's organizations that were delisted, as a fraction |
| `org_num_acquisitions` | integer | Number of acquisitions made by the hub's organizations |
| `category_groups` | array | Industry groups |
| `category_groups[].type` | string | `category_group` |
| `category_groups[].name` | string | Industry group name |
| `category_groups[].permalink` | string | Crunchbase permalink |
| `category_groups[].uuid` | string | Crunchbase UUID |
| `principal_num_investments` | integer | Number of investments made by the hub's organizations and people |
| `principal_num_lead_investments` | integer | Number of investments led by the hub's organizations and people |
| `org_ipo_amount_raised_total` | object | Total amount raised at IPO by the hub's organizations |
| `org_ipo_amount_raised_total.value` | integer | Amount in the original currency |
| `org_ipo_amount_raised_total.currency` | string | Currency code (e.g. `USD`) |
| `org_ipo_amount_raised_total.value_usd` | integer | Amount in US dollars |
| `org_num_ipos` | integer | Number of IPOs of the hub's organizations |
| `org_num_investors` | integer | Number of investors in the hub's organizations |
| `org_num_lead_investors` | integer | Number of lead investors in the hub's organizations |
| `org_num_parent_organizations` | integer | Number of parent organizations of the hub's organizations |
| `org_num_sub_organizations` | integer | Number of sub-organizations of the hub's organizations |
| `org_funding_total` | object | Total funding raised by the hub's organizations |
| `org_funding_total.value` | integer | Amount in the original currency |
| `org_funding_total.currency` | string | Currency code (e.g. `USD`) |
| `org_funding_total.value_usd` | integer | Amount in US dollars |
| `org_num_funding_rounds` | integer | Number of funding rounds raised by the hub's organizations |
| `org_num_funding_rounds_median` | integer | Median number of funding rounds per organization in the hub |
| `description` | string | Full description |
| `principal_num_investments_median` | integer | Median number of investments per investor among the hub's organizations and people |
| `principal_num_lead_investments_median` | integer | Median number of investments led per investor among the hub's organizations and people |
| `lists` | object | First items of each list on the profile |
| `lists.org_top_rank_delta_d30` | array | Companies with the highest 30-day trend score |
| `lists.org_top_rank_delta_d30[].rank_delta_d30` | number | Trend score over the last 30 days (movement in rank) |
| `lists.org_top_rank_delta_d30[].rank_org` | integer | Rank among all organizations (1 is top) |
| `lists.org_top_rank_delta_d30[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.org_top_rank_delta_d30[].name` | string | Company name |
| `lists.org_top_rank_delta_d30[].permalink` | string | Crunchbase permalink |
| `lists.org_top_rank_delta_d30[].uuid` | string | Crunchbase UUID |
| `lists.org_top_rank_delta_d30[].url` | string | Crunchbase page URL |
| `lists.org_top_rank_delta_d30[].image_url` | string | Image URL |
| `lists.news_and_activity` | object | News and activity |
| `lists.news_and_activity.count` | integer | Total number of news and activity items |
| `lists.news_and_activity.items` | array | Latest news and activity items |
| `lists.news_and_activity.items[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_and_activity.items[].name` | string | Headline of the article, or name of the record |
| `lists.news_and_activity.items[].uuid` | string | Crunchbase UUID |
| `lists.news_and_activity.items[].activity_properties` | object | Details of the item |
| `lists.news_and_activity.items[].activity_properties.url` | string | Article URL |
| `lists.news_and_activity.items[].activity_properties.title` | string | Article headline |
| `lists.news_and_activity.items[].activity_properties.publisher` | string | Publisher |
| `lists.news_and_activity.items[].activity_date` | string | Date of the item (YYYY-MM-DD) |
| `lists.news_and_activity.items[].activity_properties.author_name` | string | Author's name |
| `lists.org_investors` | array | Investors in the hub's organizations |
| `lists.org_investors[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.org_investors[].name` | string | Investor's name |
| `lists.org_investors[].permalink` | string | Crunchbase permalink |
| `lists.org_investors[].uuid` | string | Crunchbase UUID |
| `lists.org_investors[].url` | string | Crunchbase page URL |
| `lists.org_investors[].image_url` | string | Image URL |
| `lists.org_investors[].locations` | array | Location, from city to continent |
| `lists.org_investors[].locations[].type` | string | `location` |
| `lists.org_investors[].locations[].name` | string | Place name |
| `lists.org_investors[].locations[].permalink` | string | Crunchbase permalink |
| `lists.org_investors[].locations[].uuid` | string | Crunchbase UUID |
| `lists.org_investors[].locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `lists.principal_investments` | array | Investments made by the hub's organizations and people |
| `lists.principal_investments[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.principal_investments[].name` | string | Investment name (investor and round) |
| `lists.principal_investments[].permalink` | string | Crunchbase permalink |
| `lists.principal_investments[].uuid` | string | Crunchbase UUID |
| `lists.principal_investments[].funding_round` | object | The funding round |
| `lists.principal_investments[].funding_round.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.principal_investments[].funding_round.name` | string | Round name |
| `lists.principal_investments[].funding_round.permalink` | string | Crunchbase permalink |
| `lists.principal_investments[].funding_round.uuid` | string | Crunchbase UUID |
| `lists.principal_investments[].funding_round.url` | string | Crunchbase page URL |
| `lists.principal_investments[].funding_round.image_url` | string | Image URL |
| `lists.principal_investments[].investor` | object | The investor, a firm or a person |
| `lists.principal_investments[].investor.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.principal_investments[].investor.name` | string | Investor's name |
| `lists.principal_investments[].investor.permalink` | string | Crunchbase permalink |
| `lists.principal_investments[].investor.uuid` | string | Crunchbase UUID |
| `lists.principal_investments[].investor.url` | string | Crunchbase page URL |
| `lists.principal_investments[].investor.image_url` | string | Image URL |
| `lists.event` | array | Events in the hub |
| `lists.event[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.event[].name` | string | Event name |
| `lists.event[].permalink` | string | Crunchbase permalink |
| `lists.event[].uuid` | string | Crunchbase UUID |
| `lists.event[].url` | string | Crunchbase page URL |
| `lists.event[].image_url` | string | Image URL |
| `lists.event[].starts_on` | string | Start date (YYYY-MM-DD) |
| `lists.event[].locations` | array | Location, from city to continent |
| `lists.event[].locations[].type` | string | `location` |
| `lists.event[].locations[].name` | string | Place name |
| `lists.event[].locations[].permalink` | string | Crunchbase permalink |
| `lists.event[].locations[].uuid` | string | Crunchbase UUID |
| `lists.event[].locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `lists.event[].rank_event` | integer | Rank among events (1 is top) |
| `lists.org_funding_rounds` | array | Funding rounds raised by the hub's organizations |
| `lists.org_funding_rounds[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.org_funding_rounds[].name` | string | Round name |
| `lists.org_funding_rounds[].permalink` | string | Crunchbase permalink |
| `lists.org_funding_rounds[].uuid` | string | Crunchbase UUID |
| `lists.org_funding_rounds[].url` | string | Crunchbase page URL |
| `lists.org_funding_rounds[].image_url` | string | Image URL |
| `lists.org_funding_rounds[].num_investors` | integer | Number of investors |
| `lists.org_acquisitions` | array | Acquisitions involving the hub's organizations |
| `lists.org_acquisitions[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.org_acquisitions[].name` | string | Deal name |
| `lists.org_acquisitions[].permalink` | string | Crunchbase permalink |
| `lists.org_acquisitions[].uuid` | string | Crunchbase UUID |
| `lists.org_acquisitions[].url` | string | Crunchbase page URL |
| `lists.org_acquisitions[].image_url` | string | Image URL |
| `lists.org_acquisitions[].acquirer` | object | Acquiring company |
| `lists.org_acquisitions[].acquirer.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.org_acquisitions[].acquirer.name` | string | Acquiring company's name |
| `lists.org_acquisitions[].acquirer.permalink` | string | Crunchbase permalink |
| `lists.org_acquisitions[].acquirer.uuid` | string | Crunchbase UUID |
| `lists.org_acquisitions[].acquirer.url` | string | Crunchbase page URL |
| `lists.org_acquisitions[].acquirer.image_url` | string | Image URL |
| `lists.org_acquisitions[].acquirer.role` | string | `acquirer` |
| `lists.person` | array | People in the hub |
| `lists.person[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.person[].name` | string | Full name |
| `lists.person[].permalink` | string | Crunchbase permalink |
| `lists.person[].uuid` | string | Crunchbase UUID |
| `lists.person[].url` | string | Crunchbase page URL |
| `lists.person[].image_url` | string | Image URL |
| `lists.person[].primary_job_title` | string | Main job title |
| `lists.person[].primary_organization` | object | Organization of the main job |
| `lists.person[].primary_organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.person[].primary_organization.name` | string | Organization name |
| `lists.person[].primary_organization.permalink` | string | Crunchbase permalink |
| `lists.person[].primary_organization.uuid` | string | Crunchbase UUID |
| `lists.person[].primary_organization.url` | string | Crunchbase page URL |
| `lists.person[].primary_organization.image_url` | string | Image URL |
| `lists.person[].rank_person` | integer | Rank among people (1 is top) |
| `lists.org_recent_funding_rounds` | array | Recent funding rounds raised by the hub's organizations |
| `lists.org_recent_funding_rounds[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.org_recent_funding_rounds[].name` | string | Round name |
| `lists.org_recent_funding_rounds[].permalink` | string | Crunchbase permalink |
| `lists.org_recent_funding_rounds[].uuid` | string | Crunchbase UUID |
| `lists.org_recent_funding_rounds[].url` | string | Crunchbase page URL |
| `lists.org_recent_funding_rounds[].image_url` | string | Image URL |
| `lists.org_recent_funding_rounds[].funded_organization` | object | Company that raised the round |
| `lists.org_recent_funding_rounds[].funded_organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.org_recent_funding_rounds[].funded_organization.name` | string | Name of the company that raised the round |
| `lists.org_recent_funding_rounds[].funded_organization.permalink` | string | Crunchbase permalink |
| `lists.org_recent_funding_rounds[].funded_organization.uuid` | string | Crunchbase UUID |
| `lists.org_recent_funding_rounds[].funded_organization.url` | string | Crunchbase page URL |
| `lists.org_recent_funding_rounds[].funded_organization.image_url` | string | Image URL |
| `lists.org_recent_funding_rounds[].funded_organization.role` | string | `investee` |
| `organization` | object | Organization the hub is built around, such as the investor of a portfolio hub |
| `organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `organization.name` | string | Organization name |
| `organization.permalink` | string | Crunchbase permalink |
| `organization.uuid` | string | Crunchbase UUID |
| `organization.url` | string | Crunchbase page URL |
| `organization.image_url` | string | Image URL |
| `lists.news_and_activity.items[].permalink` | string | Crunchbase permalink |
| `lists.news_and_activity.items[].url` | string | Crunchbase page URL |
| `lists.news_and_activity.items[].image_url` | string | Image URL |
| `lists.news_and_activity.items[].activity_entities` | array | Records the item is about |
| `lists.news_and_activity.items[].activity_entities[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_and_activity.items[].activity_entities[].name` | string | Name of the linked record |
| `lists.news_and_activity.items[].activity_entities[].permalink` | string | Crunchbase permalink |
| `lists.news_and_activity.items[].activity_entities[].uuid` | string | Crunchbase UUID |
| `lists.news_and_activity.items[].activity_entities[].url` | string | Crunchbase page URL |
| `lists.news_and_activity.items[].activity_entities[].image_url` | string | Image URL |
| `lists.news_and_activity.items[].activity_entities[].role` | string | Role of the record in the item (e.g. `investor`, `investee`) |
| `lists.news_and_activity.items[].activity_properties.investment_type` | string | Round type, for a funding round item (e.g. `seed`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/hub?hub=travel-companies" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/hub",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"hub": "travel-companies"}
)
print(response.json())
```

## Example Response

```json
{
  "type": "hub",
  "name": "Travel Companies (Top 10K)",
  "permalink": "travel-companies",
  "uuid": "54c26056-4813-485f-abb0-c62b4a16688e",
  "url": "https://www.crunchbase.com/hub/travel-companies",
  "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/iszrtncgcdshl5ftfgze",
  "short_description": "The top 10,000 companies and startups in the travel space, by Crunchbase rank.",
  "event_num": 51,
  "categories": [
    {
      "type": "category",
      "name": "Travel",
      "permalink": "travel",
      "uuid": "8672f521-ce9a-e851-adff-c35d2441a0ad",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/a6a6e9a41aa44c11af80dfffe5720c96"
    }
  ],
  "person_num": 950,
  "title": "List of top Travel Companies (Top 10K)",
  "rank_hub": 448,
  "facet_ids": [
    "rank"
  ],
  "org_num": 9944,
  "org_percent_acquired": 0.0538012872083669,
  "org_num_company_non_profit": 188,
  "org_num_company_for_profit": 9722,
  "org_percent_public": 0.0182019308125503,
  "org_top_funding_types": [
    "grant",
    "pre_seed",
    "seed"
  ],
  "org_top_investor_types": [
    "accelerator",
    "co_working_space",
    "entrepreneurship_program"
  ],
  "org_percent_non_profit": 0.0189058728881738,
  "org_founded_on_avg": "2006-04-03",
  "org_num_founders": 6649,
  "org_rank_avg": 463658.250703942,
  "org_ipo_valuation_total": {
    "value": 274749356014,
    "currency": "USD",
    "value_usd": 274749356014
  },
  "org_went_public_on_avg": "2011-04-17",
  "org_ipo_valuation_median": {
    "value": 921665850,
    "currency": "USD",
    "value_usd": 921665850
  },
  "org_ipo_amount_raised_median": {
    "value": 163500000,
    "currency": "USD",
    "value_usd": 163500000
  },
  "org_percent_delisted": 0.00201126307320998,
  "org_num_acquisitions": 1476,
  "category_groups": [
    {
      "type": "category_group",
      "name": "Travel and Tourism",
      "permalink": "travel-and-tourism",
      "uuid": "2c1d0b56-8f0e-4d94-a102-53d32a969d35"
    }
  ],
  "principal_num_investments": 982,
  "principal_num_lead_investments": 451,
  "org_ipo_amount_raised_total": {
    "value": 25991225666,
    "currency": "USD",
    "value_usd": 25991225666
  },
  "org_num_ipos": 248,
  "org_num_investors": 10063,
  "org_num_lead_investors": 3256,
  "org_num_parent_organizations": 412,
  "org_num_sub_organizations": 886,
  "org_funding_total": {
    "value": 334150024986,
    "currency": "USD",
    "value_usd": 334150024986
  },
  "org_num_funding_rounds": 7420,
  "org_num_funding_rounds_median": 2,
  "description": "The top 10,000 companies and startups in the travel space, by Crunchbase rank.\n\nThis list of companies and startups in the travel space provides data on their funding history, investment activities, and acquisition trends. Insights about top trending companies, startups, investments and M&A activities, notable investors of these companies, their management team, and recent news are also included.",
  "principal_num_investments_median": 1,
  "principal_num_lead_investments_median": 1,
  "lists": {
    "org_top_rank_delta_d30": [
      {
        "rank_delta_d30": 9.9,
        "rank_org": 2276,
        "type": "organization",
        "name": "PRISM",
        "permalink": "prism-d0e9",
        "uuid": "b95c8a06-fd0e-49c0-97cf-64064a98d0e9",
        "url": "https://www.crunchbase.com/organization/prism-d0e9",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/31548588c05c43719558ab8e246d0aa7"
      },
      {
        "rank_delta_d30": 9.9,
        "rank_org": 3249,
        "type": "organization",
        "name": "JetSMART",
        "permalink": "jetsmart-6b7f",
        "uuid": "7d238bf0-1dae-436f-b966-9be962966b7f",
        "url": "https://www.crunchbase.com/organization/jetsmart-6b7f",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/xfglbmmu96wbiypqggxd"
      }
    ],
    "news_and_activity": {
      "count": 249961,
      "items": [
        {
          "type": "press_reference",
          "name": "Acko files draft papers for ₹1,250 crore IPO, plans fresh share issue",
          "uuid": "068a89a5-7268-43ce-bec2-ca31cbcb3d1b",
          "activity_properties": {
            "url": "https://www.business-standard.com/companies/news/acko-files-draft-papers-for-1-250-crore-ipo-plans-fresh-share-issue-126122200076_1.html",
            "title": "Acko files draft papers for ₹1,250 crore IPO, plans fresh share issue",
            "publisher": "Business Standard India",
            "author_name": "Business Standard",
            "investment_type": null
          },
          "activity_date": "2026-12-22",
          "permalink": null,
          "url": null,
          "image_url": null,
          "activity_entities": []
        },
        {
          "type": "press_reference",
          "name": "Year-End Travel Projected at 121.46 Million, a Hair Below the Record",
          "uuid": "11a734f4-5872-4dba-8295-d443c9bd341c",
          "activity_properties": {
            "url": "https://www.prnewswire.com/news-releases/year-end-travel-projected-at-121-46-million-a-hair-below-the-record-302973463.html",
            "title": "Year-End Travel Projected at 121.46 Million, a Hair Below the Record",
            "publisher": "PR Newswire",
            "author_name": "Equity Insider",
            "investment_type": null
          },
          "activity_date": "2026-12-22",
          "permalink": null,
          "url": null,
          "image_url": null,
          "activity_entities": []
        }
      ]
    },
    "org_investors": [
      {
        "type": "organization",
        "name": "Y Combinator",
        "permalink": "y-combinator",
        "uuid": "73633ee4-ea65-2967-6c5d-9b5fec7d2d5e",
        "url": "https://www.crunchbase.com/organization/y-combinator",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/f8dff461b45e44209412e76c88ee2563",
        "locations": [
          {
            "type": "location",
            "name": "Mountain View",
            "permalink": "mountain-view-california",
            "uuid": "37bfe551-197e-0226-9a80-5d7bec8a50dd",
            "location_type": "city"
          },
          {
            "type": "location",
            "name": "California",
            "permalink": "california-united-states",
            "uuid": "eb879a83-c91a-121e-0bb8-829782dbcf04",
            "location_type": "region"
          }
        ]
      }
    ],
    "principal_investments": [
      {
        "type": "investment",
        "name": "Japan Aerospace Exploration Agency investment in Grant - KIOXIA Corporation",
        "permalink": "japan-aerospace-exploration-agency-invested-in-kioxia-corporation-grant--2d503b0f--9de0fdf0",
        "uuid": "9de0fdf0-fb34-4be6-b209-81e56b89bb00",
        "funding_round": {
          "type": "funding_round",
          "name": "Grant - KIOXIA Corporation",
          "permalink": "kioxia-corporation-grant--2d503b0f",
          "uuid": "2d503b0f-72bc-4eff-ae78-0d16d5d5c33c",
          "url": "https://www.crunchbase.com/funding_round/kioxia-corporation-grant--2d503b0f",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/6d4d352a67e14a52a73d2aa832327ec8"
        },
        "investor": {
          "type": "organization",
          "name": "Japan Aerospace Exploration Agency",
          "permalink": "japan-aerospace-exploration-agency",
          "uuid": "ac5611d0-cfc9-e14d-bfa5-46e39c5e3b0b",
          "url": "https://www.crunchbase.com/organization/japan-aerospace-exploration-agency",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1493963350/jkder0lvi3srbvcug7je.png"
        }
      }
    ],
    "event": [
      {
        "type": "event",
        "name": "Africa MICE Summit 2026",
        "permalink": "africa-mice-summit-2026",
        "uuid": "acbd0ec9-4483-4364-bda4-d22acebe87e3",
        "url": "https://www.crunchbase.com/event/africa-mice-summit-2026",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/aae86bb69f484b70b15b15aaa63363d2",
        "starts_on": "2026-11-29",
        "locations": [
          {
            "type": "location",
            "name": "Mombasa",
            "permalink": "mombasa-coast",
            "uuid": "3e80df7f-ce73-0f84-0e3f-ebac217a8528",
            "location_type": "city"
          },
          {
            "type": "location",
            "name": "Coast",
            "permalink": "coast-kenya",
            "uuid": "07e90de4-0ebf-f9de-2da4-f3c279e4da21",
            "location_type": "region"
          }
        ],
        "rank_event": 466
      }
    ],
    "org_funding_rounds": [
      {
        "type": "funding_round",
        "name": "Private Equity Round - Cruise Planners",
        "permalink": "cruise-planners-private-equity--fb0be91c",
        "uuid": "fb0be91c-c45f-497b-8ce4-f00378ff17fe",
        "url": "https://www.crunchbase.com/funding_round/cruise-planners-private-equity--fb0be91c",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1425988728/qbrq2kghp4n6vdn8muvo.jpg",
        "num_investors": 1
      },
      {
        "type": "funding_round",
        "name": "Seed Round - Voyage Labs",
        "permalink": "voyage-labs-seed--c1428dfe",
        "uuid": "c1428dfe-03e8-48fe-9b92-3cd39991bf3f",
        "url": "https://www.crunchbase.com/funding_round/voyage-labs-seed--c1428dfe",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/54882321fd1a436ebf97777d4b901e13",
        "num_investors": 23
      }
    ],
    "org_acquisitions": [
      {
        "type": "acquisition",
        "name": "Yatra acquired by ixigo",
        "permalink": "ixigo-com-2-acquires-yatra-online--e454375a",
        "uuid": "e454375a-c8e7-4ead-8cf8-0c1db23c5c66",
        "url": "https://www.crunchbase.com/acquisition/ixigo-com-2-acquires-yatra-online--e454375a",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/andgdfg3piysqdkabjuu",
        "acquirer": {
          "type": "organization",
          "name": "ixigo",
          "permalink": "ixigo-com-2",
          "uuid": "cf15aa26-b5cb-b0bf-5a80-39fbcaeab36b",
          "url": "https://www.crunchbase.com/organization/ixigo-com-2",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/iszrtncgcdshl5ftfgze",
          "role": "acquirer"
        }
      },
      {
        "type": "acquisition",
        "name": "Sky Adventures acquired by Pursuit",
        "permalink": "pursuit-acquires-sky-adventures--234ee8cf",
        "uuid": "234ee8cf-d2f5-40a4-8d0a-215f9ee8f60e",
        "url": "https://www.crunchbase.com/acquisition/pursuit-acquires-sky-adventures--234ee8cf",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/feeb8365b33b4b49b1c14ef6b17658d3",
        "acquirer": {
          "type": "organization",
          "name": "Pursuit",
          "permalink": "pursuit",
          "uuid": "e999249e-e44e-5f36-0a7c-1feaf476661d",
          "url": "https://www.crunchbase.com/organization/pursuit",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1397183395/49cd1d74eeb4384d78c16f9b37915d2e.png",
          "role": "acquirer"
        }
      }
    ],
    "person": [
      {
        "type": "person",
        "name": "Garib Mehdiyev",
        "permalink": "garib-mehdiyev",
        "uuid": "e08e4159-d835-0066-4547-c88fc71d99df",
        "url": "https://www.crunchbase.com/person/garib-mehdiyev",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/5f523c09e49a493581e3b06b258fb524",
        "primary_job_title": "CTO & Co Founder",
        "primary_organization": {
          "type": "organization",
          "name": "WeTravel",
          "permalink": "wetravel",
          "uuid": "b5bd36c1-b0f1-7c42-1c53-ac8ed7e4d1f3",
          "url": "https://www.crunchbase.com/organization/wetravel",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1442651096/dubdipagjima3g946atm.png"
        },
        "rank_person": 332
      },
      {
        "type": "person",
        "name": "Patrick Andrae",
        "permalink": "dr--patrick-andrae",
        "uuid": "88ac1d2f-2050-f3cf-350f-0ceef75da68e",
        "url": "https://www.crunchbase.com/person/dr--patrick-andrae",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1428926072/pwlhxj5ybddkee9neth3.png",
        "primary_job_title": "Co-Founder & CEO",
        "primary_organization": {
          "type": "organization",
          "name": "HomeToGo",
          "permalink": "hometogo",
          "uuid": "434f01e8-220a-9bfc-9fb0-f2011f8eb25c",
          "url": "https://www.crunchbase.com/organization/hometogo",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/kobuq9o8ycirlunhnu77"
        },
        "rank_person": 382
      }
    ],
    "org_recent_funding_rounds": [
      {
        "type": "funding_round",
        "name": "Post-IPO Debt - Fattal Hotel Group",
        "permalink": "fattal-hotel-group-post-ipo-debt--a37e07ff",
        "uuid": "a37e07ff-3d8a-4858-8cc0-377c0b9aeffa",
        "url": "https://www.crunchbase.com/funding_round/fattal-hotel-group-post-ipo-debt--a37e07ff",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/fee5f628227640f4882d753ee950f83e",
        "funded_organization": {
          "type": "organization",
          "name": "Fattal Hotel Group",
          "permalink": "fattal-hotel-group",
          "uuid": "026cba44-4eeb-4baa-a6a5-faefd3acc9c6",
          "url": "https://www.crunchbase.com/organization/fattal-hotel-group",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/fee5f628227640f4882d753ee950f83e",
          "role": "investee"
        }
      },
      {
        "type": "funding_round",
        "name": "Debt Financing - JetSMART",
        "permalink": "jetsmart-6b7f-debt-financing--40eb5140",
        "uuid": "40eb5140-f717-437b-8e15-705362099d05",
        "url": "https://www.crunchbase.com/funding_round/jetsmart-6b7f-debt-financing--40eb5140",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/xfglbmmu96wbiypqggxd",
        "funded_organization": {
          "type": "organization",
          "name": "JetSMART",
          "permalink": "jetsmart-6b7f",
          "uuid": "7d238bf0-1dae-436f-b966-9be962966b7f",
          "url": "https://www.crunchbase.com/organization/jetsmart-6b7f",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/xfglbmmu96wbiypqggxd",
          "role": "investee"
        }
      }
    ]
  },
  "organization": null
}
```
