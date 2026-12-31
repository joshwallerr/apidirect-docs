# Shopify Store Details

Get a Shopify store's details by domain. Returns its name, description, currency, location, shipping countries, number of published products and collections, accepted card brands and social profiles.

## Endpoint

```
GET /v1/shopify/store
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
| `domain` | Yes | Store domain (e.g. `allbirds.com`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `store` | object | The store |
| `store.name` | string | Store name |
| `store.domain` | string | Store's primary domain |
| `store.myshopify_domain` | string | Store's address on myshopify.com |
| `store.currency` | string | Store's currency code |
| `store.money_format` | string | Template the store uses to format prices |
| `store.description` | string | Store description |
| `store.country` | string | Country code of the store |
| `store.state` | string | State or province of the store |
| `store.city` | string | City of the store |
| `store.ships_to_countries` | array | Country codes of the countries the store ships to |
| `store.product_count` | integer | Number of published products |
| `store.collection_count` | integer | Number of published collections |
| `store.card_brands` | array | Card brands the store accepts (e.g. `visa`, `master`) |
| `store.has_shop_pay_installments` | boolean | Whether the store offers Shop Pay Installments |
| `store.social_links` | array | URLs of the store's social profiles |
| `store.url` | string | Store URL |
| `store.is_password_protected` | boolean | Whether the storefront is password protected |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/shopify/store?domain=allbirds.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/shopify/store",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "allbirds.com"}
)
print(response.json())
```

## Example Response

```json
{
  "store": {
    "name": "Allbirds",
    "domain": "www.allbirds.com",
    "myshopify_domain": "weareallbirds.myshopify.com",
    "currency": "USD",
    "money_format": "${{amount}}",
    "description": "The world’s most comfortable shoes, made with natural materials like merino wool, eucalyptus tree fiber, and sugar cane, Allbirds has created the comfiest shoes on the planet.",
    "country": "US",
    "state": "California",
    "city": "Beverly Hills",
    "ships_to_countries": [
      "AT",
      "AU",
      "BE",
      "BG",
      "CA",
      "CZ",
      "DE",
      "DK",
      "EE",
      "ES",
      "FI",
      "FR"
    ],
    "product_count": 324,
    "collection_count": 1357,
    "card_brands": [
      "visa",
      "master",
      "american_express",
      "discover",
      "diners_club"
    ],
    "has_shop_pay_installments": true,
    "social_links": [
      "https://www.instagram.com/allbirds",
      "http://pinterest.com/weareallbirds",
      "https://www.facebook.com/weareallbirds"
    ],
    "url": "https://www.allbirds.com",
    "is_password_protected": false
  }
}
```
