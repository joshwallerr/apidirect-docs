# Gemini Answer

Send a prompt to Google Gemini and get its answer as text, with the web pages used as sources. Returns each page's title, link, snippet, site name and favicon, plus a session token to continue the conversation. Supports Markdown formatting.

## Endpoint

```
GET /v1/gemini/answer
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
| `prompt` | Yes | Prompt to send to Gemini |
| `session_token` | No | Token from a previous response, to continue that conversation |
| `markdown` | No | Set to false for an answer without Markdown formatting (default: true) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reply_text` | string | Text of the answer |
| `reference_links` | array | Array of web pages used as sources for the answer |
| `reference_links[].title` | string | Page title |
| `reference_links[].link` | string | Page URL |
| `reference_links[].snippet` | string | Excerpt from the page |
| `reference_links[].source` | string | Name of the site the page is on |
| `reference_links[].favicon` | string | Favicon URL of the site |
| `session_token` | string | Token to pass with the next prompt to continue the conversation |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/gemini/answer?prompt=What%20are%20the%20best%20CRM%20tools%20for%20small%20startups%20in%202026%3F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/gemini/answer",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"prompt": "What are the best CRM tools for small startups in 2026?"}
)
print(response.json())
```

## Example Response

```json
{
  "reply_text": "The best CRM for a small startup in 2026 depends on your **sales motion** (founder-led, rep-driven, outbound, or product-led) and **headcount growth**, because a seat price that looks cheap for two founders can jump sharply at 10–15 reps.\n\n### Top Startup CRMs by Use Case\n\n| CRM | Best For | Entry / Free Tier (Annual Billing) | Watch-Out |\n| :--- | :--- | :--- | :--- |\n| **Attio** | Flexible data models, custom objects, API/product-led workflows | Free up to 3 seats; Plus from ~$35–$40/user/mo |…",
  "reference_links": [
    {
      "title": "Best CRM for Startups 2026: 7 Picks by Real Cost - Fastlancer",
      "link": "https://www.fastlancer.org/en/fastlancer-blog/best-crm-startups/",
      "snippet": "Founder-led sales through the first customers, with the upgrade path read before the third hire. Free tools for up to 2 users. Jump to HubSpot. * Pipedrive. You...",
      "source": "Fastlancer",
      "favicon": "https://encrypted-tbn2.gstatic.com/favicon-tbn?q=tbn%3AANd9GcTVDr71YkiLmDXiy1ITgmT-M6XmH9FY8aaUULYaoOvHBNCLXLZXvKXMtPsIXIlR46W9Nn3dcdSf3KH3YkIw-8jX4ptmOel5gc30qJ4gWA"
    },
    {
      "title": "10 Best CRM Tools for Small Businesses in 2026 - Helpmonks",
      "link": "https://helpmonks.com/blog/best-crm-tools-small-businesses-2026/",
      "snippet": "Freshsales (part of the Freshworks suite) combines CRM with built-in phone and email. Its AI assistant, Freddy AI, helps score leads and surface insights so you...",
      "source": "Helpmonks",
      "favicon": "https://encrypted-tbn3.gstatic.com/favicon-tbn?q=tbn%3AANd9GcTmNRwBjseDjK3Q3OzrMVkDvP_9o_YX4ieYZCspDED-bD6mXcSJ93m8p4tv_m2_5t615swb7Uay7T2HFs9N9mEF1ETTczjcBa8"
    }
  ],
  "session_token": "353261773ad12e64…"
}
```
