# Crunchbase Company Lists

Get every entry of one list on a Crunchbase company profile, page by page: funding rounds, investors, investments, acquisitions, exits, funds, employees, advisors, subsidiaries, similar companies, news, events, layoffs, partnerships, technologies and more.

## Endpoint

```
GET /v1/crunchbase/company/list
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
| `company` | Yes | Company permalink (e.g. airbnb), UUID, Crunchbase URL or name |
| `list` | No | Which list on the company profile to return: funding_rounds (default), investors, investments, diversity_investments, acquisitions, exits, funds, employees, advisors, subsidiaries, similar, news, events, key_employee_changes, layoffs, awards, offices, product_launches, partnerships, legal_proceedings, revenue_news, earnings_news, profit_margin_news, technologies, products_used, intent_topics, apps |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `company` | object | The company |
| `company.name` | string | Company name |
| `company.permalink` | string | Crunchbase permalink |
| `company.uuid` | string | Crunchbase UUID |
| `company.url` | string | Crunchbase page URL |
| `rows` | array | Array of the list's entries, each with the fields of that list |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `list` | string | Name of the list returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/company/list?company=stripe&list=investors" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/company/list",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "stripe", "list": "investors"}
)
print(response.json())
```

## Example Response

```json
{
  "company": {
    "name": "Stripe",
    "permalink": "stripe",
    "uuid": "6f83ddd7-d637-61f8-06b2-438a0037605f",
    "url": "https://www.crunchbase.com/organization/stripe"
  },
  "rows": [
    {
      "funding_round_identifier": {
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/82700c1a09d149ef87c707c065d73317",
        "name": "Secondary Market - Stripe",
        "permalink": "stripe-secondary-market--7590d61e",
        "type": "funding_round",
        "url": "https://www.crunchbase.com/funding_round/stripe-secondary-market--7590d61e",
        "uuid": "7590d61e-8f75-41fe-8a6b-301031c44d7f"
      },
      "investor_identifier": {
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/a6eb3a1422d244bb940a52ea0fea7f36",
        "name": "Andreessen Horowitz",
        "permalink": "andreessen-horowitz",
        "type": "organization",
        "url": "https://www.crunchbase.com/organization/andreessen-horowitz",
        "uuid": "ce91bad7-b6d8-e56e-0f45-4763c6c5ca29"
      },
      "name": "Andreessen Horowitz investment in Secondary Market - Stripe",
      "partner_identifiers": [
        {
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/e924867f1ead4f9184756cce87258f1e",
          "name": "Alex Immerman",
          "permalink": "alex-immerman",
          "type": "person",
          "url": "https://www.crunchbase.com/person/alex-immerman",
          "uuid": "0aeb8ab7-7885-4fe6-a84a-fb5d872f7526"
        }
      ],
      "permalink": "andreessen-horowitz-invested-in-stripe-secondary-market--7590d61e--a390d837",
      "type": "investment",
      "uuid": "a390d837-5203-4d88-bb79-b02e104e99f9"
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "list": "investors",
  "count": 10
}
```
