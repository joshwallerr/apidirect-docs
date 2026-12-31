# Zillow Listing Agent

Get the listing agent and brokerage of a Zillow property by URL or property ID (zpid). Returns their names and phone numbers, the agent's license number, the co-listing agent, the buyer's agent and the MLS name and listing ID.

## Endpoint

```
GET /v1/zillow/property/agent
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
| `url` | Yes | Zillow property URL or property ID (e.g. `29403239`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `listing_agent` | object | The agents and brokerages on the listing |
| `listing_agent.agent_name` | string | Name of the listing agent |
| `listing_agent.agent_phone_number` | string | Phone number of the listing agent |
| `listing_agent.agent_license_number` | string | License number of the listing agent |
| `listing_agent.broker_name` | string | Name of the listing brokerage |
| `listing_agent.broker_phone_number` | string | Phone number of the listing brokerage |
| `listing_agent.co_agent_name` | string | Name of the co-listing agent |
| `listing_agent.buyer_agent_name` | string | Name of the buyer's agent |
| `listing_agent.buyer_broker_name` | string | Name of the buyer's brokerage |
| `listing_agent.mls_id` | string | Listing ID in the MLS |
| `listing_agent.mls_name` | string | Name of the MLS (e.g. `Unlock MLS`) |
| `listing_agent.status` | string | Listing status in the MLS (e.g. `Active`) |
| `listing_agent.updated_at` | string | Date and time the listing was last updated (UTC) |
| `zpid` | string | Zillow property ID (zpid) |
| `property` | object | The property the agent lists |
| `property.street_address` | string | Street address |
| `property.city` | string | City |
| `property.state` | string | 2-letter state code |
| `property.price` | number | Price shown on Zillow in US dollars: the asking price, the monthly rent or, for a sold home, the sale price |
| `property.status` | string | Listing status (e.g. `FOR_SALE`, `FOR_RENT`, `RECENTLY_SOLD`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/property/agent?url=https%3A%2F%2Fwww.zillow.com%2Fhomedetails%2F4205-Avenue-B-Austin-TX-78751%2F29403239_zpid%2F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/property/agent",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.zillow.com/homedetails/4205-Avenue-B-Austin-TX-78751/29403239_zpid/"}
)
print(response.json())
```

## Example Response

```json
{
  "listing_agent": {
    "agent_name": "Sean Kantor",
    "agent_phone_number": "(512) 956-0929",
    "agent_license_number": null,
    "broker_name": "Wave Realty Group",
    "broker_phone_number": "(512) 956-0929",
    "co_agent_name": null,
    "buyer_agent_name": null,
    "buyer_broker_name": null,
    "mls_id": "4843457",
    "mls_name": "Unlock MLS",
    "status": "Active",
    "updated_at": "2026-12-17 02:00:14"
  },
  "zpid": "29403239",
  "property": {
    "street_address": "4205 Avenue B",
    "city": "Austin",
    "state": "TX",
    "price": 465000,
    "status": "FOR_SALE"
  }
}
```
