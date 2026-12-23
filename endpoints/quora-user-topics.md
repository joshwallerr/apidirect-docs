# Quora User Topics

Get the topics a Quora user knows about. Returns each topic's name, link, follower count and image, with how many answers the person wrote in it.

## Endpoint

```
GET /v1/quora/user/topics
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
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | object | The person |
| `user.user_id` | integer | User ID |
| `user.name` | string | Display name |
| `user.url` | string | Profile URL |
| `topics` | array | Array of topics the person knows about |
| `topics[].topic_id` | integer | Topic ID |
| `topics[].name` | string | Topic name |
| `topics[].url` | string | Topic URL |
| `topics[].followers` | integer | Number of followers |
| `topics[].image_url` | string | Topic image URL |
| `topics[].answers_by_user` | integer | Number of answers the person wrote in the topic |
| `topics[].is_sensitive` | boolean | Whether it is marked sensitive |
| `has_next_page` | boolean | Whether more results are available |
| `username` | string | Username the request was for |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/user/topics?username=Adam-DAngelo" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/user/topics",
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
    "name": "Adam D'Angelo",
    "url": null
  },
  "topics": [
    {
      "topic_id": 782,
      "name": "Startups",
      "url": "https://www.quora.com/topic/Startups",
      "followers": 5358351,
      "image_url": "https://qph.cf2.quoracdn.net/main-thumb-t-782-100-s2BvHA1oBciweoqeJhL2EqnDXDcIrwgb.jpeg",
      "answers_by_user": 47,
      "is_sensitive": false
    },
    {
      "topic_id": 2276,
      "name": "Engineering Management",
      "url": "https://www.quora.com/topic/Engineering-Management",
      "followers": 47668,
      "image_url": "https://qph.cf2.quoracdn.net/main-thumb-t-2276-100-xGawVcSS4OsmAn7f8Cx0q0KPRW4A2P46.jpeg",
      "answers_by_user": 2,
      "is_sensitive": false
    }
  ],
  "has_next_page": false,
  "username": "Adam-DAngelo",
  "pages": 1,
  "count": 13
}
```
