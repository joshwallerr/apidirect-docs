# Naukri Search Filters

Get the fixed filter values of Naukri's job search. Returns the options for salary, work mode, posted by, company type, stipend and internship duration, each with the value to pass and its name.

## Endpoint

```
GET /v1/naukri/filters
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
| `salary` | array | Annual salary bands, in INR lakhs |
| `salary[].value` | string | Value to pass in `salary` |
| `salary[].label` | string | Name of the band (e.g. `0-3 Lakhs`) |
| `work_mode` | array | Work modes |
| `work_mode[].value` | string | Value to pass in `work_mode` |
| `work_mode[].label` | string | Name of the work mode (e.g. `Work from office`) |
| `posted_by` | array | Who can post a job |
| `posted_by[].value` | string | Value to pass in `posted_by` |
| `posted_by[].label` | string | Name of the option (e.g. `Company Jobs`) |
| `company_type` | array | Company types |
| `company_type[].value` | string | Value to pass in `company_type` |
| `company_type[].label` | string | Name of the company type (e.g. `Foreign MNC`) |
| `stipend` | array | Monthly internship stipend bands, in INR |
| `stipend[].value` | string | Value to pass in `stipend` |
| `stipend[].label` | string | Name of the band (e.g. `10k-20k`) |
| `internship_duration` | array | Internship durations |
| `internship_duration[].value` | string | Value to pass in `internship_duration` |
| `internship_duration[].label` | string | Name of the duration (e.g. `1 Month`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/naukri/filters" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/naukri/filters",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "salary": [
    {
      "value": "0-3",
      "label": "0-3 Lakhs"
    },
    {
      "value": "3-6",
      "label": "3-6 Lakhs"
    }
  ],
  "work_mode": [
    {
      "value": "office",
      "label": "Work from office"
    },
    {
      "value": "hybrid",
      "label": "Hybrid"
    }
  ],
  "posted_by": [
    {
      "value": "company",
      "label": "Company Jobs"
    },
    {
      "value": "consultant",
      "label": "Consultant Jobs"
    }
  ],
  "company_type": [
    {
      "value": "foreign_mnc",
      "label": "Foreign MNC"
    },
    {
      "value": "corporate",
      "label": "Corporate"
    }
  ],
  "stipend": [
    {
      "value": "unpaid",
      "label": "Unpaid"
    },
    {
      "value": "0-10k",
      "label": "0-10k"
    }
  ],
  "internship_duration": [
    {
      "value": "1",
      "label": "1 Month"
    },
    {
      "value": "2",
      "label": "2 Months"
    }
  ]
}
```
