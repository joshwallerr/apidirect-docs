# Crunchbase Acquisition Search

Search Crunchbase acquisitions by acquirer, acquired company, the acquired company's location, deal type and announced date. Returns each deal's acquirer and acquired company, their locations and industries, and the acquired company's last funding type.

## Endpoint

```
GET /v1/crunchbase/acquisitions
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
| `acquirer` | No | Acquiring company: name, permalink, UUID or Crunchbase URL |
| `acquiree` | No | Acquired company: name, permalink, UUID or Crunchbase URL |
| `acquiree_location` | No | Where the acquired company is: place name, location permalink or UUID |
| `acquisition_type` | No | Deal type: acquisition, merge, acquihire, lbo, management_buyout |
| `announced_after` | No | Announced on or after this date (YYYY-MM-DD) |
| `announced_before` | No | Announced on or before this date (YYYY-MM-DD) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 15 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `acquisitions` | array | Array of matching acquisitions |
| `acquisitions[].type` | string | `acquisition` |
| `acquisitions[].name` | string | Deal name (e.g. `GamePlanner.AI acquired by Airbnb`) |
| `acquisitions[].permalink` | string | Crunchbase permalink |
| `acquisitions[].uuid` | string | Crunchbase UUID |
| `acquisitions[].url` | string | Crunchbase page URL |
| `acquisitions[].image_url` | string | Image URL |
| `acquisitions[].acquiree_locations` | array | Location of the acquired company, from city to continent |
| `acquisitions[].acquiree_locations[].type` | string | `location` |
| `acquisitions[].acquiree_locations[].name` | string | Place name |
| `acquisitions[].acquiree_locations[].permalink` | string | Crunchbase permalink |
| `acquisitions[].acquiree_locations[].uuid` | string | Crunchbase UUID |
| `acquisitions[].acquiree_locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `acquisitions[].acquirer` | object | Acquiring company |
| `acquisitions[].acquirer.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `acquisitions[].acquirer.name` | string | Acquiring company's name |
| `acquisitions[].acquirer.permalink` | string | Crunchbase permalink |
| `acquisitions[].acquirer.uuid` | string | Crunchbase UUID |
| `acquisitions[].acquirer.url` | string | Crunchbase page URL |
| `acquisitions[].acquirer.image_url` | string | Image URL |
| `acquisitions[].acquirer.role` | string | `acquirer` |
| `acquisitions[].acquirer_categories` | array | Industries of the acquiring company |
| `acquisitions[].acquirer_categories[].type` | string | `category` |
| `acquisitions[].acquirer_categories[].name` | string | Industry name |
| `acquisitions[].acquirer_categories[].permalink` | string | Crunchbase permalink |
| `acquisitions[].acquirer_categories[].uuid` | string | Crunchbase UUID |
| `acquisitions[].acquirer_categories[].image_url` | string | Image URL |
| `acquisitions[].acquiree` | object | Acquired company |
| `acquisitions[].acquiree.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `acquisitions[].acquiree.name` | string | Acquired company's name |
| `acquisitions[].acquiree.permalink` | string | Crunchbase permalink |
| `acquisitions[].acquiree.uuid` | string | Crunchbase UUID |
| `acquisitions[].acquiree.url` | string | Crunchbase page URL |
| `acquisitions[].acquiree.image_url` | string | Image URL |
| `acquisitions[].acquiree.role` | string | `acquiree` |
| `acquisitions[].acquirer_locations` | array | Location of the acquiring company, from city to continent |
| `acquisitions[].acquirer_locations[].type` | string | `location` |
| `acquisitions[].acquirer_locations[].name` | string | Place name |
| `acquisitions[].acquirer_locations[].permalink` | string | Crunchbase permalink |
| `acquisitions[].acquirer_locations[].uuid` | string | Crunchbase UUID |
| `acquisitions[].acquirer_locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `acquisitions[].rank_acquisition` | integer | Rank among acquisitions (1 is top) |
| `acquisitions[].acquiree_categories` | array | Industries of the acquired company |
| `acquisitions[].acquiree_categories[].type` | string | `category` |
| `acquisitions[].acquiree_categories[].name` | string | Industry name |
| `acquisitions[].acquiree_categories[].permalink` | string | Crunchbase permalink |
| `acquisitions[].acquiree_categories[].uuid` | string | Crunchbase UUID |
| `acquisitions[].acquiree_categories[].image_url` | string | Image URL |
| `acquisitions[].acquiree_last_funding_type` | string | Type of the acquired company's last funding round (e.g. `series_a`) |
| `total` | integer | Total number of matching results |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/acquisitions" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/acquisitions",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "acquisitions": [
    {
      "type": "acquisition",
      "name": "Rhythm Pharmaceuticals acquired by AstraZeneca",
      "permalink": "astrazeneca-acquires-rhythm-pharmaceuticals-2--4cd4d3f2",
      "uuid": "4cd4d3f2-f9b9-4ea9-aa38-4f378515e32d",
      "url": "https://www.crunchbase.com/acquisition/astrazeneca-acquires-rhythm-pharmaceuticals-2--4cd4d3f2",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/644e9e331d554275842f7e5e055a553b",
      "acquiree_locations": [
        {
          "type": "location",
          "name": "Boston",
          "permalink": "boston-massachusetts",
          "uuid": "9898e533-996b-0514-8cc5-302f60454c02",
          "location_type": "city"
        },
        {
          "type": "location",
          "name": "Massachusetts",
          "permalink": "massachusetts-united-states",
          "uuid": "98c62fd9-2148-9dd7-d767-b27fa0816b97",
          "location_type": "region"
        }
      ],
      "acquirer": {
        "type": "organization",
        "name": "AstraZeneca",
        "permalink": "astrazeneca",
        "uuid": "2339d639-581b-690d-668d-f11ad904471d",
        "url": "https://www.crunchbase.com/organization/astrazeneca",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1492084539/k70fkhka0bgkud4cecpz.png",
        "role": "acquirer"
      },
      "acquirer_categories": [
        {
          "type": "category",
          "name": "Biotechnology",
          "permalink": "biotechnology",
          "uuid": "58842728-7ab9-5bd1-bb67-e8e55f6520a0",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/a5d73fce101b450a8302df661a2cfe06"
        },
        {
          "type": "category",
          "name": "Health Care",
          "permalink": "health-care",
          "uuid": "3f21415b-5784-6be6-3722-eb189190b7cd",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/b981912d44894c3899748497fd087b16"
        }
      ],
      "acquiree": {
        "type": "organization",
        "name": "Rhythm Pharmaceuticals",
        "permalink": "rhythm-pharmaceuticals-2",
        "uuid": "fef5652d-6288-6be7-4351-924b5be79b7a",
        "url": "https://www.crunchbase.com/organization/rhythm-pharmaceuticals-2",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/644e9e331d554275842f7e5e055a553b",
        "role": "acquiree"
      },
      "acquirer_locations": [
        {
          "type": "location",
          "name": "Cambridge",
          "permalink": "cambridge-cambridgeshire",
          "uuid": "f2e1d95c-c47d-8e7f-90eb-5c2ff71599e2",
          "location_type": "city"
        },
        {
          "type": "location",
          "name": "Cambridgeshire",
          "permalink": "cambridgeshire-united-kingdom",
          "uuid": "5038b7a6-2cef-2259-1b8e-66df18858d06",
          "location_type": "region"
        }
      ],
      "rank_acquisition": 1,
      "acquiree_categories": [
        {
          "type": "category",
          "name": "Biotechnology",
          "permalink": "biotechnology",
          "uuid": "58842728-7ab9-5bd1-bb67-e8e55f6520a0",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/a5d73fce101b450a8302df661a2cfe06"
        },
        {
          "type": "category",
          "name": "Developer Platform",
          "permalink": "developer-platform",
          "uuid": "c2022726-fdc4-b171-8848-8b2f252ef987",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/9d51e036807a43499c2f180e6b0788e0"
        }
      ],
      "acquiree_last_funding_type": "post_ipo_debt"
    }
  ],
  "total": 218916,
  "has_next_page": true,
  "pages": 1,
  "count": 15
}
```
