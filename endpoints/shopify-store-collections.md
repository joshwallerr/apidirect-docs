# Shopify Store Collections

Get a Shopify store's collections by domain. Returns each collection's title, handle, description, image, URL and the date it was last updated.

## Endpoint

```
GET /v1/shopify/store/collections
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
| `domain` | Yes | Store domain (e.g. `allbirds.com`) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 250 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `collections` | array | Array of collections |
| `collections[].collection_id` | string | Collection ID |
| `collections[].title` | string | Collection title |
| `collections[].handle` | string | Collection handle, the last part of its URL path |
| `collections[].description_html` | string | Collection description as HTML |
| `collections[].description` | string | Collection description as plain text |
| `collections[].updated_at` | string | Date and time last updated (UTC) |
| `collections[].image_url` | string | Collection image URL |
| `collections[].url` | string | Collection page URL |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/shopify/store/collections?domain=allbirds.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/shopify/store/collections",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "allbirds.com"}
)
print(response.json())
```

## Example Response

```json
{
  "collections": [
    {
      "collection_id": "131394207824",
      "title": "Allbirds Koozie",
      "handle": "allbirds-koozie",
      "description_html": "<p>Keep your beverage chill and your hand cozy with the Allbirds Koozie, made from soft, sustainable merino wool. </p><p>To redeem your koozie for free: first, add it to your cart, then shop around for your perfect pair of shoes. Once your shoes are in the cart, your exclusive koozie is now yours, on us!</p>",
      "description": "Keep your beverage chill and your hand cozy with the Allbirds Koozie, made from soft, sustainable merino wool. To redeem your koozie for free: first, add it to your cart, then shop around for your perfect pair of shoes. Once your shoes are in the cart, your exclusive koozie is now yours, on us!",
      "updated_at": "2026-07-08 20:39:17",
      "image_url": "https://cdn.shopify.com/s/files/1/1104/4168/collections/Allbirds_Koozie_1.png?v=1558464164",
      "url": "https://allbirds.com/collections/allbirds-koozie"
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 250
}
```
