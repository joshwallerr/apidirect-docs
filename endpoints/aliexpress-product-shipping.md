# AliExpress Product Shipping

Get the shipping options of an AliExpress product by URL or product ID. Returns each option's service name, cost, delivery time, guaranteed delivery days, tracking and ship-from country for the destination you choose.

## Endpoint

```
GET /v1/aliexpress/product/shipping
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
| `url` | Yes | AliExpress product URL or product ID (e.g. `3256806780004905`) |
| `country` | No | Destination country, as a 2-letter code (default: us) |
| `currency` | No | Currency of the shipping costs, as a 3-letter code (default: USD) |
| `state` | No | Destination state or province (e.g. `Texas`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `shipping_options` | array | Array of shipping options |
| `shipping_options[].option_code` | string | Shipping option code (e.g. `CAINIAO_FULFILLMENT_STD`) |
| `shipping_options[].service_name` | string | Shipping service name (e.g. `AliExpress Selection Standard`) |
| `shipping_options[].cost` | number | Shipping cost, in the requested currency |
| `shipping_options[].is_free` | boolean | Whether shipping is free |
| `shipping_options[].original_cost` | number | Shipping cost before any discount, in the requested currency |
| `shipping_options[].free_shipping_threshold` | number | Order value from which shipping is free, in the requested currency |
| `shipping_options[].cost_below_threshold` | number | Shipping cost for an order below `free_shipping_threshold` |
| `shipping_options[].delivery_days_text` | string | Delivery time as displayed (e.g. `6-13 days`) |
| `shipping_options[].delivery_days_min` | integer | Shortest delivery time, in days |
| `shipping_options[].delivery_date_text` | string | Earliest delivery date as displayed (e.g. `Dec. 30`) |
| `shipping_options[].delivery_days_max` | integer | Longest delivery time, in days |
| `shipping_options[].guaranteed_delivery_days` | integer | Number of days within which delivery is guaranteed |
| `shipping_options[].ship_from` | string | Country the product ships from (e.g. `China`) |
| `shipping_options[].has_tracking` | boolean | Whether the shipment can be tracked |
| `shipping_options[].labels` | array | Labels shown with the shipping option (e.g. `Tracking available`) |
| `selected_option_code` | string | Code of the shipping option selected by default (e.g. `CAINIAO_FULFILLMENT_STD`) |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/aliexpress/product/shipping?url=3256806780004905" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/aliexpress/product/shipping",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "3256806780004905"}
)
print(response.json())
```

## Example Response

```json
{
  "shipping_options": [
    {
      "option_code": "CAINIAO_FULFILLMENT_STD",
      "service_name": "AliExpress Selection Standard",
      "cost": 1.99,
      "is_free": false,
      "original_cost": 1.99,
      "free_shipping_threshold": 10.0,
      "cost_below_threshold": 1.99,
      "delivery_days_text": "8-12 days",
      "delivery_days_min": 8,
      "delivery_date_text": "Jan. 06",
      "delivery_days_max": 12,
      "guaranteed_delivery_days": 60,
      "ship_from": "China",
      "has_tracking": true,
      "labels": [
        "Tracking available"
      ]
    }
  ],
  "selected_option_code": "CAINIAO_FULFILLMENT_STD",
  "count": 1
}
```
