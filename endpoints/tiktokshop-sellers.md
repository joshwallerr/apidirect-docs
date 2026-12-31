# TikTok Shop Seller Search

Search TikTok Shop sellers in the US by keyword. Returns each seller's ID, name, logo and verification status.

## Endpoint

```
GET /v1/tiktokshop/sellers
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `sellers` | array | Array of matching sellers |
| `sellers[].seller_id` | string | TikTok Shop seller ID |
| `sellers[].name` | string | Seller name |
| `sellers[].logo` | string | Seller's logo URL |
| `sellers[].is_verified` | boolean | Whether the seller is verified |
| `query` | string | Search keyword |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/sellers?query=yoga%20mat" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/sellers",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "yoga mat"}
)
print(response.json())
```

## Example Response

```json
{
  "sellers": [
    {
      "seller_id": "7495297466480036444",
      "name": "Spreetail",
      "logo": "https://p19-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/185f19914ae34c7f8fc82eb5f6c7d7da~tplv-fhlh96nyum-resize-png:300:300.png?dr=12184&t=555f072d&ps=933b5bde&shp=905da467&shcp=d9d491bf&idc=useast5&from=2422056039",
      "is_verified": true
    }
  ],
  "query": "yoga mat",
  "count": 1
}
```
