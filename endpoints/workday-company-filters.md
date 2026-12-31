# Workday Company Job Filters

Get the filters a company's Workday career site offers, with every value and the number of jobs that have it. Pass a keyword or filters to get the counts for a narrower set of jobs.

## Endpoint

```
GET /v1/workday/company/filters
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
| `company` | Yes | Career site URL, tenant and site ID (e.g. `nvidia/NVIDIAExternalCareerSite`), or the tenant alone for the company's first career site (e.g. `nvidia`) |
| `query` | No | Search keywords (e.g. `engineer`) |
| `location` | No | Locations as the career site names them, or part of a name (e.g. `Dublin`). Separate several with `\|` |
| `country` | No | Countries as ISO codes, names or Workday country IDs, comma-separated (e.g. `US,CA`) |
| `region` | No | States or regions as the career site names them (e.g. `New South Wales`). Separate several with `\|` |
| `category` | No | Job categories as the career site names them (e.g. `Software Engineering`). Separate several with `\|` |
| `time_type` | No | Time types as the career site names them (e.g. `Full time`). Separate several with `\|` |
| `job_type` | No | Job types as the career site names them (e.g. `Regular\|Intern`). Separate several with `\|` |
| `remote_type` | No | Remote types as the career site names them (e.g. `Remote`), matched against `workplace_type` in the results. Separate several with `\|` |
| `posted_within` | No | Posting ages as the career site names them (e.g. `1 Week`). Separate several with `\|` |
| `hiring_company` | No | Hiring companies as the career site names them (e.g. `Commonwealth Bank of Australia`). Separate several with `\|` |
| `language` | No | Language of the results, as a locale code (e.g. `de-DE`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `site` | object | The career site |
| `site.tenant` | string | Workday tenant, the company's ID on Workday (e.g. `nvidia`) |
| `site.data_center` | string | Workday data center the career site is on (e.g. `wd5`) |
| `site.host` | string | Hostname of the career site |
| `site.site_id` | string | Career site ID (e.g. `NVIDIAExternalCareerSite`) |
| `site.url` | string | Career site URL |
| `total` | integer | Number of matching jobs the career site reports, which stops at 2,000 |
| `total_estimate` | integer | Number of matching jobs, estimated from the career site's filter counts |
| `filters_available` | array | Company Jobs filter parameters the career site supports (e.g. `category`) |
| `facets` | array | The career site's filters with their values |
| `facets[].param` | string | Workday's own name for the filter (e.g. `timeType`) |
| `facets[].label` | string | Filter name shown on the career site (e.g. `Job Category`) |
| `facets[].group` | string | Workday's name for the group the filter is in (e.g. `locationMainGroup`) |
| `facets[].filter` | string | Company Jobs parameter that applies the filter (e.g. `country`) |
| `facets[].value_count` | integer | Number of values the filter has |
| `facets[].values` | array | Values of the filter |
| `facets[].values[].value_id` | string | Value ID |
| `facets[].values[].label` | string | Value name (e.g. `United States of America`) |
| `facets[].values[].count` | integer | Number of jobs with the value |
| `facets[].values[].is_selected` | boolean | Whether the value is applied in this request |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/workday/company/filters?company=salesforce" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/workday/company/filters",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "salesforce"}
)
print(response.json())
```

## Example Response

```json
{
  "site": {
    "tenant": "salesforce",
    "data_center": "wd12",
    "host": "salesforce.wd12.myworkdayjobs.com",
    "site_id": "External_Career_Site",
    "url": "https://salesforce.wd12.myworkdayjobs.com/External_Career_Site"
  },
  "total": 1128,
  "total_estimate": 1128,
  "filters_available": [
    "category",
    "country",
    "job_type",
    "location",
    "time_type"
  ],
  "facets": [
    {
      "param": "locations",
      "label": "Locations",
      "group": "locationMainGroup",
      "filter": "location",
      "value_count": 193,
      "values": [
        {
          "value_id": "1038e944b1101012453f52aa5ae90000",
          "label": "Alabama - Remote",
          "count": 4,
          "is_selected": false
        },
        {
          "value_id": "8ef61f627eb01012453af18f1a980000",
          "label": "Argentina - Buenos Aires",
          "count": 13,
          "is_selected": false
        }
      ]
    }
  ],
  "count": 5
}
```
