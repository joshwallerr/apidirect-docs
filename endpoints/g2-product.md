# G2 Product Details

Get a G2 product profile by slug or URL. Returns the rating, review count, rating distribution, seller, categories, pricing plans, top pros and cons, alternatives, comparisons, integrations and FAQs.

## Endpoint

```
GET /v1/g2/product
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
| `product` | Yes | Product slug (e.g. `slack`) or G2 product URL |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `product` | object | The product |
| `product.product_id` | integer | G2 product ID |
| `product.product_uuid` | string | Product UUID |
| `product.slug` | string | Product slug |
| `product.name` | string | Product name |
| `product.url` | string | Product page URL |
| `product.logo` | string | Logo URL |
| `product.description` | string | Product description |
| `product.rating` | number | Average star rating, out of 5 |
| `product.review_count` | integer | Number of reviews |
| `product.rating_distribution_pct` | object | Percentage of reviews at each star rating |
| `product.rating_distribution_pct.5` | integer | Percentage of 5-star reviews |
| `product.rating_distribution_pct.4` | integer | Percentage of 4-star reviews |
| `product.rating_distribution_pct.3` | integer | Percentage of 3-star reviews |
| `product.rating_distribution_pct.2` | integer | Percentage of 2-star reviews |
| `product.rating_distribution_pct.1` | integer | Percentage of 1-star reviews |
| `product.seller` | object | The product's seller |
| `product.seller.name` | string | Seller name |
| `product.seller.slug` | string | Seller slug |
| `product.seller.url` | string | Seller page URL |
| `product.categories` | array | Categories the product is in |
| `product.categories[].slug` | string | Category slug |
| `product.categories[].name` | string | Category name |
| `product.categories[].url` | string | Category page URL |
| `product.categories_listed` | array | Names of the categories the product is listed in |
| `product.breadcrumbs` | array | Breadcrumb trail of the product page |
| `product.breadcrumbs[].name` | string | Breadcrumb label |
| `product.breadcrumbs[].url` | string | Breadcrumb URL |
| `product.solution_type` | string | Solution type (e.g. `All-in-One`) |
| `product.operating_system` | string | Supported operating systems (e.g. `Any`) |
| `product.languages` | array | Supported languages |
| `product.profile_updated_date` | string | Date the profile was last updated, as displayed (e.g. `November 4, 2026`) |
| `product.featured_customers` | array | Names of featured customers |
| `product.used_by` | string | Customer line as displayed (e.g. `Used by Accenture and 2 others`) |
| `product.discussions_community` | string | Name of the product's discussion community |
| `product.overview_by` | string | Name of the person credited with the product overview |
| `product.product_information` | object | Product information as listed on the profile |
| `product.product_information.seller` | string | Seller name |
| `product.product_information.discussions` | string | Name of the product's discussion community |
| `product.product_information.languages_supported` | string | Supported languages, comma-separated |
| `product.product_information.solution_type` | string | Solution type (e.g. `All-in-One`) |
| `product.product_information.overview_by` | string | Name of the person credited with the product overview |
| `product.pricing_plans` | array | Pricing plans shown on the profile |
| `product.pricing_plans[].name` | string | Plan name |
| `product.pricing_plans[].price` | string | Price as displayed |
| `product.pricing_plans[].unit` | string | Pricing unit (e.g. `Flat Rate Per Month`) |
| `product.deal` | string | Text of the product's G2 Deal offer |
| `product.top_pros` | array | Most mentioned pros in reviews |
| `product.top_cons` | array | Most mentioned cons in reviews |
| `product.features_preview` | array | Features previewed on the profile |
| `product.integration_count` | integer | Number of integrations |
| `product.integrations_sample` | array | First integrations listed |
| `product.integrations_sample[].slug` | string | Product slug |
| `product.integrations_sample[].name` | string | Product name |
| `product.integrations_sample[].url` | string | Product page URL |
| `product.sub_offerings` | array | Sub-offerings listed under the product (e.g. `Slack AI`) |
| `product.sub_offerings[].slug` | string | Sub-offering slug |
| `product.sub_offerings[].name` | string | Sub-offering name |
| `product.sub_offerings[].url` | string | Sub-offering page URL |
| `product.sub_offerings[].description` | string | Sub-offering description |
| `product.top_alternatives` | array | Top alternatives to the product |
| `product.top_alternatives[].slug` | string | Product slug |
| `product.top_alternatives[].name` | string | Product name |
| `product.top_alternatives[].rating` | number | Average star rating, out of 5 |
| `product.top_alternatives[].review_count` | integer | Number of reviews |
| `product.comparisons` | array | Products it is compared with on G2 |
| `product.comparisons[].slug` | string | Product slug |
| `product.comparisons[].name` | string | Product name |
| `product.comparisons[].rating` | number | Average star rating, out of 5 |
| `product.comparisons[].review_count` | integer | Number of reviews |
| `product.comparisons[].url` | string | URL of the comparison page |
| `product.faq` | array | Frequently asked questions with answers |
| `product.faq[].question` | string | Question |
| `product.faq[].answer` | string | Answer |
| `product.discussions` | array | Discussions about the product |
| `product.discussions[].title` | string | Discussion title |
| `product.discussions[].discussion_id` | integer | Discussion ID |
| `product.discussions[].url` | string | Discussion URL |
| `product.discussions[].comment_count` | integer | Number of comments |
| `product.discussions[].date` | string | Date posted (YYYY-MM-DD) |
| `product.discussions[].position` | integer | Position in the list |
| `product.discussions[].author_name` | string | Author's display name |
| `product.discussions[].last_activity` | string | Last activity as displayed (e.g. `Last activity 11 days ago`) |
| `product.discussions[].upvote_count` | integer | Number of upvotes |
| `product.discussions_count` | integer | Total number of discussions about the product |
| `product.discussions_url` | string | URL of the product's discussions page |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/product?product=slack" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/product",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"product": "slack"}
)
print(response.json())
```

## Example Response

```json
{
  "product": {
    "product_id": 3437,
    "product_uuid": "bdac866e-7e0a-490c-b679-c43570cce3ce",
    "slug": "slack",
    "name": "Slack",
    "url": "https://www.g2.com/products/slack/reviews",
    "logo": null,
    "description": "Slack brings all your communication together in one place. It’s real-time messaging, archiving and search for modern teams.",
    "rating": 4.5,
    "review_count": 40898,
    "rating_distribution_pct": null,
    "seller": null,
    "categories": [
      {
        "slug": "business-instant-messaging",
        "name": "Business Instant Messaging",
        "url": "https://www.g2.com/categories/business-instant-messaging"
      },
      {
        "slug": "workflow-management",
        "name": "Workflow Management",
        "url": "https://www.g2.com/categories/workflow-management"
      }
    ],
    "categories_listed": [
      "Enterprise AI Assistants",
      "Project Collaboration",
      "Work Management"
    ],
    "breadcrumbs": [
      {
        "name": "Home",
        "url": "https://www.g2.com/"
      },
      {
        "name": "Project, Portfolio & Program Management Software",
        "url": "https://www.g2.com/categories/project-portfolio-program-management"
      }
    ],
    "solution_type": null,
    "operating_system": "Any",
    "languages": [],
    "profile_updated_date": null,
    "featured_customers": [],
    "used_by": null,
    "discussions_community": "Slack Discussions",
    "overview_by": null,
    "product_information": null,
    "pricing_plans": [
      {
        "name": "Free",
        "price": "$0.00",
        "unit": "Flat Rate Per Month"
      },
      {
        "name": "Standard",
        "price": "$6.67 per active user, per month (billed annually)",
        "unit": null
      }
    ],
    "deal": "Claim offer by clicking “Get 25% OFF” CTA and completing the checkout flow!",
    "top_pros": [],
    "top_cons": [],
    "features_preview": [],
    "integration_count": 487,
    "integrations_sample": [
      {
        "slug": "15five",
        "name": "15Five",
        "url": "https://www.g2.com/products/15five/reviews"
      },
      {
        "slug": "3cx",
        "name": "3CX",
        "url": "https://www.g2.com/products/3cx/reviews"
      }
    ],
    "sub_offerings": [],
    "top_alternatives": [
      {
        "slug": "clickup",
        "name": "ClickUp",
        "rating": 4.6,
        "review_count": 16352
      },
      {
        "slug": "monday-com",
        "name": "Monday AI Work Platform",
        "rating": 4.7,
        "review_count": 18053
      }
    ],
    "comparisons": [
      {
        "slug": "microsoft-viva-engage",
        "name": "Viva Engage",
        "rating": 3.6,
        "review_count": 1440,
        "url": "https://www.g2.com/compare/microsoft-viva-engage-vs-slack"
      },
      {
        "slug": "microsoft-teams",
        "name": "Microsoft Teams",
        "rating": 4.4,
        "review_count": 19569,
        "url": "https://www.g2.com/compare/microsoft-teams-vs-slack"
      }
    ],
    "faq": [
      {
        "question": "Is Slack free, or does it offer a free trial?",
        "answer": "Yes. According to G2 data, Slack offers a free plan with limited features. Users can upgrade to paid plans for additional capabilities. Visit the seller's official pricing page to compare plan options and features."
      },
      {
        "question": "Who is Slack pricing best suited for?",
        "answer": "Based on G2 reviewer demographics and sentiment, Slack's pricing structure suits a broad range of users but maps most clearly to specific segments. The free tier is well-suited for small startups and early-stage teams needing basic communication without budget commitment. Slack's Standard plan at $6.67 per user per month is most praised by small to mid-market businesses in technology, marketing, and consulting, where integrations and message history are critical. G2 reviews of Slack's higher tie…"
      }
    ],
    "discussions": [
      {
        "title": "Is Slack a good tool?",
        "discussion_id": 1196797,
        "url": "https://www.g2.com/discussions/is-slack-a-good-tool",
        "comment_count": 22,
        "date": "2023-05-24",
        "position": 1,
        "author_name": "G2 Community",
        "last_activity": null,
        "upvote_count": 26
      },
      {
        "title": "What is Slack used for?",
        "discussion_id": 1246771,
        "url": "https://www.g2.com/discussions/what-is-slack-used-for",
        "comment_count": 23,
        "date": "2023-11-08",
        "position": 2,
        "author_name": "G2 Community",
        "last_activity": null,
        "upvote_count": 7
      }
    ],
    "discussions_count": 167,
    "discussions_url": "https://www.g2.com/products/slack/discuss"
  }
}
```
