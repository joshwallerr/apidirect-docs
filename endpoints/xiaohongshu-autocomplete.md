# Xiaohongshu Search Suggestions

Get the suggestions Xiaohongshu shows as someone types a search. Returns suggested search terms and accounts in order, with name, followers and verification for each account.

## Endpoint

```
GET /v1/xiaohongshu/autocomplete
```

**Price:** $0.017 per request
**Free tier:** 20 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.017 |
| 10,001 to 50,000 | $0.0145 |
| 50,001 to 250,000 | $0.012 |
| 250,001 to 1,000,000 | $0.01 |
| Over 1,000,000 | $0.007 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Keyword, or the start of one, to get suggestions for |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `suggestions` | array | Array of search suggestions |
| `suggestions[].position` | integer | Position in the list, starting at 1 |
| `suggestions[].term` | string | Suggested search term |
| `suggestions[].type` | string | `query` for a search term or `user` for an account |
| `suggestions[].user_id` | string | User ID of the suggested account |
| `suggestions[].full_name` | string | Display name of the suggested account |
| `suggestions[].profile_pic_url` | string | Profile picture URL of the suggested account |
| `suggestions[].url` | string | Profile URL of the suggested account |
| `suggestions[].followers` | integer | Number of followers of the suggested account |
| `suggestions[].note_count` | integer | Number of notes the suggested account has published |
| `suggestions[].is_verified` | boolean | Whether the suggested account is verified |
| `suggestions[].verification_type` | string | Type of verification (`individual` or `business`) |
| `query` | string | Search keyword |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/xiaohongshu/autocomplete?query=%E5%92%96%E5%95%A1" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/xiaohongshu/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "咖啡"}
)
print(response.json())
```

## Example Response

```json
{
  "suggestions": [
    {
      "position": 1,
      "term": "咖啡推荐",
      "type": "query",
      "user_id": null,
      "full_name": null,
      "profile_pic_url": null,
      "url": null,
      "followers": null,
      "note_count": null,
      "is_verified": null,
      "verification_type": null
    },
    {
      "position": 2,
      "term": "咖啡店",
      "type": "query",
      "user_id": null,
      "full_name": null,
      "profile_pic_url": null,
      "url": null,
      "followers": null,
      "note_count": null,
      "is_verified": null,
      "verification_type": null
    }
  ],
  "query": "咖啡",
  "count": 15
}
```
