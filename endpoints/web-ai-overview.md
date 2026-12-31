# Google AI Overview

Get the AI Overview Google shows for a search. Returns the overview as headings, paragraphs and lists in reading order, with the pages it cites. Set the country, language and city to search from.

## Endpoint

```
GET /v1/web/ai-overview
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
| `query` | Yes | Question or keyword to search for |
| `country` | No | Country to search in, as a 2-letter code (default: us) |
| `language` | No | Language of the results, as a 2-letter code (default: en) |
| `location` | No | City to search in, as `City,Region,Country` (e.g. `London,England,United Kingdom`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `text_parts` | array | Parts of the AI Overview, in reading order |
| `text_parts[].type` | string | Kind of part (e.g. `heading`, `paragraph`, `list`) |
| `text_parts[].text` | string | Text of the heading or paragraph |
| `text_parts[].sources_text` | string | Sources displayed after the text (e.g. `Wikipedia +2`) |
| `text_parts[].highlighted_text` | string | Part of the text that Google highlights |
| `text_parts[].list` | array | Items of the list |
| `text_parts[].list[].title` | string | Label at the start of the item (e.g. `Heating mode:`) |
| `text_parts[].list[].text` | string | Text of the item |
| `text_parts[].list[].sources_text` | string | Sources displayed after the item (e.g. `Mayo Clinic +2`) |
| `text_parts[].list[].sub_items` | array | Items nested under the list item |
| `text_parts[].list[].sub_items[].title` | string | Title of the nested item |
| `text_parts[].list[].sub_items[].text` | string | Text of the nested item |
| `text_parts[].list[].sub_items[].sources_text` | string | Sources displayed after the nested item |
| `text_parts[].is_ordered` | boolean | Whether the list is numbered |
| `reference_links` | array | Pages the AI Overview cites |
| `reference_links[].title` | string | Title of the cited page |
| `reference_links[].link` | string | URL of the cited page |
| `reference_links[].snippet` | string | Text excerpt from the cited page |
| `reference_links[].source` | string | Name or domain of the cited website (e.g. `carrier.com`) |
| `reference_links[].date` | string | Date shown for the cited page (e.g. `Oct 5, 2019`) |
| `has_ai_overview` | boolean | Whether the search returned an AI Overview |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/web/ai-overview?query=how%20does%20a%20heat%20pump%20work" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/web/ai-overview",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "how does a heat pump work"}
)
print(response.json())
```

## Example Response

```json
{
  "text_parts": [
    {
      "type": "list",
      "text": null,
      "sources_text": null,
      "highlighted_text": null,
      "list": [
        {
          "title": "Evaporation (Absorb heat):",
          "text": "Liquid refrigerant at low pressure passes through an evaporator coil where it boils and absorbs heat from the air, ground, or water—even when the outside temperature feels cold.",
          "sources_text": "Carrier +1",
          "sub_items": []
        },
        {
          "title": "Compression (Boost temperature):",
          "text": "The compressor squeezes the low-pressure vapor into a high-pressure, hot gas, raising its temperature above the target space so heat can flow out.",
          "sources_text": "YouTube·This Old House +2",
          "sub_items": []
        }
      ],
      "is_ordered": true
    }
  ],
  "reference_links": [
    {
      "title": null,
      "link": "https://www.youtube.com/watch?v=H-RVfKlM5Ko",
      "snippet": null,
      "source": "youtube.com",
      "date": null
    },
    {
      "title": null,
      "link": "https://www.carrier.com/residential/en/ca/products/heat-pumps/what-is-a-heat-pump-how-does-it-work/",
      "snippet": null,
      "source": "carrier.com",
      "date": null
    }
  ],
  "has_ai_overview": true
}
```
