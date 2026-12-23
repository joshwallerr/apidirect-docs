# Crunchbase IPO Details

Get a Crunchbase IPO by permalink, UUID or URL. Returns the stock symbol and exchange, shares sold and outstanding, listing type, a summary of the listing and news.

## Endpoint

```
GET /v1/crunchbase/ipo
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
| `ipo` | Yes | IPO permalink, UUID or Crunchbase URL |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `name` | string | Stock symbol |
| `permalink` | string | Crunchbase permalink |
| `uuid` | string | Crunchbase UUID |
| `url` | string | Crunchbase page URL |
| `image_url` | string | Image URL |
| `short_description` | string | Summary of the IPO (company, date and amount raised) |
| `stock_exchange_symbol` | string | Code of the stock exchange (e.g. `nasdaq`, `nse`) |
| `stock_symbol` | string | Stock symbol |
| `rank_ipo` | integer | Rank among IPOs (1 is top) |
| `title` | string | Title of the profile page |
| `shares_outstanding` | integer | Shares outstanding |
| `stock_link` | object | Stock quote link |
| `stock_link.label` | string | Exchange and stock symbol (e.g. `NASDAQ:ABNB`) |
| `stock_link.url` | string | Stock quote page URL |
| `listing_type` | string | Listing type (e.g. `ipo`) |
| `shares_sold` | integer | Shares sold in the IPO |
| `lists` | object | First items of each list on the profile |
| `lists.news_and_activity` | object | News and activity |
| `lists.news_and_activity.count` | integer | Total number of news and activity items |
| `lists.news_and_activity.items` | array | Latest news and activity items |
| `lists.news_and_activity.items[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_and_activity.items[].name` | string | Headline of the article, or name of the record |
| `lists.news_and_activity.items[].uuid` | string | Crunchbase UUID |
| `lists.news_and_activity.items[].activity_entities` | array | Records the item is about |
| `lists.news_and_activity.items[].activity_entities[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_and_activity.items[].activity_entities[].name` | string | Name of the linked record |
| `lists.news_and_activity.items[].activity_entities[].permalink` | string | Crunchbase permalink |
| `lists.news_and_activity.items[].activity_entities[].uuid` | string | Crunchbase UUID |
| `lists.news_and_activity.items[].activity_entities[].url` | string | Crunchbase page URL |
| `lists.news_and_activity.items[].activity_entities[].image_url` | string | Image URL |
| `lists.news_and_activity.items[].activity_properties` | object | Details of the item |
| `lists.news_and_activity.items[].activity_properties.author_name` | string | Author's name |
| `lists.news_and_activity.items[].activity_properties.url` | string | Article URL |
| `lists.news_and_activity.items[].activity_properties.title` | string | Article headline |
| `lists.news_and_activity.items[].activity_properties.publisher` | string | Publisher |
| `lists.news_and_activity.items[].activity_date` | string | Date of the item (YYYY-MM-DD) |
| `lists.news_and_activity.items[].activity_properties.thumbnail` | string | Thumbnail image URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/ipo?ipo=sichuan-xinhehua-traditional-chinese-medicine-pieces-co-ipo--753e6a23" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/ipo",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"ipo": "sichuan-xinhehua-traditional-chinese-medicine-pieces-co-ipo--753e6a23"}
)
print(response.json())
```

## Example Response

```json
{
  "facet_ids": [
    "rank"
  ],
  "type": "ipo",
  "name": "2206",
  "permalink": "sichuan-xinhehua-traditional-chinese-medicine-pieces-co-ipo--753e6a23",
  "uuid": "753e6a23-6e44-4517-8e2a-ab35adbf2c83",
  "url": "https://www.crunchbase.com/ipo/sichuan-xinhehua-traditional-chinese-medicine-pieces-co-ipo--753e6a23",
  "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/4a822f58cf4d4722ab584718ee910beb",
  "short_description": "Sichuan Xinhehua Traditional Chinese Medicine Pieces Co. went public on 2026-11-11 and raised $33395493. Sichuan Xinhehua Traditional Chinese Medicine Pieces Co. was valued at $333953606",
  "stock_exchange_symbol": "hkg",
  "stock_symbol": "2206",
  "rank_ipo": 47,
  "title": "Sichuan Xinhehua Traditional Chinese Medicine Pieces Co. went public on 2026-11-11 - HKG:2206",
  "shares_outstanding": 65172741,
  "stock_link": {
    "label": "HKG:2206",
    "url": "https://www.google.com/finance?q=HKG%3A2206"
  },
  "listing_type": "ipo",
  "shares_sold": 6517300,
  "lists": {
    "news_and_activity": {
      "count": 6,
      "items": [
        {
          "type": "press_reference",
          "name": "Chinese medicine manufacturer New Lotus rose 72% on its first day of trading in Hong Kong.",
          "uuid": "bfe845dc-00ef-48a8-8c39-0994e55d8cef",
          "activity_entities": [
            {
              "type": "ipo",
              "name": "2206",
              "permalink": "sichuan-xinhehua-traditional-chinese-medicine-pieces-co-ipo--753e6a23",
              "uuid": "753e6a23-6e44-4517-8e2a-ab35adbf2c83",
              "url": "https://www.crunchbase.com/ipo/sichuan-xinhehua-traditional-chinese-medicine-pieces-co-ipo--753e6a23",
              "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/4a822f58cf4d4722ab584718ee910beb"
            }
          ],
          "activity_properties": {
            "author_name": "Rick Lau",
            "url": "https://hk.finance.yahoo.com/news/%E4%B8%AD%E8%97%A5%E8%A3%BD%E9%80%A0%E5%95%86%E6%96%B0%E8%8D%B7%E8%8A%B1%E9%A6%99%E6%B8%AF%E6%8E%9B%E7%89%8C%E9%A6%96%E6%97%A5%E4%B8%8A%E6%BC%B272-100956560.html",
            "title": "Chinese medicine manufacturer New Lotus rose 72% on its first day of trading in Hong Kong.",
            "publisher": "Yahoo! News",
            "thumbnail": "https://s.yimg.com/lo/mysterio/api/26af0a3fb1dd31ef595cfbf8f5db6cac8ca2c2165c6cf379715a0513c026df45/lightyear_networkapi/resizefit_w960%3Bquality_80%3Bformat_webp/https%3A%2F%2Fmedia.zenfs.com%2Fvi%2Fthe_bamboo_works_186%2Fd26062cd0a40d3c953dcf44edb0575c2"
          },
          "activity_date": "2026-11-11"
        }
      ]
    }
  }
}
```
