# Similarweb Similar Websites

Get websites similar to a domain or URL. Returns each one's similarity score and rank, estimated visits, country rank, category and description, plus the website's own title, category rank and visits, and related Android and iOS apps.

## Endpoint

```
GET /v1/similarweb/website/similar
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
| `domain` | Yes | Website domain or URL (e.g. `shopify.com`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `domain` | string | Website domain |
| `title` | string | Title of the website's homepage |
| `description` | string | Website description |
| `category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `category_rank` | integer | Rank among websites in the same category |
| `visits` | integer | Estimated monthly visits |
| `favicon` | string | Favicon URL |
| `thumbnail` | string | URL of a screenshot of the website |
| `tags` | array | Tags that describe the website |
| `similar_sites` | array | Array of similar websites |
| `similar_sites[].domain` | string | Website domain |
| `similar_sites[].similarity_rank` | integer | Rank by similarity; 1 is the most similar |
| `similar_sites[].similarity_score` | number | Similarity to the website, from 0 to 1 |
| `similar_sites[].description` | string | Website description |
| `similar_sites[].category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `similar_sites[].top_country_rank` | integer | Rank in the website's top country |
| `similar_sites[].visits` | integer | Estimated monthly visits |
| `similar_sites[].thumbnail` | string | URL of a screenshot of the website |
| `related_apps` | array | Mobile apps related to the website |
| `related_apps[].title` | string | App name |
| `related_apps[].store` | string | `ANDROID` or `IOS` |
| `related_apps[].rank` | integer | Position among the related apps in the same store |
| `related_apps[].url` | string | Google Play or App Store page URL |
| `related_apps[].icon_url` | string | App icon URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/website/similar?domain=notion.so" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/website/similar",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "notion.so"}
)
print(response.json())
```

## Example Response

```json
{
  "domain": "notion.so",
  "title": "The AI workspace that works for you. | Notion",
  "description": "A tool that connects everyday work into one space. It gives you and your teams AI tools—search, writing, note-taking—inside an all-in-one, flexible workspace.",
  "category_id": "computers_electronics_and_technology/computers_electronics_and_technology",
  "category_rank": 8,
  "visits": 170108331,
  "favicon": "https://site-images.similarcdn.com/image?url=notion.so&t=2&h=fc063f89f3f4c3ef588e5cae98b934dd92e712d95e622cb3f7837837904ebd33",
  "thumbnail": "https://site-images.similarcdn.com/image?url=notion.so&t=1&h=fc063f89f3f4c3ef588e5cae98b934dd92e712d95e622cb3f7837837904ebd33",
  "tags": [],
  "similar_sites": [
    {
      "domain": "leetcode.com",
      "similarity_rank": 9,
      "similarity_score": 0.465608,
      "description": "level up your coding skills and quickly land a job. this is the best place to expand your knowledge and get prepared for your next interview.",
      "category_id": "computers_electronics_and_technology/computers_electronics_and_technology",
      "top_country_rank": 149,
      "visits": 35803607,
      "thumbnail": "https://site-images.similarcdn.com/image?url=leetcode.com&t=1&h=6c7692eacf7242501205c4766f26468fb91c04c60125f19c128be7c24a1c162d"
    },
    {
      "domain": "chatgpt.com",
      "similarity_rank": 7,
      "similarity_score": 0.473586,
      "description": "chatgpt resources and news. learn how artificial intelligence is changing the world, and use ai chat bots to discover what you can do with them.",
      "category_id": "computers_electronics_and_technology/programming_and_developer_software",
      "top_country_rank": 12,
      "visits": 5720228865,
      "thumbnail": "https://site-images.similarcdn.com/image?url=chatgpt.com&t=1&h=a31616ae3cdef12fcfc664127563e6092e7531e7b4c3cde7e0c8c5fd3310dfc0"
    }
  ],
  "related_apps": [
    {
      "title": "Notion: Notes, Tasks, AI",
      "store": "ANDROID",
      "rank": 1,
      "url": "https://play.google.com/store/apps/details?id=notion.id",
      "icon_url": "https://play-lh.googleusercontent.com/aeXlx9cKge2XgIFjqKPFNFSTb42H6UdeRT8bkbZZKZeRULhQlgE6a5MW-JVhMU4ae64=s180"
    },
    {
      "title": "Notion Calendar",
      "store": "ANDROID",
      "rank": 2,
      "url": "https://play.google.com/store/apps/details?id=com.cron.calendar",
      "icon_url": "https://play-lh.googleusercontent.com/ZpieHVHj503tx4YoFlsHOtjQ3edA9FE_yLocxpEecO0TQq0VcKbcsZ4fvjA9LzcRdmg=s180"
    }
  ]
}
```
