# Airbnb Listing Host

Get the host of an Airbnb listing by listing URL or listing ID. Returns name, Superhost and verified status, rating, review count, time hosting, response rate and time, languages, profile text and co-hosts.

## Endpoint

```
GET /v1/airbnb/listing/host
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
| `url` | Yes | Airbnb listing URL or listing ID (e.g. `29587529`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `host` | object | The listing's host |
| `host.name` | string | Host's display name |
| `host.is_superhost` | boolean | Whether the host is a Superhost |
| `host.is_verified` | boolean | Whether the host is verified |
| `host.rating` | number | Host's average rating out of 5 |
| `host.review_count` | integer | Number of reviews the host has received |
| `host.years_hosting` | integer | Time hosting, in full years |
| `host.highlights` | array | Facts from the host's profile (e.g. `Born in the 80s`) |
| `host.months_hosting` | integer | Time hosting, in months |
| `host.response_rate` | string | Host's response rate as displayed (e.g. `100%`) |
| `host.response_time` | string | How quickly the host responds, as displayed (e.g. `Responds within an hour`) |
| `host.about` | string | Text the host wrote about themselves |
| `host.cohosts` | array | Array of co-hosts |
| `host.cohosts[].name` | string | Co-host's display name |
| `host.cohosts[].is_superhost` | boolean | Whether the co-host is a Superhost |
| `host.cohosts[].host_id` | string | Co-host ID |
| `host.cohosts[].profile_pic_url` | string | Co-host's profile photo URL |
| `host.host_id` | string | Host ID |
| `host.profile_pic_url` | string | Host's profile photo URL |
| `host.languages` | array | Languages the host speaks |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/airbnb/listing/host?url=29587529" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/airbnb/listing/host",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "29587529"}
)
print(response.json())
```

## Example Response

```json
{
  "host": {
    "name": "Alexandra - DomuSoul",
    "is_superhost": true,
    "is_verified": true,
    "rating": 4.78,
    "review_count": 9617,
    "years_hosting": 10,
    "highlights": [
      "Born in the 80s",
      "My work: tourism",
      "Business"
    ],
    "months_hosting": 129,
    "response_rate": "100%",
    "response_time": "Responds within an hour",
    "about": "DomuSoul was born from a home and a passion for hosting.\nWhat started with a single apartment has grown into a large team dedicated to creating special stays.\nWe believe that a home can be much more than just a place to sleep.\nThat's why we take care of every detail of our apartments and share with our guests the knowledge and discoveries that make each place special.\nAt DomuSoul, we don't just want to welcome guests. We want to take care of your experience in Portugal.",
    "cohosts": [
      {
        "name": "Equipa Alexandra",
        "is_superhost": false,
        "host_id": "1528317936922465780",
        "profile_pic_url": "https://a0.muscache.com/im/pictures/user/User/original/2ef16dcd-8b01-436e-9d2d-f14a82b23613.jpeg?aki_policy=profile_x_medium"
      }
    ],
    "host_id": "65122532",
    "profile_pic_url": "https://a0.muscache.com/im/pictures/user/User/original/54ba173c-c725-4a49-9bc5-873ec1b26b13.jpeg",
    "languages": null
  }
}
```
