# Capterra Product Alternatives

Get Capterra's top alternatives to a product by ID, URL or name. Returns each alternative's vendor, star rating, review count, sub-ratings, pricing plans, primary category and description.

## Endpoint

```
GET /v1/capterra/product/alternatives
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
| `product` | Yes | Capterra product ID (e.g. 135003), product page URL or product name |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `product_id` | string | Capterra product ID |
| `name` | string | Product name |
| `slug` | string | URL slug |
| `url` | string | Alternatives page URL |
| `rating` | number | Average rating, out of 5 |
| `review_count` | integer | Number of reviews |
| `primary_category` | object | Primary category |
| `primary_category.name` | string | Category name |
| `primary_category.slug` | string | URL slug |
| `alternatives` | array | Alternative products |
| `alternatives[].product_id` | string | Capterra product ID |
| `alternatives[].uuid` | string | Capterra product UUID |
| `alternatives[].name` | string | Product name |
| `alternatives[].slug` | string | URL slug |
| `alternatives[].url` | string | Capterra page URL |
| `alternatives[].logo` | string | Logo URL |
| `alternatives[].short_description` | string | Short description |
| `alternatives[].vendor` | string | Vendor name |
| `alternatives[].rating` | number | Average rating, out of 5 |
| `alternatives[].review_count` | integer | Number of reviews |
| `alternatives[].ease_of_use` | number | Average ease-of-use rating, out of 5 |
| `alternatives[].customer_service` | number | Average customer service rating, out of 5 |
| `alternatives[].features_rating` | number | Average features rating, out of 5 |
| `alternatives[].value_for_money` | number | Average value-for-money rating, out of 5 |
| `alternatives[].pricing` | object | Pricing: currency, starting price, plans and free options |
| `alternatives[].pricing.currency` | string | Currency code (e.g. `USD`) |
| `alternatives[].pricing.currency_symbol` | string | Currency symbol |
| `alternatives[].pricing.starting_price` | number | Starting price |
| `alternatives[].pricing.starting_price_plan` | string | Name of the plan the starting price belongs to |
| `alternatives[].pricing.pricing_model` | string | Pricing model (e.g. `Per User`, `Flat Rate`) |
| `alternatives[].pricing.payment_frequency` | string | Payment frequency (e.g. `Per Month`, `One Time`) |
| `alternatives[].pricing.free_trial` | boolean | Whether a free trial is offered |
| `alternatives[].pricing.free_version` | boolean | Whether a free version is offered |
| `alternatives[].pricing.credit_card_required` | string | Whether a credit card is required (e.g. `No`) |
| `alternatives[].pricing.pricing_visible` | boolean | Whether the vendor shows its prices |
| `alternatives[].pricing.description` | string | Vendor's description of its pricing |
| `alternatives[].pricing.plans` | array | Pricing plans |
| `alternatives[].pricing.plans[].name` | string | Plan name |
| `alternatives[].pricing.plans[].starting_price` | number | Starting price |
| `alternatives[].pricing.plans[].custom_price` | string | Price text for custom pricing (e.g. `Contact Vendor for Pricing`) |
| `alternatives[].pricing.plans[].pricing_model` | string | Pricing model (e.g. `Per User`, `Flat Rate`) |
| `alternatives[].pricing.plans[].payment_frequency` | string | Payment frequency (e.g. `Per Month`, `One Time`) |
| `alternatives[].pricing.plans[].price_type` | integer | Price type, `1` or `2` |
| `alternatives[].pricing.plans[].is_default` | boolean | Whether it is the default plan |
| `alternatives[].is_sponsored` | boolean | Whether it is a sponsored listing |
| `alternatives[].published_pages` | array | Pages the product has on Capterra (e.g. `alternatives`, `pricing`, `reviews`) |
| `alternatives[].position` | integer | Position in the results |
| `alternatives[].long_description` | string | Full description |
| `alternatives[].primary_category` | object | Primary category |
| `alternatives[].primary_category.name` | string | Category name |
| `alternatives[].primary_category.slug` | string | URL slug |
| `alternatives[].category_slugs` | array | Slugs of every category the product is listed in |
| `alternatives[].key_features_count` | integer | Number of key features |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/capterra/product/alternatives?product=135003" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/capterra/product/alternatives",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"product": "135003"}
)
print(response.json())
```

## Example Response

```json
{
  "product_id": "135003",
  "name": "Slack",
  "slug": "Slack",
  "url": "https://www.capterra.com/p/135003/Slack/alternatives/",
  "rating": 4.7,
  "review_count": 24748,
  "primary_category": {
    "name": "Remote Work",
    "slug": "remote-work-software"
  },
  "alternatives": [
    {
      "product_id": "247901",
      "uuid": "55deb199-2462-4df1-997d-a78a00b635e4",
      "name": "Google Workspace",
      "slug": "Google-Workspace",
      "url": "https://www.capterra.com/p/247901/Google-Workspace/",
      "logo": "https://gdm-catalog-fmapi-prod.imgix.net/ProductLogo/5179d6b3-aa3f-403b-8cb4-718850815472.png",
      "short_description": "Google Workspace is how teams of all sizes connect, create, and collaborate — to drive innovation from any device, and any location.",
      "vendor": "Google",
      "rating": 4.7,
      "review_count": 89612,
      "ease_of_use": 4.7,
      "customer_service": 4.3,
      "features_rating": 4.5,
      "value_for_money": 4.7,
      "pricing": {
        "currency": "USD",
        "currency_symbol": "$",
        "starting_price": 7,
        "starting_price_plan": "Starter",
        "pricing_model": "Per User",
        "payment_frequency": "Per Month",
        "free_trial": true,
        "free_version": false,
        "credit_card_required": null,
        "pricing_visible": true,
        "description": null,
        "plans": [
          {
            "name": "Starter",
            "starting_price": 7,
            "custom_price": null,
            "pricing_model": "Per User",
            "payment_frequency": "Per Month",
            "price_type": 1,
            "is_default": true
          },
          {
            "name": "Standard",
            "starting_price": 14,
            "custom_price": null,
            "pricing_model": "Per User",
            "payment_frequency": "Per Month",
            "price_type": 1,
            "is_default": false
          }
        ]
      },
      "is_sponsored": false,
      "published_pages": [
        "alternatives",
        "pricing",
        "reviews"
      ],
      "position": 6,
      "long_description": "Google Workspace's word processing for teams. Work on a single document with team members or people outside your company. See edits as others type, communicate through built-in chat and ask questions by including comments. Create, edit and share docs from your iPhone, iPad or Android devices. Use Chrome for Mac or PC to work in Docs, even when you’re offline.",
      "primary_category": {
        "name": "Document Management",
        "slug": "document-management-software"
      },
      "category_slugs": [
        "video-conferencing-software",
        "collaboration-software",
        "document-management-software"
      ],
      "key_features_count": 11
    }
  ]
}
```
