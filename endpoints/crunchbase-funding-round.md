# Crunchbase Funding Round Details

Get a Crunchbase funding round by permalink, UUID or URL. Returns the round type, funded company, number of investors and partners, whether it is equity, the first investors with their partners, the lead investors and news.

## Endpoint

```
GET /v1/crunchbase/funding-round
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
| `funding_round` | Yes | Funding round permalink (e.g. airbnb-series-a--d9d8b0aa), UUID or Crunchbase URL |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `num_investors` | integer | Number of investors |
| `is_equity` | boolean | Whether it is an equity round |
| `investment_type` | string | Round type (e.g. `seed`, `series_a`, `post_ipo_debt`) |
| `funded_organization` | object | Company that raised the round |
| `funded_organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `funded_organization.name` | string | Name of the company that raised the round |
| `funded_organization.permalink` | string | Crunchbase permalink |
| `funded_organization.uuid` | string | Crunchbase UUID |
| `funded_organization.url` | string | Crunchbase page URL |
| `funded_organization.image_url` | string | Image URL |
| `funded_organization.role` | string | `investee` |
| `type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `name` | string | Round name (e.g. `Venture Round - Airbnb`) |
| `permalink` | string | Crunchbase permalink |
| `uuid` | string | Crunchbase UUID |
| `url` | string | Crunchbase page URL |
| `image_url` | string | Image URL |
| `rank_funding_round` | integer | Rank among funding rounds (1 is top) |
| `num_partners` | integer | Number of investor partners who worked on the round |
| `lists` | object | First items of each list on the profile |
| `lists.news_and_activity` | object | News and activity |
| `lists.news_and_activity.count` | integer | Total number of news and activity items |
| `lists.news_and_activity.items` | array | Latest news and activity items |
| `lists.news_and_activity.items[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_and_activity.items[].name` | string | Headline of the article, or name of the record |
| `lists.news_and_activity.items[].uuid` | string | Crunchbase UUID |
| `lists.news_and_activity.items[].activity_entities` | array | Records the item is about |
| `lists.news_and_activity.items[].activity_entities[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_and_activity.items[].activity_entities[].name` | string | Name of the linked record |
| `lists.news_and_activity.items[].activity_entities[].permalink` | string | Crunchbase permalink |
| `lists.news_and_activity.items[].activity_entities[].uuid` | string | Crunchbase UUID |
| `lists.news_and_activity.items[].activity_entities[].url` | string | Crunchbase page URL |
| `lists.news_and_activity.items[].activity_entities[].image_url` | string | Image URL |
| `lists.news_and_activity.items[].activity_properties` | object | Details of the item |
| `lists.news_and_activity.items[].activity_properties.author_name` | string | Author's name |
| `lists.news_and_activity.items[].activity_properties.url` | string | Article URL |
| `lists.news_and_activity.items[].activity_properties.thumbnail` | string | Thumbnail image URL |
| `lists.news_and_activity.items[].activity_properties.title` | string | Article headline |
| `lists.news_and_activity.items[].activity_properties.publisher` | string | Publisher |
| `lists.news_and_activity.items[].activity_date` | string | Date of the item (YYYY-MM-DD) |
| `lists.investors` | array | Investors in the round, with their partners |
| `lists.investors[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investors[].name` | string | Investment name (investor and round) |
| `lists.investors[].permalink` | string | Crunchbase permalink |
| `lists.investors[].uuid` | string | Crunchbase UUID |
| `lists.investors[].investor` | object | The investor, a firm or a person |
| `lists.investors[].investor.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investors[].investor.name` | string | Investor's name |
| `lists.investors[].investor.permalink` | string | Crunchbase permalink |
| `lists.investors[].investor.uuid` | string | Crunchbase UUID |
| `lists.investors[].investor.url` | string | Crunchbase page URL |
| `lists.investors[].investor.image_url` | string | Image URL |
| `lists.investors[].partners` | array | Partners at the investor who worked on the investment |
| `lists.investors[].partners[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investors[].partners[].name` | string | Partner's name |
| `lists.investors[].partners[].permalink` | string | Crunchbase permalink |
| `lists.investors[].partners[].uuid` | string | Crunchbase UUID |
| `lists.investors[].partners[].url` | string | Crunchbase page URL |
| `lists.investors[].partners[].image_url` | string | Image URL |
| `lists.lead_investors` | array | Lead investors |
| `lists.lead_investors[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.lead_investors[].name` | string | Lead investor's name |
| `lists.lead_investors[].permalink` | string | Crunchbase permalink |
| `lists.lead_investors[].uuid` | string | Crunchbase UUID |
| `lists.lead_investors[].url` | string | Crunchbase page URL |
| `lists.lead_investors[].image_url` | string | Image URL |
| `lists.lead_investors[].short_description` | string | Short description |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/funding-round?funding_round=airbnb-series-unknown--e146e2b2" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/funding-round",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"funding_round": "airbnb-series-unknown--e146e2b2"}
)
print(response.json())
```

## Example Response

```json
{
  "facet_ids": [
    "rank"
  ],
  "num_investors": 4,
  "is_equity": true,
  "investment_type": "series_unknown",
  "funded_organization": {
    "type": "organization",
    "name": "Airbnb",
    "permalink": "airbnb",
    "uuid": "bcb617c3-9e43-d5b0-1d14-82b795f2642f",
    "url": "https://www.crunchbase.com/organization/airbnb",
    "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/bomkrvppqn1pssoqsxqy",
    "role": "investee"
  },
  "type": "funding_round",
  "name": "Venture Round - Airbnb",
  "permalink": "airbnb-series-unknown--e146e2b2",
  "uuid": "e146e2b2-5b82-4331-a99d-92acc97d4d78",
  "url": "https://www.crunchbase.com/funding_round/airbnb-series-unknown--e146e2b2",
  "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/bomkrvppqn1pssoqsxqy",
  "rank_funding_round": 63752,
  "num_partners": 2,
  "lists": {
    "news_and_activity": {
      "count": 9,
      "items": [
        {
          "type": "press_reference",
          "name": "Mighty Capital turns contrarian view that best product wins into reality with 3 recent public offerings paving way for The Age of Product: Airbnb, DigitalOcean, and Amplitude",
          "uuid": "55d1d863-f6ad-431f-be8d-c6bb706aa083",
          "activity_entities": [
            {
              "type": "funding_round",
              "name": "Venture Round - Airbnb",
              "permalink": "airbnb-series-unknown--e146e2b2",
              "uuid": "e146e2b2-5b82-4331-a99d-92acc97d4d78",
              "url": "https://www.crunchbase.com/funding_round/airbnb-series-unknown--e146e2b2",
              "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/bomkrvppqn1pssoqsxqy"
            }
          ],
          "activity_properties": {
            "author_name": "Mighty Capital",
            "url": "https://www.prnewswire.com/news-releases/mighty-capital-turns-contrarian-view-that-best-product-wins-into-reality-with-3-recent-public-offerings-paving-way-for-the-age-of-product-airbnb-digitalocean-and-amplitude-301379730.html",
            "thumbnail": "https://mma.prnewswire.com/media/1623631/Mighty_Capital_Logo.jpg?w=200",
            "title": "Mighty Capital turns contrarian view that best product wins into reality with 3 recent public offerings paving way for The Age of Product: Airbnb, DigitalOcean, and Amplitude",
            "publisher": "PR Newswire"
          },
          "activity_date": "2021-09-23"
        }
      ]
    },
    "investors": [
      {
        "type": "investment",
        "name": "Sixth Street investment in Venture Round - Airbnb",
        "permalink": "sixthstreet-invested-in-airbnb-series-unknown--e146e2b2--4484e12d",
        "uuid": "4484e12d-7093-4541-9645-cf2ce9b73b7e",
        "investor": {
          "type": "organization",
          "name": "Sixth Street",
          "permalink": "sixthstreet",
          "uuid": "0659f28f-2612-a01f-1b5a-9bc488036d1b",
          "url": "https://www.crunchbase.com/organization/sixthstreet",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/028c57dc83ca4692b901e82406f69cc8"
        },
        "partners": [
          {
            "type": "person",
            "name": "Alan Waxman",
            "permalink": "alan-waxman",
            "uuid": "8ffaec30-a10b-4829-a4e8-f07c13b7ca25",
            "url": "https://www.crunchbase.com/person/alan-waxman",
            "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/e6b6b49a5d2741b5a60c5b04b43501c7"
          }
        ]
      },
      {
        "type": "investment",
        "name": "Silver Lake investment in Venture Round - Airbnb",
        "permalink": "silver-lake-invested-in-airbnb-series-unknown--e146e2b2--a21e6d83",
        "uuid": "a21e6d83-a1df-4da1-b132-745f05fb5b8d",
        "investor": {
          "type": "organization",
          "name": "Silver Lake",
          "permalink": "silver-lake",
          "uuid": "7bbe743b-7e73-e6f0-cfec-ff756701f3a1",
          "url": "https://www.crunchbase.com/organization/silver-lake",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/ru2s2jyochx5egldaaiu"
        },
        "partners": [
          {
            "type": "person",
            "name": "Egon Durban",
            "permalink": "egon-durban",
            "uuid": "a7025a24-a42c-12fd-054c-b1ededb3b4f7",
            "url": "https://www.crunchbase.com/person/egon-durban",
            "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/9d539800d74b42249f3a467eda08e2e4"
          }
        ]
      }
    ],
    "lead_investors": [
      {
        "type": "organization",
        "name": "Sixth Street",
        "permalink": "sixthstreet",
        "uuid": "0659f28f-2612-a01f-1b5a-9bc488036d1b",
        "url": "https://www.crunchbase.com/organization/sixthstreet",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/028c57dc83ca4692b901e82406f69cc8",
        "short_description": "Sixth Street Partners is an investment firm that develops themes and offers solutions for businesses."
      },
      {
        "type": "organization",
        "name": "Silver Lake",
        "permalink": "silver-lake",
        "uuid": "7bbe743b-7e73-e6f0-cfec-ff756701f3a1",
        "url": "https://www.crunchbase.com/organization/silver-lake",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/ru2s2jyochx5egldaaiu",
        "short_description": "Silver Lake is a private equity firm that makes large-scale investments in technology companies."
      }
    ]
  }
}
```
