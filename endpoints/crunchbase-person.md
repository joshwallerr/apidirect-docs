# Crunchbase Person Details

Get a person's Crunchbase profile by permalink, UUID, URL or name. Returns the bio, main job and organization, social links, location, rank, counts of jobs, investments and event appearances, and the first items of their jobs, board roles, education, investments, events and news.

## Endpoint

```
GET /v1/crunchbase/person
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
| `person` | Yes | Person permalink (e.g. brian-chesky), UUID, Crunchbase URL or name |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `first_name` | string | First name |
| `facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `name` | string | Full name |
| `permalink` | string | Crunchbase permalink |
| `uuid` | string | Crunchbase UUID |
| `url` | string | Crunchbase page URL |
| `image_url` | string | Image URL |
| `primary_job_title` | string | Main job title |
| `short_description` | string | Short description |
| `rank_principal_investor` | integer | Rank among investors (1 is top) |
| `last_name` | string | Last name |
| `primary_organization` | object | Organization of the main job |
| `primary_organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `primary_organization.name` | string | Organization name |
| `primary_organization.permalink` | string | Crunchbase permalink |
| `primary_organization.uuid` | string | Crunchbase UUID |
| `primary_organization.url` | string | Crunchbase page URL |
| `primary_organization.image_url` | string | Image URL |
| `born_on` | string | Date of birth (YYYY-MM-DD) |
| `gender` | string | `male`, `female`, `non_binary`, `other` or `not_provided` |
| `rank_person` | integer | Rank among people (1 is top) |
| `locations` | array | Location, from city to continent |
| `locations[].type` | string | `location` |
| `locations[].name` | string | Place name |
| `locations[].permalink` | string | Crunchbase permalink |
| `locations[].uuid` | string | Crunchbase UUID |
| `locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `num_articles` | integer | Number of news articles |
| `rank_delta_d90` | number | Trend score over the last 90 days (movement in rank) |
| `title` | string | Title of the profile page |
| `num_current_advisor_jobs` | integer | Number of current board and advisory roles |
| `num_partner_investments` | integer | Number of investments led as a partner at a firm |
| `num_founded_organizations` | integer | Number of organizations founded |
| `num_portfolio_organizations` | integer | Number of portfolio companies |
| `num_event_appearances` | integer | Number of event appearances |
| `num_current_jobs` | integer | Number of current jobs |
| `facebook` | string | Facebook page URL |
| `linkedin` | string | LinkedIn page URL |
| `twitter` | string | X (Twitter) profile URL |
| `num_investments` | integer | Number of investments made |
| `location_groups` | array | Regions it belongs to (e.g. `San Francisco Bay Area`) |
| `location_groups[].type` | string | `location` |
| `location_groups[].name` | string | Region name |
| `location_groups[].permalink` | string | Crunchbase permalink |
| `location_groups[].uuid` | string | Crunchbase UUID |
| `description` | string | Biography |
| `lists` | object | First items of each list on the profile |
| `lists.partner_investments` | array | Investments led as a partner at a firm |
| `lists.partner_investments[].is_lead_investor` | boolean | Whether the investor led the round |
| `lists.partner_investments[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.partner_investments[].name` | string | Investment name (investor and round) |
| `lists.partner_investments[].permalink` | string | Crunchbase permalink |
| `lists.partner_investments[].uuid` | string | Crunchbase UUID |
| `lists.partner_investments[].organization` | object | The organization |
| `lists.partner_investments[].organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.partner_investments[].organization.name` | string | Organization name |
| `lists.partner_investments[].organization.permalink` | string | Crunchbase permalink |
| `lists.partner_investments[].organization.uuid` | string | Crunchbase UUID |
| `lists.partner_investments[].organization.url` | string | Crunchbase page URL |
| `lists.partner_investments[].organization.image_url` | string | Image URL |
| `lists.partner_investments[].funding_round` | object | The funding round |
| `lists.partner_investments[].funding_round.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.partner_investments[].funding_round.name` | string | Round name |
| `lists.partner_investments[].funding_round.permalink` | string | Crunchbase permalink |
| `lists.partner_investments[].funding_round.uuid` | string | Crunchbase UUID |
| `lists.partner_investments[].funding_round.url` | string | Crunchbase page URL |
| `lists.partner_investments[].funding_round.image_url` | string | Image URL |
| `lists.partner_investments[].investor` | object | The investor, a firm or a person |
| `lists.partner_investments[].investor.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.partner_investments[].investor.name` | string | Investor's name |
| `lists.partner_investments[].investor.permalink` | string | Crunchbase permalink |
| `lists.partner_investments[].investor.uuid` | string | Crunchbase UUID |
| `lists.partner_investments[].investor.url` | string | Crunchbase page URL |
| `lists.partner_investments[].investor.image_url` | string | Image URL |
| `lists.education` | array | Education |
| `lists.education[].subject` | string | Subject studied |
| `lists.education[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.education[].name` | string | Degree name (degree, subject and school) |
| `lists.education[].uuid` | string | Crunchbase UUID |
| `lists.education[].school` | object | The school |
| `lists.education[].school.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.education[].school.name` | string | School name |
| `lists.education[].school.permalink` | string | Crunchbase permalink |
| `lists.education[].school.uuid` | string | Crunchbase UUID |
| `lists.education[].school.url` | string | Crunchbase page URL |
| `lists.education[].school.image_url` | string | Image URL |
| `lists.education[].completed_on` | object | Completion date |
| `lists.education[].completed_on.value` | string | Date (YYYY-MM-DD) |
| `lists.education[].completed_on.precision` | string | How precise the date is (e.g. `year`, `month`) |
| `lists.education[].started_on` | object | Start date |
| `lists.education[].started_on.value` | string | Date (YYYY-MM-DD) |
| `lists.education[].started_on.precision` | string | How precise the date is (e.g. `year`, `month`) |
| `lists.education[].type_name` | string | Degree (e.g. `BFA`) |
| `lists.events` | array | Event appearances |
| `lists.events[].event` | object | The event |
| `lists.events[].event.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.events[].event.name` | string | Event name |
| `lists.events[].event.permalink` | string | Crunchbase permalink |
| `lists.events[].event.uuid` | string | Crunchbase UUID |
| `lists.events[].event.url` | string | Crunchbase page URL |
| `lists.events[].event.image_url` | string | Image URL |
| `lists.events[].type` | string | `event_appearance` |
| `lists.events[].name` | string | Appearance name (event, role and person) |
| `lists.events[].permalink` | string | Crunchbase permalink |
| `lists.events[].uuid` | string | Crunchbase UUID |
| `lists.events[].event_starts_on` | string | Event start date (YYYY-MM-DD) |
| `lists.events[].appearance_type` | string | Role at the event (e.g. `speaker`) |
| `lists.events[].event_locations` | array | Event location, from city to continent |
| `lists.events[].event_locations[].type` | string | `location` |
| `lists.events[].event_locations[].name` | string | Place name |
| `lists.events[].event_locations[].permalink` | string | Crunchbase permalink |
| `lists.events[].event_locations[].uuid` | string | Crunchbase UUID |
| `lists.events[].event_locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `lists.hubs_featuring` | array | Hubs that feature it |
| `lists.hubs_featuring[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.hubs_featuring[].name` | string | Hub name |
| `lists.hubs_featuring[].permalink` | string | Crunchbase permalink |
| `lists.hubs_featuring[].uuid` | string | Crunchbase UUID |
| `lists.hubs_featuring[].url` | string | Crunchbase page URL |
| `lists.hubs_featuring[].image_url` | string | Image URL |
| `lists.hubs_featuring[].rank_hub` | integer | Rank among hubs (1 is top) |
| `lists.board_and_advisory_roles` | array | Board and advisory roles |
| `lists.board_and_advisory_roles[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.board_and_advisory_roles[].name` | string | Role name (person, title and company) |
| `lists.board_and_advisory_roles[].permalink` | string | Crunchbase permalink |
| `lists.board_and_advisory_roles[].uuid` | string | Crunchbase UUID |
| `lists.board_and_advisory_roles[].organization` | object | The organization |
| `lists.board_and_advisory_roles[].organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.board_and_advisory_roles[].organization.name` | string | Organization name |
| `lists.board_and_advisory_roles[].organization.permalink` | string | Crunchbase permalink |
| `lists.board_and_advisory_roles[].organization.uuid` | string | Crunchbase UUID |
| `lists.board_and_advisory_roles[].organization.url` | string | Crunchbase page URL |
| `lists.board_and_advisory_roles[].organization.image_url` | string | Image URL |
| `lists.board_and_advisory_roles[].started_on` | object | Start date |
| `lists.board_and_advisory_roles[].started_on.value` | string | Date (YYYY-MM-DD) |
| `lists.board_and_advisory_roles[].started_on.precision` | string | How precise the date is (e.g. `year`, `month`) |
| `lists.board_and_advisory_roles[].title` | string | Role title |
| `lists.jobs` | array | Jobs |
| `lists.jobs[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.jobs[].name` | string | Job name (person, title and company) |
| `lists.jobs[].permalink` | string | Crunchbase permalink |
| `lists.jobs[].uuid` | string | Crunchbase UUID |
| `lists.jobs[].organization` | object | The organization |
| `lists.jobs[].organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.jobs[].organization.name` | string | Organization name |
| `lists.jobs[].organization.permalink` | string | Crunchbase permalink |
| `lists.jobs[].organization.uuid` | string | Crunchbase UUID |
| `lists.jobs[].organization.url` | string | Crunchbase page URL |
| `lists.jobs[].organization.image_url` | string | Image URL |
| `lists.jobs[].started_on` | object | Start date |
| `lists.jobs[].started_on.value` | string | Date (YYYY-MM-DD) |
| `lists.jobs[].started_on.precision` | string | How precise the date is (e.g. `year`, `month`) |
| `lists.jobs[].title` | string | Job title |
| `lists.news_and_activity` | object | News and activity |
| `lists.news_and_activity.count` | integer | Total number of news and activity items |
| `lists.news_and_activity.items` | array | Latest news and activity items |
| `lists.news_and_activity.items[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_and_activity.items[].name` | string | Headline of the article, or name of the record |
| `lists.news_and_activity.items[].permalink` | string | Crunchbase permalink |
| `lists.news_and_activity.items[].uuid` | string | Crunchbase UUID |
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
| `lists.news_and_activity.items[].activity_properties` | object | Details of the item |
| `lists.news_and_activity.items[].activity_properties.money_raised` | object | Amount raised, for a funding round item |
| `lists.news_and_activity.items[].activity_properties.money_raised.value` | integer | Amount in the original currency |
| `lists.news_and_activity.items[].activity_properties.money_raised.currency` | string | Currency code (e.g. `USD`) |
| `lists.news_and_activity.items[].activity_properties.money_raised.value_usd` | integer | Amount in US dollars |
| `lists.news_and_activity.items[].activity_properties.investment_type` | string | Round type, for a funding round item (e.g. `seed`) |
| `lists.news_and_activity.items[].activity_date` | string | Date of the item (YYYY-MM-DD) |
| `lists.news_and_activity.items[].activity_properties.author_name` | string | Author's name |
| `lists.news_and_activity.items[].activity_properties.url` | string | Article URL |
| `lists.news_and_activity.items[].activity_properties.thumbnail` | string | Thumbnail image URL |
| `lists.news_and_activity.items[].activity_properties.title` | string | Article headline |
| `lists.news_and_activity.items[].activity_properties.publisher` | string | Publisher |
| `lists.investments` | array | Investments made |
| `lists.investments[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investments[].name` | string | Investment name (investor and round) |
| `lists.investments[].permalink` | string | Crunchbase permalink |
| `lists.investments[].uuid` | string | Crunchbase UUID |
| `lists.investments[].organization` | object | The organization |
| `lists.investments[].organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investments[].organization.name` | string | Organization name |
| `lists.investments[].organization.permalink` | string | Crunchbase permalink |
| `lists.investments[].organization.uuid` | string | Crunchbase UUID |
| `lists.investments[].organization.url` | string | Crunchbase page URL |
| `lists.investments[].organization.image_url` | string | Image URL |
| `lists.investments[].funding_round` | object | The funding round |
| `lists.investments[].funding_round.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investments[].funding_round.name` | string | Round name |
| `lists.investments[].funding_round.permalink` | string | Crunchbase permalink |
| `lists.investments[].funding_round.uuid` | string | Crunchbase UUID |
| `lists.investments[].funding_round.url` | string | Crunchbase page URL |
| `lists.investments[].funding_round.image_url` | string | Image URL |
| `lists.investments[].is_lead_investor` | boolean | Whether the investor led the round |
| `lists.exits` | array | Portfolio exits |
| `lists.exits[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.exits[].name` | string | Company name |
| `lists.exits[].permalink` | string | Crunchbase permalink |
| `lists.exits[].uuid` | string | Crunchbase UUID |
| `lists.exits[].url` | string | Crunchbase page URL |
| `lists.exits[].image_url` | string | Image URL |
| `lists.exits[].short_description` | string | Short description |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/person?person=brian-chesky" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/person",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"person": "brian-chesky"}
)
print(response.json())
```

## Example Response

```json
{
  "first_name": "Brian",
  "facet_ids": [
    "investor",
    "rank"
  ],
  "type": "person",
  "name": "Brian Chesky",
  "permalink": "brian-chesky",
  "uuid": "650f8362-4182-b4db-20cd-cf58daa02214",
  "url": "https://www.crunchbase.com/person/brian-chesky",
  "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1487986158/ims3v0evzgajfz3awvae.png",
  "primary_job_title": "Co-Founder and Chief Executive Officer",
  "short_description": "Brian Chesky is based out of New York, New York, and is the Co-Founder, Chief Executive Officer, and Chairman of the Board at Airbnb. Brian ...",
  "rank_principal_investor": 44773,
  "last_name": "Chesky",
  "primary_organization": {
    "type": "organization",
    "name": "Airbnb",
    "permalink": "airbnb",
    "uuid": "bcb617c3-9e43-d5b0-1d14-82b795f2642f",
    "url": "https://www.crunchbase.com/organization/airbnb",
    "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/bomkrvppqn1pssoqsxqy"
  },
  "born_on": "1981-08-29",
  "gender": "male",
  "rank_person": 4239,
  "locations": [
    {
      "type": "location",
      "name": "New York",
      "permalink": "new-york-new-york",
      "uuid": "d64b7615-985c-fbf4-4aff-aa89d70c4050",
      "location_type": "city"
    },
    {
      "type": "location",
      "name": "New York",
      "permalink": "new-york-united-states",
      "uuid": "83ead471-332b-d02e-67b7-67279aed075b",
      "location_type": "region"
    }
  ],
  "num_articles": 1335,
  "rank_delta_d90": 5.8,
  "title": "Brian Chesky - Co-Founder and Chief Executive Officer @ Airbnb",
  "num_current_advisor_jobs": 1,
  "num_partner_investments": 1,
  "num_founded_organizations": 2,
  "num_portfolio_organizations": 6,
  "num_event_appearances": 9,
  "num_current_jobs": 1,
  "facebook": "http://www.facebook.com/brianchesky",
  "linkedin": "http://www.linkedin.com/in/brianchesky",
  "twitter": "https://x.com/bchesky",
  "num_investments": 7,
  "location_groups": [
    {
      "type": "location",
      "name": "Greater New York Area",
      "permalink": "greater-new-york-area",
      "uuid": "b16ebe2d-033d-4d01-abfd-e5fbf811dc2f"
    },
    {
      "type": "location",
      "name": "East Coast",
      "permalink": "east-coast-united-states",
      "uuid": "6c6b9ca5-966a-448b-8480-29b5a753f9ee"
    }
  ],
  "description": "Brian Chesky is based out of New York, New York, and is the Co-Founder, Chief Executive Officer, and Chairman of the Board at Airbnb. Brian  previously worked at Brian Chesky Design as a Principal. Brian Chesky attended Rhode Island School of Design.",
  "lists": {
    "partner_investments": [
      {
        "is_lead_investor": true,
        "type": "investment",
        "name": "Airbnb investment in Series A - Resy",
        "permalink": "airbnb-invested-in-resy-network-series-a--683904a3--306864e2",
        "uuid": "306864e2-6967-3b0e-5e4e-65d214c60f92",
        "organization": {
          "type": "organization",
          "name": "Resy",
          "permalink": "resy-network",
          "uuid": "c1db3fc2-9cdf-6ec6-1eb9-275022cc9454",
          "url": "https://www.crunchbase.com/organization/resy-network",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/tndcq68vpv2dnns370ot"
        },
        "funding_round": {
          "type": "funding_round",
          "name": "Series A - Resy",
          "permalink": "resy-network-series-a--683904a3",
          "uuid": "683904a3-1a72-91ec-cf30-6ab46ad16325",
          "url": "https://www.crunchbase.com/funding_round/resy-network-series-a--683904a3",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/tndcq68vpv2dnns370ot"
        },
        "investor": {
          "type": "organization",
          "name": "Airbnb",
          "permalink": "airbnb",
          "uuid": "bcb617c3-9e43-d5b0-1d14-82b795f2642f",
          "url": "https://www.crunchbase.com/organization/airbnb",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/bomkrvppqn1pssoqsxqy"
        }
      }
    ],
    "education": [
      {
        "subject": "Industrial Design",
        "type": "degree",
        "name": "BFA  Industrial Design @ Rhode Island School of Design",
        "uuid": "ce70382d-4775-3796-ab6e-5933ae5daeb3",
        "school": {
          "type": "organization",
          "name": "Rhode Island School of Design",
          "permalink": "rhode-island-school-of-design",
          "uuid": "6ea393ce-515d-c936-cf92-dd67c028e7a6",
          "url": "https://www.crunchbase.com/organization/rhode-island-school-of-design",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1466642212/ue3rhjjofkgy4yh0lntm.png"
        },
        "completed_on": {
          "value": "2004-01-01",
          "precision": "year"
        },
        "started_on": {
          "value": "1999-01-01",
          "precision": "year"
        },
        "type_name": "BFA"
      }
    ],
    "events": [
      {
        "event": {
          "type": "event",
          "name": "Skift Global Forum 2026",
          "permalink": "skift-global-forum",
          "uuid": "7fbdcc29-9ed1-4d48-a142-3be7592235c6",
          "url": "https://www.crunchbase.com/event/skift-global-forum",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/69ae35357b0f47158dc8f6cd59ba3cf4"
        },
        "type": "event_appearance",
        "name": "Skift Global Forum 2026's speaker - Brian Chesky",
        "permalink": "brian-chesky-speaker-skift-global-forum--f9aca77f",
        "uuid": "f9aca77f-6dab-462c-b911-fdda3cd04ebe",
        "event_starts_on": "2026-09-22",
        "appearance_type": "speaker",
        "event_locations": [
          {
            "type": "location",
            "name": "New York",
            "permalink": "new-york-new-york",
            "uuid": "d64b7615-985c-fbf4-4aff-aa89d70c4050",
            "location_type": "city"
          },
          {
            "type": "location",
            "name": "New York",
            "permalink": "new-york-united-states",
            "uuid": "83ead471-332b-d02e-67b7-67279aed075b",
            "location_type": "region"
          }
        ]
      }
    ],
    "hubs_featuring": [
      {
        "type": "hub",
        "name": "S P Jain School of Global Management Alumni Founded Companies",
        "permalink": "s-jain-school-of-global-management-alumni-founded-companies",
        "uuid": "7c1b10b6-179f-41b4-a6a0-1c1750bb2333",
        "url": "https://www.crunchbase.com/hub/s-jain-school-of-global-management-alumni-founded-companies",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1491719466/ikiiflohelu0fspvkqcd.png",
        "rank_hub": 110443
      },
      {
        "type": "hub",
        "name": "Grinnell College Alumni Founded Companies",
        "permalink": "grinnell-college-alumni-founded-companies",
        "uuid": "7bf12845-6ba7-4d3d-b9b3-1973724e519b",
        "url": "https://www.crunchbase.com/hub/grinnell-college-alumni-founded-companies",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1443476295/tjwipriecg8qtpburinq.jpg",
        "rank_hub": 87890
      }
    ],
    "board_and_advisory_roles": [
      {
        "type": "job",
        "name": "Brian Chesky Chairman of the Board @ Airbnb",
        "permalink": "brian-chesky-board-member-airbnb--14edf4db",
        "uuid": "14edf4db-06e9-45a4-86c8-403150e47b7c",
        "organization": {
          "type": "organization",
          "name": "Airbnb",
          "permalink": "airbnb",
          "uuid": "bcb617c3-9e43-d5b0-1d14-82b795f2642f",
          "url": "https://www.crunchbase.com/organization/airbnb",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/bomkrvppqn1pssoqsxqy"
        },
        "started_on": {
          "value": "2007-01-01",
          "precision": "year"
        },
        "title": "Chairman of the Board"
      }
    ],
    "jobs": [
      {
        "type": "job",
        "name": "Brian Chesky Co-Founder and Chief Executive Officer @ Airbnb",
        "permalink": "brian-chesky-executive-airbnb--88dc295d",
        "uuid": "88dc295d-e117-8d25-bb52-bf8223d0dee4",
        "organization": {
          "type": "organization",
          "name": "Airbnb",
          "permalink": "airbnb",
          "uuid": "bcb617c3-9e43-d5b0-1d14-82b795f2642f",
          "url": "https://www.crunchbase.com/organization/airbnb",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/bomkrvppqn1pssoqsxqy"
        },
        "started_on": {
          "value": "2007-10-01",
          "precision": "month"
        },
        "title": "Co-Founder and Chief Executive Officer"
      }
    ],
    "news_and_activity": {
      "count": 1342,
      "items": [
        {
          "type": "funding_round",
          "name": "Venture Round - The Six Bells",
          "permalink": "the-six-bells-series-unknown--f73e7613",
          "uuid": "f73e7613-445e-4385-ae6e-e90c39924140",
          "url": "https://www.crunchbase.com/funding_round/the-six-bells-series-unknown--f73e7613",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/dd4a56477709468d96e8a34a336eb07e",
          "activity_entities": [
            {
              "type": "person",
              "name": "Brian Chesky",
              "permalink": "brian-chesky",
              "uuid": "650f8362-4182-b4db-20cd-cf58daa02214",
              "url": "https://www.crunchbase.com/person/brian-chesky",
              "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1487986158/ims3v0evzgajfz3awvae.png",
              "role": "investor"
            },
            {
              "type": "organization",
              "name": "Female Founders Fund",
              "permalink": "female-founders-fund",
              "uuid": "0cf8b1f2-eb34-c205-6eea-d72d2a33ebff",
              "url": "https://www.crunchbase.com/organization/female-founders-fund",
              "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/fi6bjuluou3soiuvnjc8",
              "role": "investor"
            }
          ],
          "activity_properties": {
            "money_raised": {
              "value": 6170382,
              "currency": "USD",
              "value_usd": 6170382
            },
            "investment_type": "series_unknown",
            "author_name": null,
            "url": null,
            "thumbnail": null,
            "title": null,
            "publisher": null
          },
          "activity_date": "2026-02-02"
        }
      ]
    },
    "investments": [
      {
        "type": "investment",
        "name": "Brian Chesky investment in Venture Round - The Six Bells",
        "permalink": "brian-chesky-invested-in-the-six-bells-series-unknown--f73e7613--07cf7fab",
        "uuid": "07cf7fab-5412-483a-9cd6-d3c1a685e546",
        "organization": {
          "type": "organization",
          "name": "The Six Bells",
          "permalink": "the-six-bells",
          "uuid": "0b994e82-dbde-4817-8ce7-611de7cd368a",
          "url": "https://www.crunchbase.com/organization/the-six-bells",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/dd4a56477709468d96e8a34a336eb07e"
        },
        "funding_round": {
          "type": "funding_round",
          "name": "Venture Round - The Six Bells",
          "permalink": "the-six-bells-series-unknown--f73e7613",
          "uuid": "f73e7613-445e-4385-ae6e-e90c39924140",
          "url": "https://www.crunchbase.com/funding_round/the-six-bells-series-unknown--f73e7613",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/dd4a56477709468d96e8a34a336eb07e"
        },
        "is_lead_investor": null
      }
    ],
    "exits": [
      {
        "type": "organization",
        "name": "Summly",
        "permalink": "summly",
        "uuid": "f8e5a684-00e8-444c-085b-b9b6bf8ea183",
        "url": "https://www.crunchbase.com/organization/summly",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1397761169/f084c65aefddc3b482805e037c71b8ba.png",
        "short_description": "Summly is a web platform and smartphone app that provides algorithmically-generated summaries from thousands of sources."
      },
      {
        "type": "organization",
        "name": "Socialcam",
        "permalink": "socialcam",
        "uuid": "0c60465f-db76-a7c9-2501-be5b42316a5e",
        "url": "https://www.crunchbase.com/organization/socialcam",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1397182019/a2fc466b773176c7b4625b69d26dbd24.png",
        "short_description": "SocialCam is a mobile app for Android and the iPhone that allows users to capture, edit, share and view videos online."
      }
    ]
  }
}
```
