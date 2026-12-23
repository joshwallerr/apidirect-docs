# Crunchbase Event Lists

Get every speaker, sponsor, exhibitor or contestant of a Crunchbase event, or the hubs that feature it, page by page. Returns each entry's name, permalink and URL, with job title and organization for people.

## Endpoint

```
GET /v1/crunchbase/event/list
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
| `event` | Yes | Event permalink (e.g. africa-mice-summit-2026), UUID, Crunchbase URL or name |
| `list` | No | Which list on the event to return: speakers (default), sponsors, exhibitors, contestants, hubs |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `event` | object | The event |
| `event.name` | string | Event name |
| `event.permalink` | string | Crunchbase permalink |
| `event.uuid` | string | Crunchbase UUID |
| `event.url` | string | Crunchbase page URL |
| `rows` | array | Array of the list's entries, each with the fields of that list |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `list` | string | Name of the list returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/event/list?event=africa-mice-summit-2026&list=speakers" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/event/list",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"event": "africa-mice-summit-2026", "list": "speakers"}
)
print(response.json())
```

## Example Response

```json
{
  "event": {
    "name": "Africa MICE Summit 2026",
    "permalink": "africa-mice-summit-2026",
    "uuid": "acbd0ec9-4483-4364-bda4-d22acebe87e3",
    "url": "https://www.crunchbase.com/event/africa-mice-summit-2026"
  },
  "rows": [
    {
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/aj7d8herypr7kmtaj2ad",
      "name": "Carina Bauer",
      "permalink": "carina-bauer",
      "primary_job_title": "CEO",
      "primary_organization": {
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/jsrxikrc7ygc9ak7nke3",
        "name": "IMEX Group",
        "permalink": "imex-group",
        "type": "organization",
        "url": "https://www.crunchbase.com/organization/imex-group",
        "uuid": "95142b55-071f-4076-b256-2ae59de287f7"
      },
      "type": "person",
      "url": "https://www.crunchbase.com/person/carina-bauer",
      "uuid": "9640e0eb-27ed-441c-aff6-91f03051b762"
    },
    {
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/goqtuxtdasehyfy0g6x8",
      "name": "Håvar Bauck",
      "permalink": "havar-bauck",
      "primary_job_title": "Co-CEO and Founder",
      "primary_organization": {
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/3377162df6ee420ea2d776ee937676fa",
        "name": "HotelOnline",
        "permalink": "hotelonline",
        "type": "organization",
        "url": "https://www.crunchbase.com/organization/hotelonline",
        "uuid": "8000e581-34f4-6074-759d-2752adfab394"
      },
      "type": "person",
      "url": "https://www.crunchbase.com/person/havar-bauck",
      "uuid": "501e80d5-b976-33e1-aac4-e6263c7e71ab"
    }
  ],
  "has_next_page": false,
  "pages": 1,
  "list": "speakers",
  "count": 7
}
```
