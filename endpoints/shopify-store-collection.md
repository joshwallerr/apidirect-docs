# Shopify Collection Details

Get a Shopify collection by URL, or by store domain and collection handle. Returns its title, description, number of products, and the dates it was published and last updated.

## Endpoint

```
GET /v1/shopify/store/collection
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
| `url` | Yes | Collection URL or collection handle (e.g. `all-products`) |
| `domain` | No | Store domain (e.g. `gymshark.com`), needed when `url` is a handle |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `collection` | object | The collection |
| `collection.collection_id` | string | Collection ID |
| `collection.title` | string | Collection title |
| `collection.handle` | string | Collection handle, the last part of its URL path |
| `collection.description` | string | Collection description as plain text |
| `collection.description_html` | string | Collection description as HTML |
| `collection.product_count` | integer | Number of products in the collection |
| `collection.published_at` | string | Date and time published (UTC) |
| `collection.updated_at` | string | Date and time last updated (UTC) |
| `collection.url` | string | Collection page URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/shopify/store/collection?domain=gymshark.com&url=all-products" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/shopify/store/collection",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "gymshark.com", "url": "all-products"}
)
print(response.json())
```

## Example Response

```json
{
  "collection": {
    "collection_id": "192614916",
    "title": "All Products",
    "handle": "all-products",
    "description": "",
    "description_html": null,
    "product_count": 36361,
    "published_at": "2016-08-24 17:42:00",
    "updated_at": "2026-12-30 01:50:01",
    "url": "https://gymshark.com/collections/all-products"
  }
}
```
