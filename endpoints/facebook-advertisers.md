# Facebook Advertiser Search

Search Meta Ad Library advertisers by name. Returns each matching page's ID, name, category, likes, verification, country and Instagram account, plus a link to its ads in the Ad Library.

## Endpoint

```
GET /v1/facebook/advertisers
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
| `query` | Yes | Advertiser or page name to search for |
| `country` | No | Country to search in, as a 2-letter code (e.g. US) or ALL (default: ALL) |
| `ad_type` | No | Category of ads the advertisers run: all (default), political_and_issue_ads |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `advertisers` | array | Array of matching advertisers |
| `advertisers[].page_id` | string | Advertiser's page ID |
| `advertisers[].category` | string | Page category |
| `advertisers[].image_url` | string | Profile picture URL |
| `advertisers[].likes` | integer | Number of page likes |
| `advertisers[].verification` | string | Verification badge (e.g. `BLUE_VERIFIED`, `NOT_VERIFIED`) |
| `advertisers[].name` | string | Page name |
| `advertisers[].country` | string | Page's country (2-letter code) |
| `advertisers[].entity_type` | string | Account type (e.g. `PERSON_PROFILE`) |
| `advertisers[].instagram_username` | string | Instagram username |
| `advertisers[].instagram_followers` | integer | Number of Instagram followers |
| `advertisers[].instagram_verified` | boolean | Whether the Instagram account is verified |
| `advertisers[].page_alias` | string | Page username |
| `advertisers[].page_is_deleted` | boolean | Whether the advertiser's page is deleted |
| `advertisers[].page_url` | string | Page URL |
| `advertisers[].ads_url` | string | Ad Library URL of the advertiser's ads |
| `keyword_suggestions` | array | Suggested search keywords |
| `query` | string | Echo of the search query |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/facebook/advertisers?query=coca%20cola" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/facebook/advertisers",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "coca cola"}
)
print(response.json())
```

## Example Response

```json
{
  "advertisers": [
    {
      "page_id": "357274534427476",
      "category": "Food & Beverage",
      "image_url": "https://scontent-iad3-2.xx.fbcdn.net/v/t39.30808-1/476880241_922901380017935_2269465881546544469_n.jpg?stp=dst-jpg_s100x100_tt6&_nc_cat=1&ccb=1-7&_nc_sid=418b77&_nc_ohc=uyThG41Dx5cQ7kNvwHW3Zla&_nc_oc=AdpWyGV9w6wqLB5IC57VRTgvmtBBmkyAllMSfHqzG_jY-tmhauQJsDat7mREGpKQhYQ&_nc_zt=24&_nc_ht=scontent-iad3-2.xx&_nc_gid=22NgqmBiu5hQQpyDYl1o9A&_nc_ss=79389&oh=00_AQUPXRnQX-KZia84BeQRb6saL8aqJLWyQXxf0dX7Q6kDbw&oe=6B30E72C",
      "likes": 106845246,
      "verification": "BLUE_VERIFIED",
      "name": "Coca-Cola",
      "country": "BR",
      "entity_type": "PERSON_PROFILE",
      "instagram_username": "cocacola_br",
      "instagram_followers": 2654020,
      "instagram_verified": true,
      "page_alias": "cocacolabr",
      "page_is_deleted": false,
      "page_url": "https://www.facebook.com/cocacolabr",
      "ads_url": "https://www.facebook.com/ads/library/?active_status=all&ad_type=all&country=ALL&view_all_page_id=357274534427476&search_type=page&media_type=all"
    }
  ],
  "keyword_suggestions": [],
  "query": "coca cola",
  "count": 15
}
```
