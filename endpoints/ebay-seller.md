# eBay Seller Profile

Get an eBay seller's profile by username or profile URL. Returns feedback score, positive feedback percentage, ratings by period, items sold, followers, store, location, join date and the business details the seller publishes.

## Endpoint

```
GET /v1/ebay/seller
```

**Price:** $0.0075 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `username` | Yes | eBay seller username or profile URL (e.g. `musicmagpie`) |
| `country` | No | eBay site to use: us (default), gb, de, au, ca, fr, it, es, nl, at, ch, ie, pl |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `seller` | object | The seller |
| `seller.username` | string | Seller's eBay username |
| `seller.positive_percentage` | number | Percent of the seller's feedback that is positive |
| `seller.sold_text` | string | Number of items sold as displayed (e.g. `52.3M`) |
| `seller.followers_text` | string | Number of followers as displayed (e.g. `509K`) |
| `seller.store_name` | string | Name of the seller's store |
| `seller.has_store` | boolean | Whether the seller has an eBay store |
| `seller.store_slug` | string | Name of the store in its URL (e.g. `musicmagpie`) |
| `seller.store_url` | string | Store page URL |
| `seller.feedback_score` | integer | Seller's feedback score |
| `seller.positive_percentage_last_12_months` | number | Percent of the seller's feedback from the last 12 months that is positive |
| `seller.location` | string | Country the seller is located in |
| `seller.is_business_seller` | boolean | Whether the seller is a business seller |
| `seller.is_top_rated` | boolean | Whether the seller is a Top Rated Seller |
| `seller.feedback_ratings` | object | Number of feedback ratings by type and period |
| `seller.feedback_ratings.positive` | object | Positive ratings by period |
| `seller.feedback_ratings.positive.past_month` | integer | Number of positive ratings in the past month |
| `seller.feedback_ratings.positive.past_6_months` | integer | Number of positive ratings in the past 6 months |
| `seller.feedback_ratings.positive.past_year` | integer | Number of positive ratings in the past year |
| `seller.feedback_ratings.neutral` | object | Neutral ratings by period |
| `seller.feedback_ratings.neutral.past_month` | integer | Number of neutral ratings in the past month |
| `seller.feedback_ratings.neutral.past_6_months` | integer | Number of neutral ratings in the past 6 months |
| `seller.feedback_ratings.neutral.past_year` | integer | Number of neutral ratings in the past year |
| `seller.feedback_ratings.negative` | object | Negative ratings by period |
| `seller.feedback_ratings.negative.past_month` | integer | Number of negative ratings in the past month |
| `seller.feedback_ratings.negative.past_6_months` | integer | Number of negative ratings in the past 6 months |
| `seller.feedback_ratings.negative.past_year` | integer | Number of negative ratings in the past year |
| `seller.detailed_ratings` | object | Detailed seller ratings out of 5, by area (e.g. `Communication`) |
| `seller.description` | string | Seller's own description |
| `seller.business_info_status` | string | Whether business details are published (e.g. `published`, `not_published`, `not_business_seller`) |
| `seller.is_business_seller_registered` | boolean | Whether the seller is shown as registered as a business seller |
| `seller.member_since` | string | Date the seller joined eBay |
| `seller.business_info` | object | Business details the seller publishes |
| `seller.business_info.legal_name` | string | Legal name of the business |
| `seller.business_info.first_name` | string | First name of the contact person |
| `seller.business_info.last_name` | string | Last name of the contact person |
| `seller.business_info.address` | string | Business address |
| `seller.business_info.phone_number` | string | Business phone number |
| `seller.business_info.email` | string | Business email address |
| `seller.business_info.registration_number` | string | Company registration number |
| `seller.business_info.contact_name` | string | Full name of the contact person |
| `seller.business_info.fields` | array | All business details as label and value pairs |
| `seller.business_info.fields[].label` | string | Label as displayed (e.g. `Business name`) |
| `seller.business_info.fields[].value` | string | Value of the detail |
| `seller.business_info.vat_number` | string | VAT number |
| `seller.primary_category` | string | Name of the seller's main category |
| `seller.primary_category_id` | string | eBay category ID of the main category |
| `seller.categories` | array | Categories the seller lists items in |
| `seller.categories[].name` | string | Category name |
| `seller.categories[].category_id` | string | eBay category ID |
| `seller.category_source` | string | Type of category listed (e.g. `ebay` for eBay's own categories) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/ebay/seller?username=musicmagpie" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/ebay/seller",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "musicmagpie"}
)
print(response.json())
```

## Example Response

```json
{
  "seller": {
    "username": "musicmagpie",
    "positive_percentage": 98.9,
    "sold_text": "52.4M",
    "followers_text": "510K",
    "store_name": "musicMagpie Shop",
    "has_store": true,
    "store_slug": "musicmagpie",
    "store_url": "https://www.ebay.com/str/musicmagpie",
    "feedback_score": 14224730,
    "positive_percentage_last_12_months": 98.9,
    "location": "United Kingdom",
    "is_business_seller": true,
    "is_top_rated": false,
    "feedback_ratings": {
      "positive": {
        "past_month": 347080,
        "past_6_months": 1560596,
        "past_year": 2483871
      },
      "neutral": {
        "past_month": 1116,
        "past_6_months": 6646,
        "past_year": 13217
      },
      "negative": {
        "past_month": 1127,
        "past_6_months": 5217,
        "past_year": 9110
      }
    },
    "detailed_ratings": {
      "Accurate description": 4.9,
      "Communication": 5.0,
      "Reasonable shipping cost": 5.0,
      "Shipping speed": 4.9
    },
    "description": "musicMagpie is one of eBay’s most popular and trusted sellers. Save money on great entertainment and tech with our huge selection of CDs, DVDs, BluRays, Games, Books and tech at amazing prices. We refurbish products, giving them a second life - smart for you, smart for the planet. Buying from us isn’t just good for your wallet; it’s good for the environment too. We also sell new products direct from the manufacturer. These are just like the DVDs you’d buy from a shop, except often much cheaper! For the best deals on CDs, DVDs, games and electronics on the web, look no further.",
    "business_info_status": "not_published",
    "is_business_seller_registered": true,
    "member_since": "2011-02-02",
    "business_info": null,
    "primary_category": null,
    "primary_category_id": null,
    "categories": [],
    "category_source": null
  }
}
```
