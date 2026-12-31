# eBay Seller Sales

Get an eBay seller's sales, each with the feedback left on it. Returns the item sold, its price, the feedback rating and text, the buyer's masked username and how long ago the feedback was left. Filters by words in the item title and by period.

## Endpoint

```
GET /v1/ebay/seller/sold
```

**Price:** $0.0075 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `username` | Yes | eBay seller username or profile URL (e.g. `musicmagpie`) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 200 results |
| `query` | No | Words to find in the item title |
| `period` | No | How long ago the feedback was left, in months: all (default), 1m, 6m, 12m |
| `sort_by` | No | Sort order: newest (default), relevance |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `sales` | array | Array of sales |
| `sales[].feedback_id` | string | ID of the feedback left on the sale |
| `sales[].item_id` | string | eBay item ID |
| `sales[].title` | string | Item title |
| `sales[].url` | string | Item page URL |
| `sales[].has_item_link` | boolean | Whether the sale is shown with a link to its listing |
| `sales[].price` | number | Price the item sold for |
| `sales[].currency` | string | Currency code of the price |
| `sales[].is_verified_purchase` | boolean | Whether the feedback is marked as a verified purchase |
| `sales[].period` | string | How long ago the feedback was left: `Past month`, `Past 6 months`, `Past year` or `More than a year ago` |
| `sales[].author_name` | string | Buyer's masked username (e.g. `a***w`) |
| `sales[].is_automated_feedback` | boolean | Whether the feedback was left automatically by eBay |
| `sales[].author_feedback_score` | integer | Buyer's feedback score |
| `sales[].feedback_rating` | string | Feedback rating: `positive`, `neutral` or `negative` |
| `sales[].review_text` | string | Feedback text |
| `sales[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `username` | string | Seller's eBay username |
| `total_pages` | integer | Total number of pages available |
| `has_next_page` | boolean | Whether more pages are available |
| `query` | string | Words searched for in the item title |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/ebay/seller/sold?username=gadget-solutions" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/ebay/seller/sold",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "gadget-solutions"}
)
print(response.json())
```

## Example Response

```json
{
  "sales": [
    {
      "feedback_id": "3209047800021",
      "item_id": "326506790203",
      "title": "Apple iPhone 15 256GB - Fully Unlocked - VERY GOOD Condition",
      "url": "https://www.ebay.com/itm/326506790203",
      "has_item_link": true,
      "price": 432.99,
      "currency": "USD",
      "is_verified_purchase": true,
      "period": "Past month",
      "author_name": "l***e",
      "is_automated_feedback": false,
      "author_feedback_score": 42,
      "feedback_rating": "positive",
      "review_text": "Product was as advertised, and arrived promptly!"
    },
    {
      "feedback_id": "3208928064021",
      "item_id": "226927446509",
      "title": "Apple iPhone 16E 128GB - Fully Unlocked - VERY GOOD Condition",
      "url": "https://www.ebay.com/itm/226927446509",
      "has_item_link": true,
      "price": 369.99,
      "currency": "USD",
      "is_verified_purchase": true,
      "period": "Past month",
      "author_name": "a***t",
      "is_automated_feedback": false,
      "author_feedback_score": 980,
      "feedback_rating": "positive",
      "review_text": "Great Auction! Thanks!"
    }
  ],
  "username": "gadget-solutions",
  "total_pages": 217,
  "has_next_page": true,
  "query": null,
  "sort_by": "newest",
  "pages": 1,
  "count": 200
}
```
