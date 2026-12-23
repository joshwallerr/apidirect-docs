# G2 Seller Details

Get a G2 seller profile by slug or URL. Returns the rating, review count, rating distribution, website, phone number, headquarters, founding year, ownership and featured products, plus a page of the seller's products.

## Endpoint

```
GET /v1/g2/seller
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
| `seller` | Yes | Seller slug (e.g. `atlassian`) or G2 seller URL |
| `page` | No | Page number (default: 1). Each page returns up to 9 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `seller` | object | The seller |
| `seller.seller_id` | integer | G2 seller ID |
| `seller.slug` | string | Seller slug |
| `seller.name` | string | Seller name |
| `seller.url` | string | Seller page URL |
| `seller.description` | string | Seller description |
| `seller.website` | string | Website |
| `seller.phone_number` | string | Phone number |
| `seller.hq_location` | string | Headquarters location |
| `seller.founded_year` | string | Year founded |
| `seller.ownership` | string | Ownership, such as a stock ticker (e.g. `NASDAQ:TEAM`) |
| `seller.social_links` | array | Social profile URLs |
| `seller.rating` | number | Average star rating, out of 5 |
| `seller.review_count` | integer | Number of reviews |
| `seller.rating_distribution_pct` | object | Percentage of reviews at each star rating |
| `seller.rating_distribution_pct.5` | integer | Percentage of 5-star reviews |
| `seller.rating_distribution_pct.4` | integer | Percentage of 4-star reviews |
| `seller.rating_distribution_pct.3` | integer | Percentage of 3-star reviews |
| `seller.rating_distribution_pct.2` | integer | Percentage of 2-star reviews |
| `seller.rating_distribution_pct.1` | integer | Percentage of 1-star reviews |
| `seller.product_count` | integer | Number of the seller's products |
| `seller.category_count` | integer | Number of categories the seller's products are in |
| `seller.number_one_category_count` | integer | Number of categories where the seller ranks first |
| `seller.is_grid_leader` | boolean | Whether the seller is a Leader on a G2 Grid |
| `seller.serving_customers_since` | integer | Year the seller began serving customers |
| `seller.featured_products` | array | Featured products |
| `seller.featured_products[].product_id` | integer | G2 product ID |
| `seller.featured_products[].product_uuid` | string | Product UUID |
| `seller.featured_products[].slug` | string | Product slug |
| `seller.featured_products[].name` | string | Product name |
| `seller.featured_products[].url` | string | Product page URL |
| `seller.featured_products[].product_type` | string | Listing type (e.g. `Software`) |
| `seller.featured_products[].description` | string | Product description |
| `seller.featured_products[].image` | string | Product image URL |
| `seller.featured_products[].review_count` | integer | Number of reviews |
| `products` | array | Array of the seller's products |
| `products[].product_id` | integer | G2 product ID |
| `products[].product_uuid` | string | Product UUID |
| `products[].slug` | string | Product slug |
| `products[].name` | string | Product name |
| `products[].url` | string | Product page URL |
| `products[].product_type` | string | Listing type (e.g. `Software`) |
| `products[].description` | string | Product description |
| `products[].image` | string | Product image URL |
| `products[].review_count` | integer | Number of reviews |
| `total_pages` | integer | Total number of pages available |
| `has_next_page` | boolean | Whether more results are available |
| `page_size` | integer | Number of results per page |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/seller?seller=atlassian" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/seller",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"seller": "atlassian"}
)
print(response.json())
```

## Example Response

```json
{
  "seller": {
    "seller_id": 245,
    "slug": "atlassian",
    "name": "Atlassian",
    "url": "https://www.g2.com/sellers/atlassian",
    "description": "Atlassian unleashes the potential of every team. Our software development, service management, and work management software helps teams organize, discuss, and complete shared work. The majority of the Fortune 500 and over 300,000 companies of all sizes worldwide - including NASA, BMW, Kiva, Deutsche Bank and Dropbox - rely on our solutions to help their teams work better together and deliver quality results on time. Learn more about our products, including Jira, Confluence, and Jira Service Management, at https://atlassian.com.",
    "website": "www.atlassian.com",
    "phone_number": "+61 2 9262 1443",
    "hq_location": "Sydney and San Francisco",
    "founded_year": "2002",
    "ownership": "NASDAQ:TEAM",
    "social_links": [
      "https://www.linkedin.com/company/atlassian"
    ],
    "rating": 4.4,
    "review_count": 32481,
    "rating_distribution_pct": {
      "5": 63,
      "4": 29,
      "3": 5,
      "2": 1,
      "1": 0
    },
    "product_count": 33,
    "category_count": 71,
    "number_one_category_count": 27,
    "is_grid_leader": true,
    "serving_customers_since": 2002,
    "featured_products": [
      {
        "product_id": 280,
        "product_uuid": "59bcc74b-074d-454b-9ac6-da8fcc5ae94f",
        "slug": "confluence",
        "name": "Confluence",
        "url": "https://www.g2.com/products/confluence/reviews",
        "product_type": "Software",
        "description": "Give your team one place to share, find, and collaborate on information they need to get work done.",
        "image": "https://images.g2crowd.com/uploads/product/image/large_detail/large_detail_2a9a43b2d4b9db5bdb0ced67c5e23b61/confluence.png",
        "review_count": 4400
      },
      {
        "product_id": 350,
        "product_uuid": "d1d51865-10ea-4774-b6b0-aa06b8fd1fed",
        "slug": "trello",
        "name": "Trello",
        "url": "https://www.g2.com/products/trello/reviews",
        "product_type": "Software",
        "description": "Trello is a collaboration tool that organizes your projects into cards and boards. In one glance, Trello tells you what's being worked on, who's working on it, and where something is in process.",
        "image": "https://images.g2crowd.com/uploads/product/image/large_detail/large_detail_c55904f2545b06e10ef6d1967138c93f/trello.png",
        "review_count": 14088
      }
    ]
  },
  "products": [
    {
      "product_id": 350,
      "product_uuid": "d1d51865-10ea-4774-b6b0-aa06b8fd1fed",
      "slug": "trello",
      "name": "Trello",
      "url": "https://www.g2.com/products/trello/reviews",
      "product_type": "Software",
      "description": "Trello is a collaboration tool that organizes your projects into cards and boards. In one glance, Trello tells you what's being worked on, who's working on it, and where something is in process.",
      "image": "https://images.g2crowd.com/uploads/product/image/large_detail/large_detail_c55904f2545b06e10ef6d1967138c93f/trello.png",
      "review_count": 14088
    },
    {
      "product_id": 650,
      "product_uuid": "12481c66-bc10-47c6-8880-e3736ff7fdf7",
      "slug": "jira",
      "name": "Jira",
      "url": "https://www.g2.com/products/jira/reviews",
      "product_type": "Software",
      "description": "Jira is an issue and project tracker for teams building great software. Track bugs and tasks, link issues to related code, agile planning, and monitor activity.",
      "image": "https://images.g2crowd.com/uploads/medal/image/1000635/3389da8a89dda9d16eb106172294eb60.svg",
      "review_count": 8143
    }
  ],
  "total_pages": 4,
  "has_next_page": true,
  "page_size": 9,
  "page": 1,
  "count": 9
}
```
