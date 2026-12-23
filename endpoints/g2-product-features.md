# G2 Product Features

Get a G2 product's feature list by slug or URL. Returns every feature with its name and description, grouped as on G2, plus the group and feature counts.

## Endpoint

```
GET /v1/g2/product/features
```

**Price:** $0.006 per request
**Free tier:** 50 requests/month

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `product` | Yes | Product slug (e.g. `slack`) or G2 product URL |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `product` | object | The product |
| `product.slug` | string | Product slug |
| `product.name` | string | Product name |
| `product.url` | string | URL of the product's features page |
| `groups` | array | Array of feature groups |
| `groups[].name` | string | Feature group name |
| `groups[].feature_count` | integer | Number of features in the group |
| `groups[].features` | array | Features in the group |
| `groups[].features[].name` | string | Feature name |
| `groups[].features[].description` | string | Feature description |
| `group_count` | integer | Number of feature groups |
| `feature_count` | integer | Total number of features |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/product/features?product=slack" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/product/features",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"product": "slack"}
)
print(response.json())
```

## Example Response

```json
{
  "product": {
    "slug": "slack",
    "name": "Slack",
    "url": "https://www.g2.com/products/slack/features"
  },
  "groups": [
    {
      "name": "Business Instant Messaging",
      "feature_count": 9,
      "features": [
        {
          "name": "File Sharing",
          "description": "Allows users to send and open various file types."
        },
        {
          "name": "Notifications",
          "description": "Notifies users when they have been contacted or tagged."
        }
      ]
    }
  ],
  "group_count": 54,
  "feature_count": 430
}
```
