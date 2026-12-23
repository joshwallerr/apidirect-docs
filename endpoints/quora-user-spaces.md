# Quora User Spaces

Get the Spaces a Quora user contributes to. Returns each Space's name, link and icon, the person's role and how many items they posted there.

## Endpoint

```
GET /v1/quora/user/spaces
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
| `username` | Yes | Profile name from the profile link (e.g. Adam-DAngelo), the profile link or the numeric user ID |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | object | The person |
| `user.user_id` | integer | User ID |
| `user.name` | string | Display name |
| `user.url` | string | Profile URL |
| `spaces` | array | Spaces the person contributes to |
| `spaces[].space_id` | integer | Space ID |
| `spaces[].name` | string | Space name |
| `spaces[].url` | string | Space URL |
| `spaces[].icon_url` | string | Space icon URL |
| `spaces[].items_by_user` | integer | Number of items the person posted in the Space |
| `spaces[].user_role` | string | Person's role in the Space: `admin`, `moderator` or `contributor` |
| `has_next_page` | boolean | Whether more results are available |
| `username` | string | Username the request was for |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/user/spaces?username=Adam-DAngelo" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/user/spaces",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "Adam-DAngelo"}
)
print(response.json())
```

## Example Response

```json
{
  "user": {
    "user_id": 335,
    "name": null,
    "url": null
  },
  "spaces": [
    {
      "space_id": 1574724,
      "name": "Travel Illustrated",
      "url": "https://travelillustrated.quora.com",
      "icon_url": "https://qph.cf2.quoracdn.net/main-thumb-ti-1574724-200-crkoewlzvvwlavtojjggghimolxpiefg.jpeg",
      "items_by_user": 117,
      "user_role": "admin"
    },
    {
      "space_id": 1577924,
      "name": "San Francisco Bay Area 🌁",
      "url": "https://sfba.quora.com",
      "icon_url": "https://qph.cf2.quoracdn.net/main-thumb-ti-1577924-200-cmxqspyuhukoeibjonfngwfiuzwuxvve.jpeg",
      "items_by_user": 102,
      "user_role": "admin"
    }
  ],
  "has_next_page": true,
  "username": "Adam-DAngelo",
  "pages": 1,
  "count": 10
}
```
