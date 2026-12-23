# Capterra Product Comparison

Compare Capterra products side by side in one category. Returns each product's vendor, ratings, positive, neutral and negative review counts, positive and negative topics with review snippets, pricing, category features, integrations and alternatives, plus the category's top products.

## Endpoint

```
GET /v1/capterra/products/compare
```

**Price:** $0.006 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 50,000 | $0.006 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `products` | Yes | Capterra product IDs, comma-separated (e.g. 135003,168668) |
| `category` | No | Slug of the category to compare in (e.g. remote-work-software) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `category` | object | The category |
| `category.name` | string | Category name |
| `category.slug` | string | URL slug |
| `category.category_id` | string | Capterra category ID |
| `products` | array | Array of compared products |
| `products[].product_id` | string | Capterra product ID |
| `products[].uuid` | string | Capterra product UUID |
| `products[].name` | string | Product name |
| `products[].former_name` | string | Former product name |
| `products[].slug` | string | URL slug |
| `products[].url` | string | Capterra page URL |
| `products[].logo` | string | Logo URL |
| `products[].vendor` | object | The vendor |
| `products[].vendor.name` | string | Vendor name |
| `products[].vendor.location` | string | Vendor's location |
| `products[].vendor.year_founded` | integer | Year the vendor was founded |
| `products[].best_for` | string | Who the product is best for |
| `products[].category` | object | Product's category |
| `products[].category.name` | string | Category name |
| `products[].category.slug` | string | URL slug |
| `products[].rating` | number | Average rating, out of 5 |
| `products[].rating_exact` | number | Average rating, unrounded |
| `products[].review_count` | integer | Number of reviews |
| `products[].ease_of_use` | number | Average ease-of-use rating, out of 5 |
| `products[].customer_service` | number | Average customer service rating, out of 5 |
| `products[].features_rating` | number | Average features rating, out of 5 |
| `products[].value_for_money` | number | Average value-for-money rating, out of 5 |
| `products[].ratings_in_category` | object | Ratings from reviews in the category |
| `products[].ratings_in_category.ease_of_use` | object | Ease-of-use rating from reviews in the category |
| `products[].ratings_in_category.ease_of_use.rating` | number | Average rating, out of 5 |
| `products[].ratings_in_category.ease_of_use.review_count` | integer | Number of reviews behind the rating |
| `products[].ratings_in_category.customer_support` | object | Customer support rating from reviews in the category |
| `products[].ratings_in_category.customer_support.rating` | number | Average rating, out of 5 |
| `products[].ratings_in_category.customer_support.review_count` | integer | Number of reviews behind the rating |
| `products[].reviews_positive` | integer | Number of positive reviews |
| `products[].reviews_neutral` | integer | Number of neutral reviews |
| `products[].reviews_negative` | integer | Number of negative reviews |
| `products[].positive_topics` | array | Topics mentioned positively |
| `products[].neutral_topics` | array | Topics mentioned neutrally |
| `products[].negative_topics` | array | Topics mentioned negatively |
| `products[].positive_snippet_count` | integer | Number of positive review snippets |
| `products[].negative_snippet_count` | integer | Number of negative review snippets |
| `products[].positive_snippets` | array | Positive review snippets |
| `products[].positive_snippets[].text` | string | Snippet text |
| `products[].positive_snippets[].review_id` | string | Review ID |
| `products[].positive_snippets[].written_on` | string | Date and time written (UTC) |
| `products[].positive_snippets[].source_site` | string | Site the review was first posted on |
| `products[].positive_snippets[].time_used` | string | How long the reviewer has used the product (e.g. `1-2 years`) |
| `products[].positive_snippets[].author_name` | string | Reviewer's name |
| `products[].positive_snippets[].author_job_title` | string | Reviewer's job title |
| `products[].positive_snippets[].author_industry` | string | Reviewer's industry |
| `products[].positive_snippets[].reviewer` | object | Reviewer details |
| `products[].positive_snippets[].reviewer.company_size` | string | Reviewer's company size |
| `products[].positive_snippets[].author_avatar` | string | Reviewer's photo URL |
| `products[].positive_snippets[].reviewer.validated_by` | array | How the reviewer was validated (e.g. `LinkedIn`, `BusinessEmail`) |
| `products[].negative_snippets` | array | Negative review snippets |
| `products[].negative_snippets[].text` | string | Snippet text |
| `products[].negative_snippets[].review_id` | string | Review ID |
| `products[].negative_snippets[].written_on` | string | Date and time written (UTC) |
| `products[].negative_snippets[].source_site` | string | Site the review was first posted on |
| `products[].negative_snippets[].time_used` | string | How long the reviewer has used the product (e.g. `1-2 years`) |
| `products[].negative_snippets[].author_name` | string | Reviewer's name |
| `products[].negative_snippets[].author_job_title` | string | Reviewer's job title |
| `products[].negative_snippets[].author_industry` | string | Reviewer's industry |
| `products[].negative_snippets[].reviewer` | object | Reviewer details |
| `products[].negative_snippets[].reviewer.company_size` | string | Reviewer's company size |
| `products[].negative_snippets[].author_avatar` | string | Reviewer's photo URL |
| `products[].negative_snippets[].reviewer.validated_by` | array | How the reviewer was validated (e.g. `LinkedIn`, `BusinessEmail`) |
| `products[].reviews_by_company_size` | object | Number of reviews by reviewer company size |
| `products[].reviews_by_company_size.11_50_employees` | integer | Reviews from companies of 11-50 employees |
| `products[].reviews_by_company_size.51_200_employees` | integer | Reviews from companies of 51-200 employees |
| `products[].reviews_by_company_size.2_10_employees` | integer | Reviews from companies of 2-10 employees |
| `products[].reviews_by_company_size.201_500_employees` | integer | Reviews from companies of 201-500 employees |
| `products[].reviews_by_company_size.1,001_5,000_employees` | integer | Reviews from companies of 1,001-5,000 employees |
| `products[].reviews_by_company_size.501_1,000_employees` | integer | Reviews from companies of 501-1,000 employees |
| `products[].reviews_by_company_size.self_employed` | integer | Reviews from self-employed reviewers |
| `products[].reviews_by_company_size.10,001+_employees` | integer | Reviews from companies of 10,001+ employees |
| `products[].reviews_by_company_size.5,001_10,000_employees` | integer | Reviews from companies of 5,001-10,000 employees |
| `products[].reviews_by_category` | array | Number of reviews by category |
| `products[].reviews_by_category[].category` | string | Category name |
| `products[].reviews_by_category[].slug` | string | URL slug |
| `products[].reviews_by_category[].reviews` | integer | Number of reviews in the category |
| `products[].pricing` | object | Pricing: currency, starting price, plans and free options |
| `products[].pricing.currency` | string | Currency code (e.g. `USD`) |
| `products[].pricing.currency_symbol` | string | Currency symbol |
| `products[].pricing.starting_price` | number | Starting price |
| `products[].pricing.starting_price_plan` | string | Name of the plan the starting price belongs to |
| `products[].pricing.pricing_model` | string | Pricing model (e.g. `Per User`, `Flat Rate`) |
| `products[].pricing.payment_frequency` | string | Payment frequency (e.g. `Per Month`, `One Time`) |
| `products[].pricing.free_trial` | boolean | Whether a free trial is offered |
| `products[].pricing.free_version` | boolean | Whether a free version is offered |
| `products[].pricing.credit_card_required` | string | Whether a credit card is required (e.g. `No`) |
| `products[].pricing.pricing_visible` | boolean | Whether the vendor shows its prices |
| `products[].pricing.description` | string | Vendor's description of its pricing |
| `products[].pricing.plans` | array | Pricing plans |
| `products[].pricing.plans[].name` | string | Plan name |
| `products[].pricing.plans[].starting_price` | number | Starting price |
| `products[].pricing.plans[].custom_price` | string | Price text for custom pricing (e.g. `Contact Vendor for Pricing`) |
| `products[].pricing.plans[].pricing_model` | string | Pricing model (e.g. `Per User`, `Flat Rate`) |
| `products[].pricing.plans[].payment_frequency` | string | Payment frequency (e.g. `Per Month`, `One Time`) |
| `products[].pricing.plans[].price_type` | integer | Price type, `1` or `2` |
| `products[].pricing.plans[].is_default` | boolean | Whether it is the default plan |
| `products[].free_trial` | boolean | Whether a free trial is offered |
| `products[].free_version` | boolean | Whether a free version is offered |
| `products[].deployment` | array | Deployment options (e.g. `Hosted Deployment (Cloud/SaaS/Web)`) |
| `products[].support` | array | Support options (e.g. `Email/Help Desk`, `Chat`) |
| `products[].training` | array | Training options (e.g. `Live Online`, `Documentation`) |
| `products[].category_features` | array | The category's features and whether the product has each |
| `products[].category_features[].name` | string | Feature name |
| `products[].category_features[].type` | string | `Core`, `Common`, `Optional` or `Unverified` |
| `products[].category_features[].has_feature` | boolean | Whether the product has the feature |
| `products[].category_features[].definition` | string | Feature definition |
| `products[].integrations` | array | Products it integrates with |
| `products[].integrations[].product_id` | string | Capterra product ID |
| `products[].integrations[].name` | string | Product name |
| `products[].integrations[].slug` | string | URL slug |
| `products[].alternatives` | array | Alternative products |
| `products[].alternatives[].name` | string | Product name |
| `products[].alternatives[].product_id` | string | Capterra product ID |
| `products[].alternatives[].slug` | string | URL slug |
| `products[].shortlist_badges` | array | Capterra Shortlist badges |
| `products[].shortlist_badges[].type` | string | Badge type (e.g. `shortlist`) |
| `products[].shortlist_badges[].category` | string | Category of the badge |
| `products[].shortlist_badges[].year` | integer | Year of the badge |
| `products[].screenshots` | array | Screenshots |
| `products[].screenshots[].url` | string | Screenshot URL |
| `products[].screenshots[].caption` | string | Caption |
| `products[].profile_updated_at` | string | Date and time the profile was last updated (UTC) |
| `products[].published_pages` | array | Pages the product has on Capterra (e.g. `alternatives`, `pricing`, `reviews`) |
| `popular_comparisons` | array | Popular comparisons, each a pair of products with name, product_id and slug |
| `top_products_in_category` | array | Top products in the category |
| `top_products_in_category[].product_id` | string | Capterra product ID |
| `top_products_in_category[].name` | string | Product name |
| `top_products_in_category[].slug` | string | URL slug |
| `top_products_in_category[].rating` | number | Average rating, out of 5 |
| `top_products_in_category[].review_count` | integer | Number of reviews |
| `missing_product_ids` | array | Requested product IDs missing from the comparison |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/capterra/products/compare?products=135003%2C168668" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/capterra/products/compare",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"products": "135003,168668"}
)
print(response.json())
```

## Example Response

```json
{
  "category": {
    "name": "Remote Work",
    "slug": "remote-work-software",
    "category_id": "31855"
  },
  "products": [
    {
      "product_id": "135003",
      "uuid": "964a02e4-2901-4992-aea5-a6d200b696d4",
      "name": "Slack",
      "former_name": "Slack",
      "slug": "Slack",
      "url": "https://www.capterra.com/p/135003/Slack/",
      "logo": "https://gdm-catalog-fmapi-prod.imgix.net/ProductLogo/91f64896-759a-41ae-8d14-d540f90c5870.png",
      "vendor": {
        "name": "Salesforce",
        "location": "United States",
        "year_founded": 2003
      },
      "best_for": "Slack is used by engineering departments, IT professionals, customer service teams, sales representatives, project managers, marketing teams, HR departments, and security professionals.",
      "category": {
        "name": "Remote Work",
        "slug": "remote-work-software"
      },
      "rating": 4.7,
      "rating_exact": 4.665265897903378,
      "review_count": 24748,
      "ease_of_use": 4.6,
      "customer_service": 4.4,
      "features_rating": 4.6,
      "value_for_money": 4.5,
      "ratings_in_category": {
        "ease_of_use": {
          "rating": 4.8,
          "review_count": 1500
        },
        "customer_support": {
          "rating": 4.6,
          "review_count": 983
        }
      },
      "reviews_positive": 23655,
      "reviews_neutral": 912,
      "reviews_negative": 181,
      "positive_topics": [
        "File Sharing",
        "Threads"
      ],
      "neutral_topics": [
        "Search Functionality",
        "Notifications"
      ],
      "negative_topics": [
        "Features",
        "Channels"
      ],
      "positive_snippet_count": 3765,
      "negative_snippet_count": 1007,
      "positive_snippets": [
        {
          "text": "The integration surface is the real value for an engineering team: incoming webhooks, the Events API, and Workflow Builder let us pipe CI results, on call pages, and alarm state into the channel that owns the service, so triage happens in one place instead of across three tools.",
          "review_id": "Capterra___7212156",
          "written_on": "2026-09-10 22:42:57",
          "source_site": "CAPTERRA",
          "time_used": "2+ years",
          "author_name": "Koshish Shrestha",
          "author_job_title": "Software Development Engineer",
          "author_industry": "Internet",
          "reviewer": {
            "company_size": "10,001+ employees",
            "validated_by": [
              "LinkedIn",
              "BusinessEmail",
              "ProofOfLink"
            ]
          },
          "author_avatar": "https://reviews.capterra.com/cdn/profile-images/linkedin/ebd5adffe447eaf76bf5de63a1a058b373e64fec1fb96a5637cfc937088c9eed.jpeg"
        },
        {
          "text": "File Sharing is useful for keeping work-related documents accessible within conversations, and Meeting features provide another convenient way to coordinate with colleagues. Although there can occasionally be minor Bugs and Issues, they have not significantly affected my experience.",
          "review_id": "Capterra___7216692",
          "written_on": "2026-09-21 17:11:55",
          "source_site": "CAPTERRA",
          "time_used": "2+ years",
          "author_name": "Nikitha Yalavarthi",
          "author_job_title": "AI Proposal Intern",
          "author_industry": "Computer Software",
          "reviewer": {
            "company_size": "201-500 employees",
            "validated_by": [
              "LinkedIn",
              "BusinessEmail",
              "ProofOfLink"
            ]
          },
          "author_avatar": "https://reviews.capterra.com/cdn/profile-images/linkedin/af95b746320fdc7c494e74558efb11e664e7ee06ef92dc2a1f0e5c519dc7ba84.jpeg"
        }
      ],
      "negative_snippets": [
        {
          "text": "Per seat pricing adds up quickly at scale, and the message history limit on the free plan makes a real trial hard.",
          "review_id": "Capterra___7212156",
          "written_on": "2026-09-10 22:42:57",
          "source_site": "CAPTERRA",
          "time_used": "2+ years",
          "author_name": "Koshish Shrestha",
          "author_job_title": "Software Development Engineer",
          "author_industry": "Internet",
          "reviewer": {
            "company_size": "10,001+ employees",
            "validated_by": [
              "LinkedIn",
              "BusinessEmail",
              "ProofOfLink"
            ]
          },
          "author_avatar": "https://reviews.capterra.com/cdn/profile-images/linkedin/ebd5adffe447eaf76bf5de63a1a058b373e64fec1fb96a5637cfc937088c9eed.jpeg"
        },
        {
          "text": "I have occasionally experienced minor bugs and issues such as delayed notifications or messages taking time to synchronize.",
          "review_id": "Capterra___7216692",
          "written_on": "2026-09-21 17:11:55",
          "source_site": "CAPTERRA",
          "time_used": "2+ years",
          "author_name": "Nikitha Yalavarthi",
          "author_job_title": "AI Proposal Intern",
          "author_industry": "Computer Software",
          "reviewer": {
            "company_size": "201-500 employees",
            "validated_by": [
              "LinkedIn",
              "BusinessEmail",
              "ProofOfLink"
            ]
          },
          "author_avatar": "https://reviews.capterra.com/cdn/profile-images/linkedin/af95b746320fdc7c494e74558efb11e664e7ee06ef92dc2a1f0e5c519dc7ba84.jpeg"
        }
      ],
      "reviews_by_company_size": {
        "11_50_employees": 5674,
        "51_200_employees": 4175,
        "2_10_employees": 4034,
        "201_500_employees": 2047,
        "1,001_5,000_employees": 1627,
        "501_1,000_employees": 1392,
        "self_employed": 1328,
        "10,001+_employees": 1280,
        "5,001_10,000_employees": 566
      },
      "reviews_by_category": [
        {
          "category": "Team Communication",
          "slug": "team-communication-software",
          "reviews": 3072
        },
        {
          "category": "Collaboration",
          "slug": "collaboration-software",
          "reviews": 2051
        }
      ],
      "pricing": {
        "currency": null,
        "currency_symbol": "$",
        "starting_price": 8.75,
        "starting_price_plan": null,
        "pricing_model": "Per User",
        "payment_frequency": "Per Month",
        "free_trial": true,
        "free_version": true,
        "credit_card_required": null,
        "pricing_visible": true,
        "description": null,
        "plans": [
          {
            "name": null,
            "starting_price": 8.75,
            "custom_price": null,
            "pricing_model": "Per User",
            "payment_frequency": "Per Month",
            "price_type": null,
            "is_default": true
          },
          {
            "name": null,
            "starting_price": 15,
            "custom_price": null,
            "pricing_model": "Per User",
            "payment_frequency": "Per Month",
            "price_type": null,
            "is_default": false
          }
        ]
      },
      "free_trial": true,
      "free_version": true,
      "deployment": [
        "Hosted Deployment (Cloud/SaaS/Web)"
      ],
      "support": [
        "Email/Help Desk",
        "FAQs/Forum",
        "Knowledge Base"
      ],
      "training": [
        "In Person",
        "Live Online",
        "Documentation"
      ],
      "category_features": [
        {
          "name": "Access Controls/Permissions",
          "type": "Common",
          "has_feature": true,
          "definition": "Define levels of authorization for access to specific files or systems"
        },
        {
          "name": "Alerts/Notifications",
          "type": "Optional",
          "has_feature": true,
          "definition": "Alerts or notifications of various types such as pop-up messages, sounds, banners, or badges"
        }
      ],
      "integrations": [
        {
          "product_id": "173614",
          "name": "Any.do",
          "slug": "Any-do"
        },
        {
          "product_id": "157070",
          "name": "Betterworks",
          "slug": "BetterWorks"
        }
      ],
      "alternatives": [
        {
          "name": "Connecteam",
          "product_id": "153140",
          "slug": "Connecteam"
        },
        {
          "name": "Microsoft Teams",
          "product_id": "168668",
          "slug": "Microsoft-Teams"
        }
      ],
      "shortlist_badges": [
        {
          "type": "shortlist",
          "category": "Remote Work",
          "year": 2025
        },
        {
          "type": "shortlist",
          "category": "Remote Work",
          "year": 2024
        }
      ],
      "screenshots": [
        {
          "url": "https://gdm-catalog-fmapi-prod.imgix.net/ProductScreenshot/bc31e260-4382-4e3e-904a-04d21906ba53.png",
          "caption": "Slack channels"
        },
        {
          "url": "https://gdm-catalog-fmapi-prod.imgix.net/ProductScreenshot/3a8ed0ac-0f53-4d05-a037-d090ecb8b07a.png",
          "caption": "Slack search tools"
        }
      ],
      "profile_updated_at": "2026-12-15 02:59:50",
      "published_pages": [
        "alternatives",
        "pricing",
        "reviews"
      ]
    }
  ],
  "popular_comparisons": [
    [
      {
        "name": "Slack",
        "product_id": "135003",
        "slug": "Slack"
      },
      {
        "name": "WhatsApp",
        "product_id": "180345",
        "slug": "WhatsApp"
      }
    ],
    [
      {
        "name": "Slack",
        "product_id": "135003",
        "slug": "Slack"
      },
      {
        "name": "Connecteam",
        "product_id": "153140",
        "slug": "Connecteam"
      }
    ],
    [
      {
        "name": "Slack",
        "product_id": "135003",
        "slug": "Slack"
      },
      {
        "name": "Telegram",
        "product_id": "180347",
        "slug": "Telegram"
      }
    ]
  ],
  "top_products_in_category": [
    {
      "product_id": "247901",
      "name": "Google Workspace",
      "slug": "Google-Workspace",
      "rating": 4.7,
      "review_count": 89640
    },
    {
      "product_id": "144037",
      "name": "Zoom Workplace",
      "slug": "Zoom-Video-Conferencing",
      "rating": 4.6,
      "review_count": 14699
    }
  ],
  "missing_product_ids": null
}
```
