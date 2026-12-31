# Bing Shopping Search

Search products on Bing Shopping by keyword. Returns price, original price, store, rating, review count, sale badge, image and the link to the store's page for each product. Supports sort order, price range, country and language.

## Endpoint

```
GET /v1/bing/shopping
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
| `query` | Yes | Search keyword |
| `page` | No | Page number, 1-5 (default: 1). Each page returns up to 36 results |
| `country` | No | Country to search in, as a 2-letter code (default: us) |
| `language` | No | Language of the results, as a 2-letter code (default: en) |
| `sort_by` | No | Sort order: relevance (default), lowest_price, highest_price |
| `min_price` | No | Lowest price to include |
| `max_price` | No | Highest price to include |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of matching products |
| `products[].product_id` | string | Bing Shopping ID of the product for this search |
| `products[].offer_id` | string | ID of the store's offer |
| `products[].title` | string | Product title |
| `products[].price_text` | string | Current price as displayed, with its currency symbol |
| `products[].price` | number | Current price |
| `products[].original_price_text` | string | Price before the discount as displayed, with its currency symbol |
| `products[].original_price` | number | Price before the discount |
| `products[].currency` | string | Currency code of the prices (e.g. `USD`) |
| `products[].is_on_sale` | boolean | Whether the product is on sale |
| `products[].offer_badge` | string | Badge shown on the offer (e.g. `SALE`, `Top Pick`) |
| `products[].rating` | number | Average rating out of 5 |
| `products[].review_count_text` | string | Number of reviews as displayed (e.g. `10K+`) |
| `products[].store_name` | string | Name of the store |
| `products[].store_favicon` | string | Store icon URL |
| `products[].image_url` | string | Product image URL |
| `products[].url` | string | URL of the product on Bing Shopping |
| `products[].offer_page_url` | string | URL of the product on the store's website |
| `products[].is_sponsored` | boolean | Whether the result is a sponsored placement |
| `products[].position` | integer | Position in the search results, counted from page 1 |
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/bing/shopping?query=wireless%20earbuds" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/bing/shopping",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "wireless earbuds"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "MXx1c3wxN3wxMnwzMzcwMjMwODA1MzF8MzM3MDIzMDgwNTMxfHdpcmVsZXNzIGVhcmJ1ZHM",
      "offer_id": "337023080531",
      "title": "JBL - Tune Buds 2 - True Wireless Bluetooth Noise Cancelling Earbuds - 2025 - Black",
      "price_text": "$49.95",
      "price": 49.95,
      "original_price_text": "$109.95",
      "original_price": 109.95,
      "currency": "USD",
      "is_on_sale": true,
      "offer_badge": null,
      "rating": 4.2,
      "review_count_text": "10K+",
      "store_name": "Best Buy",
      "store_favicon": "https://th.bing.com/th/id/ODF.AbumvKy_DYJZ4sxbs-sL1w?w=16&h=16&r=0&dpr=2&pid=retail",
      "image_url": "https://th.bing.com/th?id=OPHS.S%2bz6oG3xNjbkdA474C474&w=180&h=180&c=17&o=5&pid=21.1",
      "url": "https://www.bing.com/shop/productpage?q=wireless+earbuds&filters=scenario%3A%2217%22+gType%3A%2212%22+gId%3A%22337023080531%22+gGlobalOfferIds%3A%22337023080531%22&productpage=true",
      "offer_page_url": null,
      "is_sponsored": false,
      "position": 2
    }
  ],
  "query": "wireless earbuds",
  "sort_by": "relevance",
  "page": 1,
  "count": 36
}
```
