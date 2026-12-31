# Zillow Agent Search

Search Zillow real estate agents by city, ZIP code, neighborhood or county. Returns each agent's name, brokerage, rating, review count, Top Agent badge and profile URL. Filters by name, language, specialty and price range.

## Endpoint

```
GET /v1/zillow/agents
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
| `location` | Yes | City, ZIP code, neighborhood or county (e.g. `Austin, TX`) |
| `page` | No | Page number, 1-25 (default: 1). Each page returns up to 15 results |
| `language` | No | Languages the agent speaks, in lowercase and comma-separated (e.g. `spanish,mandarin`) |
| `specialty` | No | Agent specialties to include, comma-separated: first_time_home_buyers, investment_properties, rentals, military_or_veterans, luxury_homes, new_construction, property_management, senior_communities, relocation, foreclosure, lot_or_land, vacation_short_term_rentals |
| `min_price` | No | Lower end of the agent's price range, in US dollars |
| `max_price` | No | Upper end of the agent's price range, in US dollars |
| `is_top_agent` | No | Set to true to return only agents with Zillow's Top Agent badge |
| `name` | No | Agent name to look for in the location |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `agents` | array | Array of matching agents |
| `agents[].name` | string | Name of the agent or team |
| `agents[].business_name` | string | Name of the agent's brokerage |
| `agents[].agent_id` | string | Zillow agent ID |
| `agents[].url` | string | Profile page URL |
| `agents[].is_top_agent` | boolean | Whether the agent has Zillow's Top Agent badge |
| `agents[].rating` | number | Average rating out of 5 |
| `agents[].review_count` | integer | Number of reviews |
| `agents[].tags` | array | Tags on the agent |
| `agents[].tags[].type` | string | Tag type (e.g. `WARNING`) |
| `agents[].tags[].text` | string | Tag text (e.g. `TEAM`) |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/agents?location=Austin%2C%20TX" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/agents",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"location": "Austin, TX"}
)
print(response.json())
```

## Example Response

```json
{
  "agents": [
    {
      "name": "Lindsay Neuren",
      "business_name": "Compass RE",
      "agent_id": "X1-ZUw4ks8wbcrabt_4n5nw",
      "url": "https://www.zillow.com/profile/speedandneurengroup",
      "is_top_agent": true,
      "rating": 5,
      "review_count": 833,
      "tags": [
        {
          "type": "WARNING",
          "text": "TEAM"
        }
      ]
    },
    {
      "name": "Ascend Group",
      "business_name": "Ascend Group with LPT",
      "agent_id": "X1-ZUzel9s5nv7oy1_9wsfn",
      "url": "https://www.zillow.com/profile/Thomas%20Brown5",
      "is_top_agent": true,
      "rating": 5,
      "review_count": 1236,
      "tags": [
        {
          "type": "WARNING",
          "text": "TEAM"
        }
      ]
    }
  ],
  "page": 1,
  "count": 15
}
```
