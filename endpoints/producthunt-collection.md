# Product Hunt Collection Details

Get a Product Hunt collection by path, or by username and collection slug. Returns the collection's name, description, product count and curator, and each product's name, tagline, rating, review count and followers.

## Endpoint

```
GET /v1/producthunt/collection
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
| `path` | One required | Collection path, as returned by Collections (e.g. /@rrhoover/collections/_-_) |
| `username` | One required | Username of the collection's owner, with or without @ |
| `collection_slug` | One required | Collection slug, the last part of the collection path |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `collection` | object | The collection |
| `collection.collection_id` | string | Collection ID |
| `collection.slug` | string | Collection slug |
| `collection.name` | string | Collection name |
| `collection.description` | string | Collection description |
| `collection.product_count` | integer | Number of products in the collection |
| `collection.author_id` | string | Author's user ID |
| `collection.author` | string | Author's username |
| `collection.author_name` | string | Author's display name |
| `collection.user` | object | Author's profile |
| `collection.user.headline` | string | Profile headline |
| `collection.author_avatar` | string | Author's photo URL |
| `collection.user.followers` | integer | Number of followers |
| `collection.user.followings_count` | integer | Number of users followed |
| `collection.user.submitted_posts_count` | integer | Number of launches submitted |
| `collection.user.collections_count` | integer | Number of collections |
| `collection.user.review_count` | integer | Number of reviews written |
| `collection.user.is_maker` | boolean | Whether the user is a maker |
| `collection.user.url` | string | Profile URL |
| `collection.products` | array | Products in the collection |
| `collection.products[].product_id` | string | Product ID |
| `collection.products[].slug` | string | Product slug |
| `collection.products[].name` | string | Product name |
| `collection.products[].tagline` | string | Product tagline |
| `collection.products[].description` | string | Product description |
| `collection.products[].url` | string | Product page URL |
| `collection.products[].logo_url` | string | Product logo URL |
| `collection.products[].review_count` | integer | Number of reviews |
| `collection.products[].rating` | number | Average review rating, out of 5 |
| `collection.products[].followers` | integer | Number of followers |
| `collection.products[].is_no_longer_online` | boolean | Whether the product is marked as offline |
| `products` | array | Products in the collection |
| `products[].product_id` | string | Product ID |
| `products[].slug` | string | Product slug |
| `products[].name` | string | Product name |
| `products[].tagline` | string | Product tagline |
| `products[].description` | string | Product description |
| `products[].url` | string | Product page URL |
| `products[].logo_url` | string | Product logo URL |
| `products[].review_count` | integer | Number of reviews |
| `products[].rating` | number | Average review rating, out of 5 |
| `products[].followers` | integer | Number of followers |
| `products[].is_no_longer_online` | boolean | Whether the product is marked as offline |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/collection?path=%2F%40rrhoover%2Fcollections%2F_-_" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/collection",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"path": "/@rrhoover/collections/_-_"}
)
print(response.json())
```

## Example Response

```json
{
  "collection": {
    "collection_id": "56173",
    "slug": "_-_",
    "name": "¯\\_(ツ)_/¯",
    "description": "Express yourself with old-school ASCII emoticons",
    "product_count": 11,
    "author_id": "2",
    "author": "rrhoover",
    "author_name": "Ryan Hoover",
    "user": {
      "headline": null,
      "followers": 197567,
      "followings_count": null,
      "submitted_posts_count": null,
      "collections_count": null,
      "review_count": null,
      "is_maker": null,
      "url": "https://www.producthunt.com/@rrhoover"
    },
    "author_avatar": "https://ph-avatars.imgix.net/2/original.jpeg",
    "products": [
      {
        "product_id": "330817",
        "slug": "sanctuaryrpg",
        "name": "SanctuaryRPG",
        "tagline": null,
        "description": null,
        "url": "https://www.producthunt.com/products/sanctuaryrpg",
        "logo_url": "https://ph-files.imgix.net/fc74af1c-2cf9-4172-8935-7251405d9b4a.png?auto=format",
        "review_count": 1,
        "rating": 4.0,
        "followers": null,
        "is_no_longer_online": false
      },
      {
        "product_id": "103920",
        "slug": "monodraw",
        "name": "Monodraw",
        "tagline": null,
        "description": "Plain text has been around for decades and it's here to stay. Monodraw allows you to easily create text-based art (like diagrams, layouts, flow charts) and visually represent algorithms, data structures, binary formats and more. Because it's all just text, it can be easily embedded almost anywhere. Of course, exporting as images is also supported (PNG and SVG).",
        "url": "https://www.producthunt.com/products/monodraw",
        "logo_url": "https://ph-files.imgix.net/f8162240-ee86-43c2-86c0-4b6a2ea5da9c.png?auto=format",
        "review_count": 0,
        "rating": 0.0,
        "followers": null,
        "is_no_longer_online": false
      }
    ]
  },
  "products": [
    {
      "product_id": "330817",
      "slug": "sanctuaryrpg",
      "name": "SanctuaryRPG",
      "tagline": null,
      "description": null,
      "url": "https://www.producthunt.com/products/sanctuaryrpg",
      "logo_url": "https://ph-files.imgix.net/fc74af1c-2cf9-4172-8935-7251405d9b4a.png?auto=format",
      "review_count": 1,
      "rating": 4.0,
      "followers": null,
      "is_no_longer_online": false
    },
    {
      "product_id": "103920",
      "slug": "monodraw",
      "name": "Monodraw",
      "tagline": null,
      "description": "Plain text has been around for decades and it's here to stay. Monodraw allows you to easily create text-based art (like diagrams, layouts, flow charts) and visually represent algorithms, data structures, binary formats and more. Because it's all just text, it can be easily embedded almost anywhere. Of course, exporting as images is also supported (PNG and SVG).",
      "url": "https://www.producthunt.com/products/monodraw",
      "logo_url": "https://ph-files.imgix.net/f8162240-ee86-43c2-86c0-4b6a2ea5da9c.png?auto=format",
      "review_count": 0,
      "rating": 0.0,
      "followers": null,
      "is_no_longer_online": false
    }
  ]
}
```
