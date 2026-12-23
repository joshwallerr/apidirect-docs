# Capterra Category Products

List the software products in a Capterra category. Returns each product's vendor, ratings, star counts, recent review counts, reviews by business size, pricing, rated features and sponsored placement, filtered by pricing, business size, deployment, industry, company size, features or keyword.

## Endpoint

```
GET /v1/capterra/category/products
```

**Price:** $0.005 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `category` | Yes | Category slug (e.g. project-management-software), category URL or category name |
| `page` | No | Page number (default: 1) |
| `sort_by` | No | Order of the products: sponsored (default), highest_rated, most_reviews, alphabetical |
| `pricing_options` | No | Pricing options, comma-separated (e.g. free_trial,free_version) |
| `users` | No | Business sizes the product serves, comma-separated (e.g. small_business,midsize) |
| `deployment` | No | Deployment types, comma-separated (e.g. cloud,on_premise_windows) |
| `industry` | No | Industries of the products' reviewers in snake case, comma-separated (e.g. accounting,construction) |
| `company_size` | No | Company sizes of the products' reviewers, comma-separated (e.g. 2-10,11-50) |
| `features` | No | Feature IDs from category_features, comma-separated |
| `query` | No | Words to find in the category's products |
| `country` | No | Visitor country the listing is shown for: us (default), de |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `category` | object | The category |
| `category.name` | string | Category name |
| `category.slug` | string | URL slug |
| `category.uuid` | string | Category UUID |
| `category.description` | string | Category description |
| `products` | array | Array of products in the category |
| `products[].product_id` | string | Capterra product ID |
| `products[].uuid` | string | Capterra product UUID |
| `products[].name` | string | Product name |
| `products[].slug` | string | URL slug |
| `products[].url` | string | Capterra page URL |
| `products[].logo` | string | Logo URL |
| `products[].short_description` | string | Short description |
| `products[].vendor` | string | Vendor name |
| `products[].rating` | number | Average rating, out of 5 |
| `products[].rating_exact` | number | Average rating, unrounded |
| `products[].review_count` | integer | Number of reviews |
| `products[].ease_of_use` | number | Average ease-of-use rating, out of 5 |
| `products[].customer_service` | number | Average customer service rating, out of 5 |
| `products[].features_rating` | number | Average features rating, out of 5 |
| `products[].value_for_money` | number | Average value-for-money rating, out of 5 |
| `products[].likelihood_to_recommend` | number | Likelihood-to-recommend score, 0 to 1 |
| `products[].star_counts` | object | Number of reviews at each star rating |
| `products[].star_counts.1` | integer | Number of 1-star reviews |
| `products[].star_counts.2` | integer | Number of 2-star reviews |
| `products[].star_counts.3` | integer | Number of 3-star reviews |
| `products[].star_counts.4` | integer | Number of 4-star reviews |
| `products[].star_counts.5` | integer | Number of 5-star reviews |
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
| `products[].is_sponsored` | boolean | Whether it is a sponsored listing |
| `products[].sponsored_bid_spot` | integer | Sponsored placement slot, for sponsored listings |
| `products[].published_pages` | array | Pages the product has on Capterra (e.g. `alternatives`, `pricing`, `reviews`) |
| `products[].long_description` | string | Full description |
| `products[].reviews_past_12_months` | integer | Number of reviews in the past 12 months |
| `products[].reviews_past_6_months` | integer | Number of reviews in the past 6 months |
| `products[].reviews_small_business` | object | Reviews from small businesses |
| `products[].reviews_small_business.count` | integer | Number of reviews |
| `products[].reviews_small_business.star_counts` | object | Number of reviews at each star rating |
| `products[].reviews_small_business.star_counts.5` | integer | Number of 5-star reviews |
| `products[].reviews_small_business.star_counts.4` | integer | Number of 4-star reviews |
| `products[].reviews_small_business.star_counts.3` | integer | Number of 3-star reviews |
| `products[].reviews_small_business.star_counts.2` | integer | Number of 2-star reviews |
| `products[].reviews_small_business.star_counts.1` | integer | Number of 1-star reviews |
| `products[].reviews_midsize_business` | object | Reviews from midsize businesses |
| `products[].reviews_midsize_business.count` | integer | Number of reviews |
| `products[].reviews_midsize_business.star_counts` | object | Number of reviews at each star rating |
| `products[].reviews_midsize_business.star_counts.5` | integer | Number of 5-star reviews |
| `products[].reviews_midsize_business.star_counts.4` | integer | Number of 4-star reviews |
| `products[].reviews_midsize_business.star_counts.3` | integer | Number of 3-star reviews |
| `products[].reviews_midsize_business.star_counts.2` | integer | Number of 2-star reviews |
| `products[].reviews_enterprise` | object | Reviews from enterprises |
| `products[].reviews_enterprise.count` | integer | Number of reviews |
| `products[].reviews_enterprise.star_counts` | object | Number of reviews at each star rating |
| `products[].reviews_enterprise.star_counts.5` | integer | Number of 5-star reviews |
| `products[].reviews_enterprise.star_counts.4` | integer | Number of 4-star reviews |
| `products[].reviews_enterprise.star_counts.3` | integer | Number of 3-star reviews |
| `products[].reviews_enterprise.star_counts.2` | integer | Number of 2-star reviews |
| `products[].reviews_enterprise.star_counts.1` | integer | Number of 1-star reviews |
| `products[].features` | array | Rated features |
| `products[].features[].name` | string | Feature name |
| `products[].features[].rating` | number | Average rating, out of 5 |
| `products[].features[].rating_count` | integer | Number of reviewers who rated the feature |
| `products[].features[].importance_votes` | integer | Number of reviewers who rate the feature important |
| `products[].features[].critical_votes` | integer | Number of reviewers who rate the feature critical |
| `products[].position` | integer | Position on the page |
| `products[].reviews_midsize_business.star_counts.1` | integer | Number of 1-star reviews |
| `category_features` | array | Features buyers look for in the category |
| `category_features[].id` | string | Feature ID, for the `features` filter |
| `category_features[].name` | string | Feature name |
| `category_features[].definition` | string | Feature definition |
| `category_features[].importance_votes` | integer | Number of reviewers who rate the feature important |
| `category_features[].critical_votes` | integer | Number of reviewers who rate the feature critical |
| `category_features[].url` | string | Capterra page URL |
| `related_categories` | array | Related categories |
| `related_categories[].name` | string | Category name |
| `related_categories[].slug` | string | URL slug |
| `related_categories[].url` | string | Capterra page URL |
| `total` | integer | Number of products matching the filters |
| `visitor_country` | string | Visitor country the listing is shown for (e.g. `US`) |
| `total_pages` | integer | Total number of pages |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Echo of the search query |
| `sort_by` | string | Echo of the sort order |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/capterra/category/products?category=project-management-software" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/capterra/category/products",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"category": "project-management-software"}
)
print(response.json())
```

## Example Response

```json
{
  "category": {
    "name": "Project Management",
    "slug": "project-management-software",
    "uuid": "54bd250a-384e-43a6-8842-a04fbe5323b8",
    "description": "Project Management software automates task assignment, resource allocation and milestone tracking for all phases of a project."
  },
  "products": [
    {
      "product_id": "76113",
      "uuid": "dd850fc3-3264-45b5-bd6e-a6d200b7915e",
      "name": "Wrike",
      "slug": "Wrike",
      "url": "https://www.capterra.com/p/76113/Wrike/",
      "logo": "https://gdm-catalog-fmapi-prod.imgix.net/ProductLogo/b4158bfc-a55c-4d3a-baf8-b0316f604753.png",
      "short_description": "Wrike is the AI-powered work delivery platform for project management allowing you to plan, execute, and deliver projects on time.",
      "vendor": "Wrike",
      "rating": 4.4,
      "rating_exact": 4.371879106438896,
      "review_count": 3044,
      "ease_of_use": 4.2,
      "customer_service": 4.3,
      "features_rating": 4.3,
      "value_for_money": 4.2,
      "likelihood_to_recommend": 0.7375973463058472,
      "star_counts": {
        "1": 37,
        "2": 58,
        "3": 225,
        "4": 1120,
        "5": 1604
      },
      "pricing": {
        "currency": null,
        "currency_symbol": null,
        "starting_price": null,
        "starting_price_plan": null,
        "pricing_model": null,
        "payment_frequency": null,
        "free_trial": true,
        "free_version": true,
        "credit_card_required": null,
        "pricing_visible": null,
        "description": null
      },
      "is_sponsored": true,
      "sponsored_bid_spot": 3,
      "published_pages": [
        "alternatives",
        "pricing",
        "reviews"
      ],
      "long_description": "Wrike is the trusted work delivery platform where AI optimizes project management and extends what people can accomplish. By centralizing all projects in one governed, context-rich environment, Wrike helps organizations streamline collaboration, project planning, and task execution while maintaining the control and accountability that successful projects demand. Key features include AI Agents to build plans and assess risk, Wrike Copilot, workflow automations, customizable dashboards, Gantt char…",
      "reviews_past_12_months": 189,
      "reviews_past_6_months": 34,
      "reviews_small_business": {
        "count": 1481,
        "star_counts": {
          "5": 788,
          "4": 525,
          "3": 121,
          "2": 28,
          "1": 19
        }
      },
      "reviews_midsize_business": {
        "count": 471,
        "star_counts": {
          "5": 274,
          "4": 163,
          "3": 29,
          "2": 4,
          "1": 1
        }
      },
      "reviews_enterprise": {
        "count": 533,
        "star_counts": {
          "5": 283,
          "4": 207,
          "3": 32,
          "2": 9,
          "1": 2
        }
      },
      "features": [
        {
          "name": "Access Controls/Permissions",
          "rating": 4.24,
          "rating_count": 55,
          "importance_votes": 40,
          "critical_votes": 16
        },
        {
          "name": "Calendar Management",
          "rating": 4.46,
          "rating_count": 163,
          "importance_votes": 143,
          "critical_votes": 66
        }
      ],
      "position": 3
    }
  ],
  "category_features": [
    {
      "id": "12cc6bf7-4736-4dfe-bbf9-4d93ec5d227d",
      "name": "Access Controls/Permissions",
      "definition": "Define levels of authorization for access to specific files or systems",
      "importance_votes": 2083,
      "critical_votes": 886,
      "url": "https://www.capterra.com/project-management-software/features/access-controls-permissions/"
    },
    {
      "id": "2c3ab594-fc03-47d0-85af-ba2a74b42bb9",
      "name": "AI Copilot",
      "definition": "A virtual assistant that uses AI to pursue goals and complete tasks on behalf of users",
      "importance_votes": 55,
      "critical_votes": 7,
      "url": "https://www.capterra.com/project-management-software/features/ai-copilot/"
    }
  ],
  "related_categories": [
    {
      "name": "Project Portfolio Management",
      "slug": "project-portfolio-management-software",
      "url": "https://www.capterra.com/project-portfolio-management-software/"
    },
    {
      "name": "Requirements Management",
      "slug": "requirements-management-software",
      "url": "https://www.capterra.com/requirements-management-software/"
    }
  ],
  "total": 1432,
  "visitor_country": "US",
  "total_pages": 29,
  "has_next_page": true,
  "query": null,
  "sort_by": "sponsored",
  "page": 1,
  "count": 50
}
```
