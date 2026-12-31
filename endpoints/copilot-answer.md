# Copilot Answer

Send a prompt to Microsoft Copilot and get its answer as text, with citations and the web pages used as sources. Returns each cited page's title, link, domain and favicon, plus a session token to continue the conversation. Supports chat, reasoning and smart modes, a country code and Markdown formatting.

## Endpoint

```
GET /v1/copilot/answer
```

**Price:** $0.015 per request
**Free tier:** 20 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.015 |
| 10,001 to 50,000 | $0.013 |
| 50,001 to 250,000 | $0.011 |
| 250,001 to 1,000,000 | $0.009 |
| Over 1,000,000 | $0.007 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `prompt` | Yes | Prompt to send to Copilot |
| `session_token` | No | Token from a previous response, to continue that conversation |
| `mode` | No | Copilot mode to use: chat (default), reasoning, smart |
| `markdown` | No | Set to true to format the answer as Markdown |
| `country` | No | Country to answer for, as a 2-letter code (default: us) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reply_text` | string | Text of the answer |
| `citations` | array | Array of web pages cited in the answer |
| `citations[].title` | string | Page title |
| `citations[].link` | string | Page URL |
| `citations[].source` | string | Domain of the site the page is on |
| `citations[].favicon` | string | Favicon URL of the site |
| `reference_links` | array | Array of web pages used as sources for the answer |
| `reference_links[].title` | string | Page title |
| `reference_links[].link` | string | Page URL |
| `reference_links[].is_cited` | boolean | Whether the answer cites the page |
| `session_token` | string | Token to pass with the next prompt to continue the conversation |
| `session_expires_at` | string | Date and time the conversation expires (UTC) |
| `is_session_ended` | boolean | Whether the conversation has ended |
| `is_user_message_offensive` | boolean | Whether the prompt was flagged as offensive |
| `messages_limit` | integer | Number of messages the conversation allows |
| `messages_remaining` | integer | Number of messages left in the conversation |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/copilot/answer?prompt=What%20are%20the%20best%20CRM%20tools%20for%20small%20startups%20in%202026%3F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/copilot/answer",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"prompt": "What are the best CRM tools for small startups in 2026?"}
)
print(response.json())
```

## Example Response

```json
{
  "reply_text": "The best CRM tools for small startups in 2026 are those that balance affordability, ease of use, and scalability. Based on the latest 2026 evaluations, top picks include HubSpot for its generous free plan, Pipedrive for visual pipeline management, Zoho CRM for value, and Attio for flexible, modern data modeling.\nBest Overall CRM Options for Small Startups (2026)\nHubSpot CRM — Best Free & Scalable Option\nWhy it stands out: Unlimited users and contacts on the free tier, strong marketing automation…",
  "citations": [
    {
      "title": "Best CRM for Startups 2026: Top 8 Picks for Small Teams",
      "link": "https://toolradar.com/guides/best-crm-for-startups",
      "source": "toolradar.com",
      "favicon": "https://services.bingapis.com/favicon?url=toolradar.com"
    },
    {
      "title": "Best CRM for Small Business in 2026: 10 CRMs Compared on Price and Free ...",
      "link": "https://www.spotsaas.com/blog/best-crm-software-2026-reviews-pricing-feature-comparison",
      "source": "spotsaas.com",
      "favicon": "https://services.bingapis.com/favicon?url=www.spotsaas.com"
    }
  ],
  "reference_links": [
    {
      "title": "Best CRM for Startups 2026: Top 8 Picks for Small Teams",
      "link": "https://toolradar.com/guides/best-crm-for-startups",
      "is_cited": true
    },
    {
      "title": "Best CRM for Small Business in 2026: 10 CRMs Compared on Price and Free ...",
      "link": "https://www.spotsaas.com/blog/best-crm-software-2026-reviews-pricing-feature-comparison",
      "is_cited": true
    }
  ],
  "session_token": "ZjEyNWE4NzktZGYw…",
  "session_expires_at": "2027-01-29 01:45:21",
  "is_session_ended": false,
  "is_user_message_offensive": false,
  "messages_limit": 10,
  "messages_remaining": 10
}
```
