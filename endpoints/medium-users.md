# Medium User Search

Search Medium users by keyword. Returns each matching user's username, display name, bio, linked X username, and follower and following counts.

## Endpoint

```
GET /v1/medium/users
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
| `query` | Yes | Keywords to search for |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `users` | array | Array of matching users |
| `users[].user_id` | string | User ID |
| `users[].username` | string | Username |
| `users[].name` | string | Display name |
| `users[].biography` | string | Profile bio |
| `users[].twitter_screen_name` | string | X (Twitter) username linked to the profile |
| `users[].is_writer_program_enrolled` | boolean | Whether the user is enrolled in Medium's writer program |
| `users[].followers` | integer | Number of followers |
| `users[].following` | integer | Number of accounts the user follows |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Echo of the search query |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/users?query=design" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/users",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "design"}
)
print(response.json())
```

## Example Response

```json
{
  "users": [
    {
      "user_id": "d97749d23c4a",
      "username": "MicrosoftDesign",
      "name": "Microsoft Design",
      "biography": "The official account for Microsoft Design.",
      "twitter_screen_name": "MicrosoftDesign",
      "is_writer_program_enrolled": true,
      "followers": 38297,
      "following": 305
    },
    {
      "user_id": "cfc48b03af62",
      "username": "DesignCouncil",
      "name": "Design Council",
      "biography": "The UK’s national strategic advisor for design. Making life better by design. linktr.ee/designcouncil",
      "twitter_screen_name": "designcouncil",
      "is_writer_program_enrolled": true,
      "followers": 25039,
      "following": 477
    }
  ],
  "has_next_page": true,
  "query": "design",
  "pages": 1,
  "count": 50
}
```
