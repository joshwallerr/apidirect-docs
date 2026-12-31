# Airbnb Listing Calendar

Get the availability calendar of an Airbnb listing by URL or listing ID, for up to 12 months. Returns each day's availability, minimum and maximum stay, and whether a stay can start or end on it.

## Endpoint

```
GET /v1/airbnb/listing/calendar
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
| `url` | Yes | Airbnb listing URL or listing ID (e.g. `29587529`) |
| `months` | No | Number of months to return, starting with the current month, 1-12 (default: 12) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `months` | array | Array of calendar months |
| `months[].month` | integer | Month number, 1 to 12 |
| `months[].year` | integer | Year |
| `months[].days` | array | Array of days in the month |
| `months[].days[].date` | string | Calendar date |
| `months[].days[].is_available` | boolean | Whether the night is neither booked nor blocked |
| `months[].days[].max_nights` | integer | Longest stay allowed, in nights |
| `months[].days[].min_nights` | integer | Shortest stay allowed, in nights |
| `months[].days[].is_available_for_checkin` | boolean | Whether a stay can start on the date |
| `months[].days[].is_available_for_checkout` | boolean | Whether a stay can end on the date |
| `months[].days[].is_bookable` | boolean | Whether the night can be part of a booking |
| `months[].stay_rules` | array | Check-in and check-out rules by date |
| `months[].stay_rules[].is_closed_to_arrival` | boolean | Whether check-in is closed on the dates |
| `months[].stay_rules[].is_closed_to_departure` | boolean | Whether check-out is closed on the dates |
| `months[].stay_rules[].start_date` | string | First date the rule covers |
| `months[].stay_rules[].end_date` | string | Last date the rule covers |
| `day_count` | integer | Number of days returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/airbnb/listing/calendar?url=29587529" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/airbnb/listing/calendar",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "29587529"}
)
print(response.json())
```

## Example Response

```json
{
  "months": [
    {
      "month": 4,
      "year": 2027,
      "days": [
        {
          "date": "2027-04-01",
          "is_available": true,
          "max_nights": 1125,
          "min_nights": 4,
          "is_available_for_checkin": true,
          "is_available_for_checkout": true,
          "is_bookable": true
        },
        {
          "date": "2027-04-02",
          "is_available": true,
          "max_nights": 1125,
          "min_nights": 4,
          "is_available_for_checkin": true,
          "is_available_for_checkout": true,
          "is_bookable": true
        }
      ],
      "stay_rules": [
        {
          "is_closed_to_arrival": false,
          "is_closed_to_departure": false,
          "start_date": "2027-04-01",
          "end_date": "2027-04-01"
        },
        {
          "is_closed_to_arrival": false,
          "is_closed_to_departure": false,
          "start_date": "2027-04-02",
          "end_date": "2027-04-02"
        }
      ]
    }
  ],
  "day_count": 365
}
```
