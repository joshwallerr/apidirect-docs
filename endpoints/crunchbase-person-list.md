# Crunchbase Person Lists

Get every entry of one list on a Crunchbase person profile, page by page: current or past jobs, board roles, education, investments, partner investments, exits, events, hubs or news.

## Endpoint

```
GET /v1/crunchbase/person/list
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
| `person` | Yes | Person permalink (e.g. brian-chesky), UUID, Crunchbase URL or name |
| `list` | No | Which list on the person profile to return: jobs (default), past_jobs, board_roles, past_board_roles, education, investments, partner_investments, exits, events, hubs, news |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `person` | object | The person |
| `person.name` | string | Person's name |
| `person.permalink` | string | Crunchbase permalink |
| `person.uuid` | string | Crunchbase UUID |
| `person.url` | string | Crunchbase page URL |
| `rows` | array | Array of the list's entries, each with the fields of that list |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `list` | string | Name of the list returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/person/list?person=marc-andreessen&list=investments" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/person/list",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"person": "marc-andreessen", "list": "investments"}
)
print(response.json())
```

## Example Response

```json
{
  "person": {
    "name": "Marc Andreessen",
    "permalink": "marc-andreessen",
    "uuid": "3ba9203f-c79b-3166-2183-c1d690f00bcb",
    "url": "https://www.crunchbase.com/person/marc-andreessen"
  },
  "rows": [
    {
      "funding_round_identifier": {
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1448191826/sqcatibhruw9ynnnc0tn.png",
        "name": "Seed Round - Halo Neuroscience",
        "permalink": "halo-neuroscience-seed--ee5ee412",
        "type": "funding_round",
        "url": "https://www.crunchbase.com/funding_round/halo-neuroscience-seed--ee5ee412",
        "uuid": "ee5ee412-0875-ac69-68b9-efd423b6cb49"
      },
      "is_lead_investor": true,
      "locked_fields": [
        "announced_on",
        "funding_round_money_raised"
      ],
      "name": "Marc Andreessen investment in Seed Round - Halo Neuroscience",
      "organization_identifier": {
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1448191826/sqcatibhruw9ynnnc0tn.png",
        "name": "Halo Neuroscience",
        "permalink": "halo-neuroscience",
        "type": "organization",
        "url": "https://www.crunchbase.com/organization/halo-neuroscience",
        "uuid": "a87404dc-114f-803e-677c-0095f8ad924e"
      },
      "permalink": "marc-andreessen-invested-in-halo-neuroscience-seed--ee5ee412--b9581ad0",
      "type": "investment",
      "uuid": "b9581ad0-e7ee-89a9-52c3-6e13618b4a59"
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "list": "investments",
  "count": 10
}
```
