# Product Hunt Discussion Details

Get a Product Hunt discussion thread by slug. Returns its title, votes, comment count, pinned status and author, plus the comments with their replies.

## Endpoint

```
GET /v1/producthunt/discussion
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
| `slug` | Yes | Thread slug, the last part of producthunt.com/p/<forum>/<slug> |
| `forum` | One required | Forum slug, the part between /p/ and the thread slug |
| `path` | One required | Full thread path, as in /p/<forum>/<slug> |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `thread` | object | The thread |
| `thread.thread_id` | string | Thread ID |
| `thread.slug` | string | Thread slug |
| `thread.title` | string | Thread title |
| `thread.description_preview` | string | Start of the thread's text |
| `thread.path` | string | Thread path |
| `thread.url` | string | Thread URL |
| `thread.votes` | integer | Number of upvotes |
| `thread.comments` | integer | The thread's comments, with nested replies |
| `thread.date` | string | Date and time posted (UTC) |
| `thread.featured_at` | string | Date and time featured (UTC) |
| `thread.is_pinned` | boolean | Whether the thread is pinned |
| `thread.author_id` | string | Author's user ID |
| `thread.author` | string | Author's username |
| `thread.author_name` | string | Author's display name |
| `thread.user` | object | Author's profile |
| `thread.user.headline` | string | Profile headline |
| `thread.author_avatar` | string | Author's photo URL |
| `thread.user.followers` | integer | Number of followers |
| `thread.user.followings_count` | integer | Number of users followed |
| `thread.user.submitted_posts_count` | integer | Number of launches submitted |
| `thread.user.collections_count` | integer | Number of collections |
| `thread.user.review_count` | integer | Number of reviews written |
| `thread.user.is_maker` | boolean | Whether the user is a maker |
| `thread.user.url` | string | Profile URL |
| `comments` | array | The thread's comments, with nested replies |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/discussion?slug=could-ai-make-customer-research-accessible-to-people-who-aren-t-researchers&forum=koji-ai-native-research-platform" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/discussion",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"slug": "could-ai-make-customer-research-accessible-to-people-who-aren-t-researchers", "forum": "koji-ai-native-research-platform"}
)
print(response.json())
```

## Example Response

```json
{
  "thread": {
    "thread_id": "994375",
    "slug": "could-ai-make-customer-research-accessible-to-people-who-aren-t-researchers",
    "title": null,
    "description_preview": null,
    "path": null,
    "url": null,
    "votes": 3,
    "comments": 0,
    "date": null,
    "featured_at": null,
    "is_pinned": false,
    "author_id": "10018849",
    "author": "nirmay",
    "author_name": "Nirmay Panchal",
    "user": {
      "headline": null,
      "followers": null,
      "followings_count": null,
      "submitted_posts_count": null,
      "collections_count": null,
      "review_count": null,
      "is_maker": null,
      "url": "https://www.producthunt.com/@nirmay"
    },
    "author_avatar": "https://ph-avatars.imgix.net/10018849/95498677-67df-4874-b3e0-252d359dc3c1.png"
  },
  "comments": []
}
```
