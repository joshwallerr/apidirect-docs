# TikTok Shop Categories

Get TikTok Shop categories for a market. Returns the top-level categories, or the subcategories of a category ID, each with its ID, name, level, image and URL, plus the parent category and its breadcrumbs.

## Endpoint

```
GET /v1/tiktokshop/categories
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
| `country` | No | TikTok Shop market, as a two-letter country code: us (default), gb, my, sg, th, ph, vn, id, jp, mx |
| `category_id` | No | ID of the category whose subcategories to return (e.g. `601450`); leave out for the top-level categories |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `categories` | array | Array of categories |
| `categories[].category_id` | string | Category ID |
| `categories[].name` | string | Category name |
| `categories[].slug` | string | Slug used in the page URL |
| `categories[].level` | integer | Level in the category tree (`1` for a top-level category) |
| `categories[].is_leaf` | boolean | Whether the category is at the lowest level of its branch |
| `categories[].parent_category_id` | string | ID of the parent category (`0` for a top-level category) |
| `categories[].image_url` | string | Category image URL |
| `categories[].url` | string | Category page URL |
| `parent` | object | The category whose subcategories are listed |
| `parent.category_id` | string | Category ID |
| `parent.name` | string | Category name |
| `parent.slug` | string | Slug used in the page URL |
| `parent.level` | integer | Level in the category tree (`1` for a top-level category) |
| `parent.is_leaf` | boolean | Whether the category is at the lowest level of its branch |
| `parent.parent_category_id` | string | ID of the parent category (`0` for a top-level category) |
| `parent.image_url` | string | Category image URL |
| `parent.url` | string | Category page URL |
| `breadcrumbs` | array | Categories from the top level down to the parent category |
| `breadcrumbs[].name` | string | Category name |
| `breadcrumbs[].category_id` | string | Category ID |
| `level` | integer | Level of the parent category (`0` when the top-level categories are listed) |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/categories" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/categories",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "categories": [
    {
      "category_id": "601450",
      "name": "Beauty & Personal Care",
      "slug": "beauty-personal-care",
      "level": 1,
      "is_leaf": false,
      "parent_category_id": "0",
      "image_url": "https://lf16-tiktok-common.tiktokcdn-us.com/obj/tiktok-web-common-tx/i18n_ecom_fe/tiktok_shop_web_mono/apps/homepage_desktop/static/image/beauty-personal.fdbc446c.png",
      "url": "https://shop.tiktok.com/us/c/beauty-personal-care/601450"
    },
    {
      "category_id": "601152",
      "name": "Womenswear & Underwear",
      "slug": "womenswear-underwear",
      "level": 1,
      "is_leaf": false,
      "parent_category_id": "0",
      "image_url": "https://lf16-tiktok-common.tiktokcdn-us.com/obj/tiktok-web-common-tx/i18n_ecom_fe/tiktok_shop_web_mono/apps/homepage_desktop/static/image/womenswear-underwear.87b928c5.png",
      "url": "https://shop.tiktok.com/us/c/womenswear-underwear/601152"
    }
  ],
  "parent": null,
  "breadcrumbs": [],
  "level": 0,
  "count": 28
}
```
