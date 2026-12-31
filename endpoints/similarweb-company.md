# Similarweb Company Details

Get a company's Similarweb profile by domain or URL. Returns name, type, contact details, headquarters, employee and revenue ranges, stock tickers, monthly visits, competing companies, news, technologies and a benchmark for its category.

## Endpoint

```
GET /v1/similarweb/company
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
| `domain` | Yes | Website domain or URL (e.g. `shopify.com`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `company` | object | The company |
| `company.domain` | string | Website domain |
| `company.url` | string | Similarweb page URL |
| `company.name` | string | Company name |
| `company.type` | string | Company type (e.g. `Public`) |
| `company.category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `company.logo` | string | Logo URL |
| `company.snapshot_date` | string | First day of the month the data covers |
| `company.description` | string | Company description |
| `company.email` | string | Contact email address |
| `company.phone_number` | string | Contact phone number |
| `company.year_founded` | integer | Year the company was founded |
| `company.headquarters_country` | string | 2-letter code of the headquarters country |
| `company.headquarters_state_code` | integer | Numeric code of the headquarters state (e.g. `8406` for California) |
| `company.headquarters_city` | string | Headquarters city |
| `company.employees_min` | integer | Lower end of the employee range |
| `company.employees_max` | integer | Upper end of the employee range |
| `company.revenue_min` | integer | Lower end of the annual revenue range |
| `company.revenue_max` | integer | Upper end of the annual revenue range |
| `company.revenue_currency` | string | Currency code of the revenue figures |
| `company.revenue_by_year` | array | Revenue range by year |
| `company.revenue_by_year[].year` | integer | Year |
| `company.revenue_by_year[].revenue_min` | integer | Lower end of the revenue range for the year |
| `company.stock_tickers` | array | Stock listings of the company |
| `company.stock_tickers[].symbol` | string | Ticker symbol |
| `company.stock_tickers[].exchange` | string | Stock exchange name |
| `company.stock_tickers[].exchange_code` | string | Stock exchange code (e.g. `NYSE`) |
| `company.stock_tickers[].country` | string | Country of the exchange (e.g. `USA`) |
| `company.subsidiaries` | array | Domains of the company and its subsidiaries |
| `company.monthly_visits` | array | Visits and engagement by month |
| `company.monthly_visits[].month` | string | Month (YYYY-MM) |
| `company.monthly_visits[].visits` | integer | Estimated visits in the month |
| `company.monthly_visits[].average_visit_duration_seconds` | integer | Average visit duration in seconds |
| `company.monthly_visits[].pages_per_visit` | number | Average number of pages viewed per visit |
| `company.competitors` | array | Competing companies |
| `company.competitors[].name` | string | Company name |
| `company.competitors[].domain` | string | Website domain |
| `company.competitors[].parent_domain` | string | Domain of the parent company |
| `company.competitors[].category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `company.competitors[].visits` | integer | Estimated monthly visits |
| `company.competitors[].employees_min` | integer | Lower end of the employee range |
| `company.competitors[].employees_max` | integer | Upper end of the employee range |
| `company.competitors[].revenue_min` | integer | Lower end of the annual revenue range |
| `company.competitors[].revenue_max` | integer | Upper end of the annual revenue range |
| `company.competitors[].headquarters_country` | string | 2-letter code of the headquarters country |
| `company.competitors[].headquarters_city` | string | Headquarters city |
| `company.news` | array | News articles about the company |
| `company.news[].date` | string | Date of the article |
| `company.news[].title` | string | Article title |
| `company.news[].description` | string | Article summary |
| `company.news[].url` | string | Article URL |
| `company.technologies` | object | Technologies the company's website uses |
| `company.technologies.technology_count` | integer | Number of technologies the website uses |
| `company.technologies.category_count` | integer | Number of technology categories the website uses |
| `company.technologies.categories` | array | Technologies by category |
| `company.technologies.categories[].category_id` | string | Technology category ID (e.g. `advertising`) |
| `company.technologies.categories[].top_technology` | string | Main technology in the category (e.g. `Google Analytics`) |
| `company.technologies.categories[].technology_count` | integer | Number of technologies the website uses in the category |
| `company.category_benchmark` | object | Traffic figures for the company's category |
| `company.category_benchmark.category_visits` | integer | Estimated visits to websites in the category |
| `company.category_benchmark.category_pages_per_visit` | number | Average number of pages viewed per visit in the category |
| `company.category_benchmark.top_companies` | array | Companies in the category with the most visits |
| `company.category_benchmark.top_companies[].domain` | string | Website domain |
| `company.category_benchmark.top_companies[].visits` | integer | Estimated monthly visits |
| `company.category_benchmark.top_companies[].favicon` | string | Favicon URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/company?domain=nike.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/company",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "nike.com"}
)
print(response.json())
```

## Example Response

```json
{
  "company": {
    "domain": "nike.com",
    "url": "https://www.similarweb.com/company/nike.com/",
    "name": "Nike",
    "type": "Public",
    "category_id": "lifestyle/fashion_and_apparel",
    "logo": "https://static-us-east-1.similarcdn.com/si/company_data/merged_v2/firmographics_logos/9f81e1f697f77fd03bcbf3484f135f1d20b72b088e90155d21b1d26508bc4586.jpg",
    "snapshot_date": "2026-11-01",
    "description": "Nike, Inc. is an American athletic footwear and apparel corporation headquartered near Beaverton, Oregon, United States. It is the world's largest supplier of athletic shoes and apparel and a major manufacturer of sports equipment, with revenue in excess of US$46 billion in its fiscal year 2022.",
    "email": "consumercare.india@nike.com",
    "phone_number": "(503) 671-6453",
    "year_founded": 1964,
    "headquarters_country": "US",
    "headquarters_state_code": 84041,
    "headquarters_city": "Beaverton",
    "employees_min": 10001,
    "employees_max": null,
    "revenue_min": 1000000000,
    "revenue_max": null,
    "revenue_currency": "USD",
    "revenue_by_year": [
      {
        "year": 2026,
        "revenue_min": 1000000000
      }
    ],
    "stock_tickers": [
      {
        "symbol": "NKE",
        "exchange": "New York Stock Exchange",
        "exchange_code": "NYSE",
        "country": "USA"
      }
    ],
    "subsidiaries": [
      "nike.com"
    ],
    "monthly_visits": [
      {
        "month": "2026-09",
        "visits": 132636699,
        "average_visit_duration_seconds": 92,
        "pages_per_visit": 3.250254
      },
      {
        "month": "2026-10",
        "visits": 135698581,
        "average_visit_duration_seconds": 99,
        "pages_per_visit": 3.205049
      }
    ],
    "competitors": [
      {
        "name": "StockX",
        "domain": "stockx.com",
        "parent_domain": "stockx.com",
        "category_id": "lifestyle/fashion_and_apparel",
        "visits": 29347422,
        "employees_min": 1001,
        "employees_max": 5000,
        "revenue_min": 1000000000,
        "revenue_max": null,
        "headquarters_country": "US",
        "headquarters_city": "Detroit"
      },
      {
        "name": "Goat",
        "domain": "goat.com",
        "parent_domain": "goat.com",
        "category_id": "lifestyle/fashion_and_apparel",
        "visits": 11591658,
        "employees_min": 1001,
        "employees_max": 5000,
        "revenue_min": 200000000,
        "revenue_max": 500000000,
        "headquarters_country": "US",
        "headquarters_city": "Los Angeles"
      }
    ],
    "news": [
      {
        "date": "2026-12-22",
        "title": "Nike Inc releases retro editions of Durant's earlier signature sneakers",
        "description": "Nike has already regularly released retro editions of Durant's earlier signature sneakers: The KD 6 is currently in rotation.",
        "url": "https://sports.yahoo.com/sports-business/article/kevin-durants-axing-signals-end-of-nike-era-that-was-already-over-025555577.html"
      },
      {
        "date": "2026-12-24",
        "title": "Futures Basketball League competes with Nike Inc in youth basketball",
        "description": "Earlier this week, Bloomberg reported that Nike had held talks over the past two weeks about potentially dropping James as a lifetime endorser if he retained his investment in the Futures Basketball League - a competitor to Nike's Elite Youth Basketball League.",
        "url": "https://www.forbes.com/sites/siladityaray/2026/12/24/lebron-james-gives-up-stake-in-rival-basketball-league-to-keep-lifetime-nike-deal"
      }
    ],
    "technologies": {
      "technology_count": 131,
      "category_count": 20,
      "categories": [
        {
          "category_id": "payment_and_currencies",
          "top_technology": "Cart Functionality",
          "technology_count": 34
        },
        {
          "category_id": "advertising",
          "top_technology": "Google Adsense",
          "technology_count": 30
        }
      ]
    },
    "category_benchmark": {
      "category_visits": 4309195588,
      "category_pages_per_visit": 6.991659,
      "top_companies": [
        {
          "domain": "shein.com",
          "visits": 281244169,
          "favicon": "https://site-images.similarcdn.com/image?url=shein.com&t=2&s=0&h=ecbcb2231129b025f05b5e745e5933090e0485eba3f0bccfa89960e81ef03819"
        },
        {
          "domain": "macys.com",
          "visits": 167506227,
          "favicon": "https://site-images.similarcdn.com/image?url=macys.com&t=2&s=0&h=2c680f4947000605fad59a8938af61779f64b7b61cc5fab77056675e80fd0178"
        }
      ]
    }
  }
}
```
