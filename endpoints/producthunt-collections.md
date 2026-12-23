# Product Hunt Collections

List Product Hunt collections, curated lists of products. Returns each collection's name, title, description, path, product count and curator.

## Endpoint

```
GET /v1/producthunt/collections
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
| `page` | No | Page number (default: 1) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `collections` | array | Array of collections |
| `collections[].collection_id` | string | Collection ID |
| `collections[].name` | string | Collection name |
| `collections[].title` | string | Collection title |
| `collections[].description` | string | Collection description |
| `collections[].path` | string | Collection path (e.g. `/@rrhoover/collections/_-_`) |
| `collections[].product_count` | integer | Number of products in the collection |
| `collections[].author_id` | string | Author's user ID |
| `collections[].author` | string | Author's username |
| `collections[].author_name` | string | Author's display name |
| `collections[].user` | object | Author's profile |
| `collections[].user.headline` | string | Profile headline |
| `collections[].author_avatar` | string | Author's photo URL |
| `collections[].user.followers` | integer | Number of followers |
| `collections[].user.followings_count` | integer | Number of users followed |
| `collections[].user.submitted_posts_count` | integer | Number of launches submitted |
| `collections[].user.collections_count` | integer | Number of collections |
| `collections[].user.review_count` | integer | Number of reviews written |
| `collections[].user.is_maker` | boolean | Whether the user is a maker |
| `collections[].user.url` | string | Profile URL |
| `has_next_page` | boolean | Whether more results are available |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/collections" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/collections",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "collections": [
    {
      "collection_id": "56173",
      "name": "¯\\_(ツ)_/¯",
      "title": "Express yourself with old-school ASCII emoticons",
      "description": "Express yourself with old-school ASCII emoticons",
      "path": "/@rrhoover/collections/_-_",
      "product_count": 11,
      "author_id": "2",
      "author": "rrhoover",
      "author_name": "Ryan Hoover",
      "user": {
        "headline": null,
        "followers": null,
        "followings_count": null,
        "submitted_posts_count": null,
        "collections_count": null,
        "review_count": null,
        "is_maker": null,
        "url": "https://www.producthunt.com/@rrhoover"
      },
      "author_avatar": "https://ph-avatars.imgix.net/2/original.jpeg"
    },
    {
      "collection_id": "183205",
      "name": "$0 Design Tools",
      "title": "A collection of $0 Design Tools to Help You Create Your Next Project",
      "description": "A collection of $0 Design Tools to Help You Create Your Next Project",
      "path": "/collections/0-design-tools",
      "product_count": 122,
      "author_id": "92",
      "author": "producthunt",
      "author_name": "Product Hunt",
      "user": {
        "headline": null,
        "followers": null,
        "followings_count": null,
        "submitted_posts_count": null,
        "collections_count": null,
        "review_count": null,
        "is_maker": null,
        "url": "https://www.producthunt.com/@producthunt"
      },
      "author_avatar": "https://ph-avatars.imgix.net/92/original.jpeg"
    }
  ],
  "has_next_page": true,
  "page": 1,
  "count": 12
}
```
