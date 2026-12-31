# AliExpress Product Description

Get the description of an AliExpress product by URL or product ID. Returns the description text and the URLs of the images in it, with a choice of language.

## Endpoint

```
GET /v1/aliexpress/product/description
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
| `language` | No | Language of the returned text, as a 2-letter code (default: en) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `description` | string | Description text |
| `images` | array | URLs of the images in the description |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/aliexpress/product/description?url=3256806780004905" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/aliexpress/product/description",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "3256806780004905"}
)
print(response.json())
```

## Example Response

```json
{
  "description": "KZ EDX PRO In Ear Earphones Dynamic Earphones HIFI Music Sport Earbuds Sport Noise Cancelling Headset KZ EDX PRO DQ6 ZS10PRO MT1\nNotice: For KZ brand products, all the original cables are double-parallel pink gold cables are changed to double-parallel black cables, and 2 versions are shipped randomly If you have any questions, please contact customer service. Have a nice shopping!\nSpecification:\n1. Product Name: KZ EDX pro\n2. Brand: KZ\n3. Model: EDX PRO\n4. Earphone type: In-ear\n5. Impedance: 16Ω…",
  "images": [
    "https://ae-pic-a1.aliexpress-media.com/kf/Hede3dec21c234cb28d3b6d704003f8e3y.jpg",
    "https://ae-pic-a1.aliexpress-media.com/kf/Ha2a02f4e5cba467cb8118716d612fea0B.jpg",
    "https://ae-pic-a1.aliexpress-media.com/kf/H88802a800fed4570aed690a372b6f73dw.jpg"
  ]
}
```
