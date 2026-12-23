# Product Hunt Discussions

Get Product Hunt discussion threads, popular or newest first. Returns each thread's title, preview, URL, votes, comment count, date and author.

## Endpoint

```
GET /v1/producthunt/discussions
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
| `sort_by` | No | Order of the threads: popular (default), newest |
| `page` | No | Page number (default: 1) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `threads` | array | Array of discussion threads |
| `threads[].thread_id` | string | Thread ID |
| `threads[].slug` | string | Thread slug |
| `threads[].title` | string | Thread title |
| `threads[].description_preview` | string | Start of the thread's text, as HTML |
| `threads[].path` | string | Thread path (`/p/<forum>/<slug>`) |
| `threads[].url` | string | Thread URL |
| `threads[].votes` | integer | Number of upvotes |
| `threads[].comments` | integer | Number of comments |
| `threads[].date` | string | Date and time posted (UTC) |
| `threads[].featured_at` | string | Date featured (YYYY-MM-DD) |
| `threads[].is_pinned` | boolean | Whether the thread is pinned |
| `threads[].author_id` | string | Author's user ID |
| `threads[].author` | string | Author's username |
| `threads[].author_name` | string | Author's display name |
| `threads[].user` | object | Author's profile |
| `threads[].user.headline` | string | Profile headline |
| `threads[].author_avatar` | string | Author's photo URL |
| `threads[].user.followers` | integer | Number of followers |
| `threads[].user.followings_count` | integer | Number of users followed |
| `threads[].user.submitted_posts_count` | integer | Number of launches submitted |
| `threads[].user.collections_count` | integer | Number of collections |
| `threads[].user.review_count` | integer | Number of reviews written |
| `threads[].user.is_maker` | boolean | Whether the user is a maker |
| `threads[].user.url` | string | Profile URL |
| `has_next_page` | boolean | Whether more results are available |
| `sort_by` | string | Echo of the sort order |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/discussions?sort_by=popular" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/discussions",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"sort_by": "popular"}
)
print(response.json())
```

## Example Response

```json
{
  "threads": [
    {
      "thread_id": "987921",
      "slug": "the-gpt-6-3-astra-challenge-launch-dec-18-for-a-shot-at-meetings-with-openai-and-yc",
      "title": "The GPT-6.3 Astra Challenge: launch Dec 18 for a shot at meetings with OpenAI and YC",
      "description_preview": "<p>Hey makers </p><p></p><p>We're closing out the year with something epic: the GPT-6.3 Astra Challenge, brought to you by OpenAI and Y Combinator.</p><p></p>",
      "path": "/p/producthunt/the-gpt-6-3-astra-challenge-launch-dec-18-for-a-shot-at-meetings-with-openai-and-yc",
      "url": "https://www.producthunt.com/p/producthunt/the-gpt-6-3-astra-challenge-launch-dec-18-for-a-shot-at-meetings-with-openai-and-yc",
      "votes": 172,
      "comments": 65,
      "date": "2026-12-11 22:48:44",
      "featured_at": "2026-12-11",
      "is_pinned": false,
      "author_id": "726999",
      "author": "aaronoleary",
      "author_name": "Aaron O'Leary",
      "user": {
        "headline": null,
        "followers": null,
        "followings_count": null,
        "submitted_posts_count": null,
        "collections_count": null,
        "review_count": null,
        "is_maker": null,
        "url": "https://www.producthunt.com/@aaronoleary"
      },
      "author_avatar": "https://ph-avatars.imgix.net/726999/17085108-59fb-4cb7-8d9e-91a0c10cc14f.jpeg"
    }
  ],
  "has_next_page": true,
  "sort_by": "popular",
  "page": 1,
  "count": 25
}
```
