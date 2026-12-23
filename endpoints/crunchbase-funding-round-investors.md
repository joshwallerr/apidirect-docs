# Crunchbase Funding Round Investors

Get every investor in a Crunchbase funding round, page by page. Returns each investor with the partners who worked on the investment.

## Endpoint

```
GET /v1/crunchbase/funding-round/investors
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
| `funding_round` | Yes | Funding round permalink (e.g. airbnb-series-a--d9d8b0aa), UUID or Crunchbase URL |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `funding_round` | object | The funding round |
| `funding_round.name` | string | Round name |
| `funding_round.permalink` | string | Crunchbase permalink |
| `funding_round.uuid` | string | Crunchbase UUID |
| `funding_round.url` | string | Crunchbase page URL |
| `investors` | array | Array of the round's investors |
| `investors[].type` | string | `investment` |
| `investors[].name` | string | Investment name (investor and round) |
| `investors[].permalink` | string | Crunchbase permalink |
| `investors[].uuid` | string | Crunchbase UUID |
| `investors[].investor` | object | The investor, a firm or a person |
| `investors[].investor.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `investors[].investor.name` | string | Investor's name |
| `investors[].investor.permalink` | string | Crunchbase permalink |
| `investors[].investor.uuid` | string | Crunchbase UUID |
| `investors[].investor.url` | string | Crunchbase page URL |
| `investors[].investor.image_url` | string | Image URL |
| `investors[].partners` | array | Partners at the investor who worked on the investment |
| `investors[].partners[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `investors[].partners[].name` | string | Partner's name |
| `investors[].partners[].permalink` | string | Crunchbase permalink |
| `investors[].partners[].uuid` | string | Crunchbase UUID |
| `investors[].partners[].url` | string | Crunchbase page URL |
| `investors[].partners[].image_url` | string | Image URL |
| `list` | string | Name of the list returned |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/funding-round/investors?funding_round=airbnb-series-unknown--e146e2b2" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/funding-round/investors",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"funding_round": "airbnb-series-unknown--e146e2b2"}
)
print(response.json())
```

## Example Response

```json
{
  "funding_round": {
    "name": "Venture Round - Airbnb",
    "permalink": "airbnb-series-unknown--e146e2b2",
    "uuid": "e146e2b2-5b82-4331-a99d-92acc97d4d78",
    "url": "https://www.crunchbase.com/funding_round/airbnb-series-unknown--e146e2b2"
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
  "list": "investors",
  "has_next_page": false,
  "pages": 1,
  "count": 4
}
```
