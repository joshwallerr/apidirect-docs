# Google Shopping Search

Search products on Google Shopping by keyword. Returns price, original price, discount, store, rating, review count, delivery terms and images for each product. Supports sort order and filters by price range, condition, country and language.

## Endpoint

```
GET /v1/web/shopping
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
| `page` | No | Page number, 1-6 (default: 1). Each page returns up to 40 results |
| `country` | No | Country to search in, as a 2-letter code (default: us) |
| `language` | No | Language of the results, as a 2-letter code (default: en) |
| `sort_by` | No | Sort order: relevance (default), highest_rated, lowest_price, highest_price |
| `min_price` | No | Lowest price to include |
| `max_price` | No | Highest price to include |
| `condition` | No | Condition of the product: any (default), new, used, refurbished |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of matching products |
| `products[].product_id` | string | Google Shopping product ID, a string of `name:value` pairs |
| `products[].title` | string | Product title |
| `products[].price_text` | string | Current price as displayed, with its currency symbol |
| `products[].original_price_text` | string | Price before the discount as displayed, with its currency symbol |
| `products[].url` | string | URL of the product on Google Shopping |
| `products[].is_on_sale` | boolean | Whether the product is on sale |
| `products[].discount_text` | string | Discount as displayed (e.g. `63% OFF`) |
| `products[].images` | array | Product image URLs |
| `products[].store_name` | string | Name of the store |
| `products[].has_multiple_offers` | boolean | Whether more than one store sells the product |
| `products[].rating` | number | Average rating out of 5 |
| `products[].review_count` | integer | Number of reviews |
| `products[].shipping_text` | string | Delivery terms as displayed (e.g. `Free delivery by Thu`) |
| `products[].return_policy_text` | string | Return terms as displayed (e.g. `30-day returns`) |
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/web/shopping?query=wireless%20earbuds" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/web/shopping",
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
      "product_id": "catalogid:13779134234928508851,productid:15343015041157131791,gpcid:549048356659243400,headlineOfferDocid:10917583021213266035,rds:PC_549048356659243400|PROD_PC_549048356659243400,imageDocid:2517638342725719465,mid:576462852819030532,pvt:hg,pvf:",
      "title": "Beats Solo Buds True Wireless Earbuds",
      "price_text": "$59.99",
      "original_price_text": "$80",
      "url": "https://www.google.com/search?ibp=oshop&q=wireless%20earbuds&prds=catalogid:13779134234928508851,productid:15343015041157131791,gpcid:549048356659243400,headlineOfferDocid:10917583021213266035,rds:PC_549048356659243400|PROD_PC_549048356659243400,imageDocid:2517638342725719465,mid:576462852819030532,pvt:hg,pvf:&gl=us&hl=en",
      "is_on_sale": true,
      "discount_text": "25% OFF",
      "images": [
        "https://encrypted-tbn1.gstatic.com/shopping?q=tbn:ANd9GcQixi8Ex7JeurU0u4QA4Sredy6twf-YvNp7AWmsa5fKadRbYr3ZKh5UDRJMxi__blty6Fk7NqDBbGALUH37QFbVjyV9DJYkXMXi-lFitAo"
      ],
      "store_name": "Best Buy",
      "has_multiple_offers": true,
      "rating": 3.8,
      "review_count": 7500,
      "shipping_text": "Free delivery by Thu",
      "return_policy_text": null
    }
  ],
  "query": "wireless earbuds",
  "sort_by": "relevance",
  "page": 1,
  "count": 40
}
```
