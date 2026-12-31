# ChatGPT Answer

Send a prompt to ChatGPT and get its answer as text, with citations and the web pages used as sources. Returns each page's title, link, publication date and site name, and each citation's position in the answer. Supports web search, a search or study mode, and Markdown formatting.

## Endpoint

```
GET /v1/chatgpt/answer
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
| `prompt` | Yes | Prompt to send to ChatGPT |
| `web_search` | No | Set to true to have ChatGPT search the web for the answer |
| `mode` | No | ChatGPT mode to use instead of a plain answer: `search` to search the web or `study` for study mode |
| `markdown` | No | Set to false for an answer without Markdown formatting (default: true) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reply_text` | string | Text of the answer |
| `citations` | array | Array of citations, each marking a place in the answer |
| `citations[].links` | array | Array of web pages the citation points to |
| `citations[].links[].title` | string | Page title |
| `citations[].links[].link` | string | Page URL |
| `citations[].links[].date` | string | Date and time the page was published (UTC) |
| `citations[].links[].source` | string | Name of the site the page is on |
| `citations[].start_index` | integer | Character position in `reply_text` where the citation starts |
| `citations[].end_index` | integer | Character position in `reply_text` where the citation ends |
| `reference_links` | array | Array of web pages used as sources for the answer |
| `reference_links[].title` | string | Page title |
| `reference_links[].link` | string | Page URL |
| `reference_links[].date` | string | Date and time the page was published (UTC) |
| `reference_links[].source` | string | Name of the site the page is on |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/chatgpt/answer?prompt=What%20are%20the%20best%20CRM%20tools%20for%20small%20startups%3F&web_search=true" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/chatgpt/answer",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"prompt": "What are the best CRM tools for small startups?", "web_search": "true"}
)
print(response.json())
```

## Example Response

```json
{
  "reply_text": "The best CRM for a small startup depends on whether you're focused on finding customers, managing sales, building relationships, or automating marketing.\n\nFor most early-stage startups, I'd shortlist HubSpot, Attio, Zoho CRM, Pipedrive, and Freshsales. They offer a good balance of affordability, usability, and room to grow.\n\n## Top 7 CRM tools for small startups\n\n1. HubSpot CRM\n\nBest overall\n\n- Free plan available (up to 2 users).\n- Contact management, deal tracking, email integration.\n- Marketi…",
  "citations": [
    {
      "links": [
        {
          "title": "Best Free CRMs for Startups in 2026 (Compared)",
          "link": "https://emergent.sh/learn/best-free-crms-for-startups?utm_source=chatgpt.com",
          "date": "2026-10-14 00:00:00",
          "source": "emergent.sh"
        },
        {
          "title": "Best CRMs for small business in 2026",
          "link": "https://attio.com/f/best-crm-for-small-business?utm_source=chatgpt.com",
          "date": "2026-07-01 00:00:00",
          "source": "Attio"
        }
      ],
      "start_index": 2762,
      "end_index": 2762
    },
    {
      "links": [
        {
          "title": "How to choose a CRM for a small business",
          "link": "https://www.techradar.com/pro/how-to-choose-a-crm-for-a-small-business?utm_source=chatgpt.com",
          "date": "2026-05-29 19:58:38",
          "source": "TechRadar"
        },
        {
          "title": "9 Best CRMs for Startups in 2026",
          "link": "https://emergent.sh/learn/best-crms-for-startups?utm_source=chatgpt.com",
          "date": "2026-10-13 00:00:00",
          "source": "emergent.sh"
        }
      ],
      "start_index": 3848,
      "end_index": 3848
    }
  ],
  "reference_links": [
    {
      "title": "Best Free CRMs for Startups in 2026 (Compared)",
      "link": "https://emergent.sh/learn/best-free-crms-for-startups?utm_source=chatgpt.com",
      "date": "2026-10-14 00:00:00",
      "source": "emergent.sh"
    },
    {
      "title": "Best CRMs for small business in 2026",
      "link": "https://attio.com/f/best-crm-for-small-business?utm_source=chatgpt.com",
      "date": "2026-07-01 00:00:00",
      "source": "Attio"
    }
  ]
}
```
