# AliExpress Store Details

Get an AliExpress store by URL or store ID. Returns the store's name, URL and business license URL and, with a keyword for one of its products, its country, opening date, feedback score, positive feedback percentage and feedback count.

## Endpoint

```
GET /v1/aliexpress/store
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
| `url` | Yes | AliExpress store URL or store ID (e.g. `1103665128`) |
| `query` | No | Keyword for a product the store sells, such as its title. Adds the store's country, opening date and feedback figures |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `store` | object | The store |
| `store.store_id` | string | Store ID, the number in the store URL |
| `store.name` | string | Store name |
| `store.url` | string | Store page URL |
| `store.score` | integer | Store's feedback score |
| `store.positive_percentage` | number | Store's positive feedback percentage, from 0 to 100 |
| `store.feedback_count` | integer | Number of feedback ratings left for the store |
| `store.country` | string | Country the store is based in (e.g. `China`) |
| `store.opened_at` | string | Date the store opened |
| `store.is_top_rated` | boolean | Whether AliExpress marks the seller as top rated |
| `store.seller_id` | string | ID of the store's seller account |
| `store.business_type` | string | Seller type code (e.g. `SUPER_LINK_SELLER`) |
| `store.business_license_url` | string | URL of the store's business license page |
| `store.is_big_sale` | boolean | Whether the store takes part in a current AliExpress sale |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/aliexpress/store?url=1103620854&query=Sports%20Wireless%20Earphones%20BT%20Over%20Ear" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/aliexpress/store",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "1103620854", "query": "Sports Wireless Earphones BT Over Ear"}
)
print(response.json())
```

## Example Response

```json
{
  "store": {
    "store_id": "1103620854",
    "name": "Shop1103618920 Store",
    "url": "https://www.aliexpress.com/store/1103620854",
    "score": 2860,
    "positive_percentage": 95.2,
    "feedback_count": 3265,
    "country": "China",
    "opened_at": "2024-03-28",
    "is_top_rated": false,
    "seller_id": "2683659373",
    "business_type": "ONE_STOP_SERVICE",
    "business_license_url": "https://shoprenderview.aliexpress.com/credential/showcredential.htm?storeNum=1103618920",
    "is_big_sale": false
  }
}
```
