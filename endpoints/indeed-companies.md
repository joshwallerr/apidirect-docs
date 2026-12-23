# Indeed Company Search

Search Indeed companies by name or keyword, in a location if given. Returns each company's name, slug, sectors, logo, rating, review count and description, with the URLs of its profile and its salaries, reviews and jobs pages.

## Endpoint

```
GET /v1/indeed/companies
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
| `query` | Yes | Name or keyword to find companies by |
| `country` | No | Two-letter code of the Indeed country site, such as uk, de or ca (default: us) |
| `location` | No | City or region to search near |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `companies` | array | Array of matching companies |
| `companies[].name` | string | Company name |
| `companies[].company_slug` | string | Indeed company slug (e.g. `Microsoft`) |
| `companies[].company_url` | string | Company's Indeed profile URL |
| `companies[].jobs_url` | string | URL of the company's jobs page |
| `companies[].reviews_url` | string | URL of the company's reviews page |
| `companies[].salaries_url` | string | URL of the company's salaries page |
| `companies[].rating` | number | Overall company rating out of 5 |
| `companies[].review_count` | integer | Number of company reviews |
| `companies[].sectors` | array | Industry sectors |
| `companies[].logo_url` | string | Company logo URL |
| `companies[].description` | string | Company description |
| `query` | string | Echo of the search query |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/indeed/companies?query=software" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/indeed/companies",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "software"}
)
print(response.json())
```

## Example Response

```json
{
  "companies": [
    {
      "name": "HealthEdge Software, Inc.",
      "company_slug": "Healthedge-Software,-Inc.",
      "company_url": "https://www.indeed.com/cmp/Healthedge-Software,-Inc.",
      "jobs_url": "https://www.indeed.com/cmp/Healthedge-Software,-Inc./jobs",
      "reviews_url": "https://www.indeed.com/cmp/Healthedge-Software,-Inc./reviews",
      "salaries_url": "https://www.indeed.com/cmp/Healthedge-Software,-Inc./salaries",
      "rating": 3.6,
      "review_count": 39,
      "sectors": [
        "Healthcare"
      ],
      "logo_url": "https://d2q79iu7y748jz.cloudfront.net/s/_squarelogo/64x64/549517ab8ef217cbb9ea6f3689200fe3",
      "description": "Our solutions enable a vision of digitally transforming the healthcare payer industry, resulting in lower administrative costs and improved patient outcomes and quality."
    },
    {
      "name": "Millennium Software Incorporated",
      "company_slug": "Millennium-Software-Incorporated",
      "company_url": "https://www.indeed.com/cmp/Millennium-Software-Incorporated",
      "jobs_url": "https://www.indeed.com/cmp/Millennium-Software-Incorporated/jobs",
      "reviews_url": "https://www.indeed.com/cmp/Millennium-Software-Incorporated/reviews",
      "salaries_url": "https://www.indeed.com/cmp/Millennium-Software-Incorporated/salaries",
      "rating": 4.5,
      "review_count": 52,
      "sectors": [
        "Information Technology"
      ],
      "logo_url": "https://d2q79iu7y748jz.cloudfront.net/s/_squarelogo/64x64/60babd127c9502b55decbae6ec34045e",
      "description": "IT & Engineering staffing Nationwide."
    }
  ],
  "query": "software",
  "count": 50
}
```
