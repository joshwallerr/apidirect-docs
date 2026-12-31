# Upwork Search Filters

Get the filter values that Upwork Job Search accepts. Returns categories and subcategories with their IDs, client locations and timezones, and the values for contract type, experience level, project length, workload, client hires and sort order.

## Endpoint

```
GET /v1/upwork/filters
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `category` | array | Array of Upwork job categories |
| `category[].category_id` | string | Category ID |
| `category[].name` | string | Category name |
| `category[].subcategories` | array | Array of the category's subcategories |
| `category[].subcategories[].subcategory_id` | string | Subcategory ID |
| `category[].subcategories[].name` | string | Subcategory name |
| `client_location` | array | Array of accepted client locations |
| `client_location[].name` | string | Location name, as passed in `client_location` |
| `client_location[].type` | string | Location type: `country`, `region` or `subregion` |
| `client_location[].region` | string | Region a country or subregion belongs to (e.g. `oceania`) |
| `client_timezone` | array | Accepted `client_timezone` values, as IANA names |
| `job_type` | array | Accepted `job_type` values |
| `experience_level` | array | Accepted `experience_level` values |
| `duration` | array | Accepted `duration` values |
| `workload` | array | Accepted `workload` values |
| `client_hires` | array | Accepted `client_hires` values |
| `sort_by` | array | Accepted `sort_by` values |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/upwork/filters" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/upwork/filters",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "category": [
    {
      "category_id": "531770282584862721",
      "name": "Accounting & Consulting",
      "subcategories": [
        {
          "subcategory_id": "531770282601639943",
          "name": "Accounting & Bookkeeping"
        },
        {
          "subcategory_id": "531770282601639945",
          "name": "Financial Planning"
        }
      ]
    },
    {
      "category_id": "531770282580668416",
      "name": "Admin Support",
      "subcategories": [
        {
          "subcategory_id": "531770282584862724",
          "name": "Data Entry & Transcription Services"
        },
        {
          "subcategory_id": "531770282584862726",
          "name": "Market Research & Product Reviews"
        }
      ]
    }
  ],
  "client_location": [
    {
      "name": "Australia and New Zealand",
      "type": "subregion",
      "region": "oceania"
    },
    {
      "name": "Caribbean",
      "type": "subregion",
      "region": "americas"
    }
  ],
  "client_timezone": [
    "Pacific/Midway",
    "Pacific/Honolulu",
    "America/Nome",
    "America/Los_Angeles",
    "America/Tijuana",
    "America/Phoenix",
    "America/Denver",
    "America/Regina",
    "America/Indiana/Knox",
    "America/Managua",
    "America/Mexico_City",
    "America/Chicago"
  ],
  "job_type": [
    "fixed",
    "hourly"
  ],
  "experience_level": [
    "entry",
    "expert",
    "intermediate"
  ],
  "duration": [
    "week",
    "month",
    "semester",
    "ongoing"
  ],
  "workload": [
    "part_time",
    "full_time"
  ],
  "client_hires": [
    "0",
    "1-9",
    "10_or_more"
  ],
  "sort_by": [
    "relevance",
    "newest"
  ]
}
```
