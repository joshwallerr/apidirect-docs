# Crunchbase IPO Search

Search Crunchbase IPOs by stock exchange and date. Returns each IPO's stock symbol, exchange code, rank and a summary with the company, date and amount raised.

## Endpoint

```
GET /v1/crunchbase/ipos
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `stock_exchange` | No | Stock exchange code in lower case (e.g. nasdaq, nse, hkg) |
| `went_public_after` | No | Went public on or after this date (YYYY-MM-DD) |
| `went_public_before` | No | Went public on or before this date (YYYY-MM-DD) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 15 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `ipos` | array | Array of matching IPOs |
| `ipos[].type` | string | `ipo` |
| `ipos[].name` | string | Stock symbol |
| `ipos[].permalink` | string | Crunchbase permalink |
| `ipos[].uuid` | string | Crunchbase UUID |
| `ipos[].url` | string | Crunchbase page URL |
| `ipos[].image_url` | string | Image URL |
| `ipos[].short_description` | string | Summary of the IPO (company, date and amount raised) |
| `ipos[].stock_exchange_symbol` | string | Code of the stock exchange (e.g. `nse`, `nasdaq`) |
| `ipos[].stock_symbol` | string | Stock symbol |
| `ipos[].rank_ipo` | integer | Rank among IPOs (1 is top) |
| `total` | integer | Total number of matching results |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/ipos" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/ipos",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "ipos": [
    {
      "type": "ipo",
      "name": "INCRDFIN",
      "permalink": "incred-ipo--c83a9164",
      "uuid": "c83a9164-cdc4-40fd-aa53-49f07535ddcb",
      "url": "https://www.crunchbase.com/ipo/incred-ipo--c83a9164",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/t8m6qzehszxwxougb910",
      "short_description": "InCred went public on 2026-12-16 and raised $162385255. InCred was valued at $1029687764",
      "stock_exchange_symbol": "nse",
      "stock_symbol": "INCRDFIN",
      "rank_ipo": 1
    },
    {
      "type": "ipo",
      "name": "NGS",
      "permalink": "nord-gas-solutions-ipo--d2282ad5",
      "uuid": "d2282ad5-de91-4bce-90c3-a788663fbaa1",
      "url": "https://www.crunchbase.com/ipo/nord-gas-solutions-ipo--d2282ad5",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/52f5ee803b3f4901a436295ce27733f4",
      "short_description": "Nord Gas Solutions went public on 2026-12-09 and raised $47402913. Nord Gas Solutions was valued at $217944429",
      "stock_exchange_symbol": "ose",
      "stock_symbol": "NGS",
      "rank_ipo": 2
    }
  ],
  "total": 57988,
  "has_next_page": true,
  "pages": 1,
  "count": 15
}
```
