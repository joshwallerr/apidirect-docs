# Capterra Product Pricing

Get a Capterra product's pricing page by ID, URL or name. Returns the starting price, every plan with its price, pricing model and payment frequency, free trial and free version flags, the vendor's pricing description, value-for-money rating and pricing review quotes.

## Endpoint

```
GET /v1/capterra/product/pricing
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
| `pricing` | object | The product's pricing page |
| `pricing.product_id` | string | Capterra product ID |
| `pricing.uuid` | string | Capterra product UUID |
| `pricing.name` | string | Product name |
| `pricing.slug` | string | URL slug |
| `pricing.url` | string | Capterra page URL |
| `pricing.vendor` | string | Vendor name |
| `pricing.value_for_money` | number | Average value-for-money rating, out of 5 |
| `pricing.capterra_rating` | number | Capterra star rating, out of 5 |
| `pricing.capterra_review_count` | integer | Number of reviews |
| `pricing.good_value_ratio` | number | Good-value ratio, 0 to 1 |
| `pricing.pricing` | object | Pricing: currency, starting price, plans and free options |
| `pricing.pricing.currency` | string | Currency code (e.g. `USD`) |
| `pricing.pricing.currency_symbol` | string | Currency symbol |
| `pricing.pricing.starting_price` | number | Starting price |
| `pricing.pricing.starting_price_plan` | string | Name of the plan the starting price belongs to |
| `pricing.pricing.pricing_model` | string | Pricing model (e.g. `Per User`, `Flat Rate`) |
| `pricing.pricing.payment_frequency` | string | Payment frequency (e.g. `Per Month`, `One Time`) |
| `pricing.pricing.free_trial` | boolean | Whether a free trial is offered |
| `pricing.pricing.free_version` | boolean | Whether a free version is offered |
| `pricing.pricing.credit_card_required` | string | Whether a credit card is required (e.g. `No`) |
| `pricing.pricing.pricing_visible` | boolean | Whether the vendor shows its prices |
| `pricing.pricing.description` | string | Vendor's description of its pricing |
| `pricing.pricing.plans` | array | Pricing plans |
| `pricing.pricing.plans[].name` | string | Plan name |
| `pricing.pricing.plans[].starting_price` | number | Starting price |
| `pricing.pricing.plans[].custom_price` | string | Price text for custom pricing (e.g. `Contact Vendor for Pricing`) |
| `pricing.pricing.plans[].pricing_model` | string | Pricing model (e.g. `Per User`, `Flat Rate`) |
| `pricing.pricing.plans[].payment_frequency` | string | Payment frequency (e.g. `Per Month`, `One Time`) |
| `pricing.pricing.plans[].price_type` | integer | Price type, `1` or `2` |
| `pricing.pricing.plans[].is_default` | boolean | Whether it is the default plan |
| `pricing.pricing_reviews` | array | Review quotes about pricing |
| `pricing.pricing_reviews[].review_id` | string | Review ID |
| `pricing.pricing_reviews[].quote` | string | Quote from the review |
| `pricing.pricing_reviews[].rating` | integer | Reviewer's overall rating, out of 5 |
| `pricing.pricing_reviews[].reviewer_name` | string | Reviewer's name |
| `pricing.pricing_reviews[].reviewer_role` | string | Reviewer's role or job title |
| `pricing.pricing_reviews[].reviewer_picture_url` | string | Reviewer's photo URL |
| `pricing.pricing_reviews[].verified_linkedin` | boolean | Whether the reviewer is verified through LinkedIn |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/capterra/product/pricing?product=135003" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/capterra/product/pricing",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"product": "135003"}
)
print(response.json())
```

## Example Response

```json
{
  "pricing": {
    "product_id": "135003",
    "uuid": "964a02e4-2901-4992-aea5-a6d200b696d4",
    "name": "Slack",
    "slug": "Slack",
    "url": "https://www.capterra.com/p/135003/Slack/pricing/",
    "vendor": "Salesforce",
    "value_for_money": 4.5,
    "capterra_rating": 4.7,
    "capterra_review_count": 24748,
    "good_value_ratio": 0.932,
    "pricing": {
      "currency": "USD",
      "currency_symbol": "$",
      "starting_price": 8.75,
      "starting_price_plan": "Pro",
      "pricing_model": "Per User",
      "payment_frequency": "Per Month",
      "free_trial": true,
      "free_version": true,
      "credit_card_required": null,
      "pricing_visible": true,
      "description": "Slack is available across three premium tiers with pricing based per user per month, outlined below:\n\nPro Plan: $7.25/user/month (billed annually) or $8.75/user/month (billed monthly)\n\nBusiness Plus Plan: $12.50/user/month (billed annually) or $15.00/user/month (billed monthly)\n\nEnterprise Grid: contact Slack for custom pricing details",
      "plans": [
        {
          "name": "Pro",
          "starting_price": 8.75,
          "custom_price": null,
          "pricing_model": "Per User",
          "payment_frequency": "Per Month",
          "price_type": 1,
          "is_default": true
        },
        {
          "name": "Business+",
          "starting_price": 15,
          "custom_price": null,
          "pricing_model": "Per User",
          "payment_frequency": "Per Month",
          "price_type": 1,
          "is_default": false
        }
      ]
    },
    "pricing_reviews": [
      {
        "review_id": "Capterra___7178572",
        "quote": "Slack can become expensive as teams grow, and the free plan has file storage and message history limits.",
        "rating": 5,
        "reviewer_name": "Yogesh S.",
        "reviewer_role": "Flutter Developer",
        "reviewer_picture_url": "https://reviews.capterra.com/cdn/profile-images/linkedin/d548c9d74460d170c66430edffcac3b76ba1c2877153b2adbba50aee22bf93f1.jpeg",
        "verified_linkedin": true
      },
      {
        "review_id": "Capterra___7212156",
        "quote": "Per seat pricing adds up quickly at scale, and the message history limit on the free plan makes a real trial hard.",
        "rating": 4,
        "reviewer_name": "Koshish S.",
        "reviewer_role": "Software Development Engineer",
        "reviewer_picture_url": "https://reviews.capterra.com/cdn/profile-images/linkedin/ebd5adffe447eaf76bf5de63a1a058b373e64fec1fb96a5637cfc937088c9eed.jpeg",
        "verified_linkedin": true
      }
    ]
  }
}
```
