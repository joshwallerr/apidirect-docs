# Google Play Sitemap

List every app in Google Play, one sitemap file per request. Returns the app IDs and store URLs in a file, or, without a file number, the current generation and its file count.

## Endpoint

```
GET /v1/googleplay/sitemap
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
| `file` | No | Sitemap file number, from 0 to file_count minus 1; leave out for the current generation and file count |
| `generation` | No | Generation to read, the generation value of an earlier call (e.g. 2026-12-21_1797912123) |
| `file_count` | No | File count of that generation, from the same earlier call |
| `include_countries` | No | Set to true to list the country codes of each app's store page versions |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `items` | array | Array of apps in the sitemap file |
| `items[].app_id` | string | App ID (package name) |
| `items[].url` | string | Store page URL |
| `items[].alternate_country_count` | integer | Number of country versions of the app's store page |
| `other_urls` | object | Number of other store pages in the file, by type |
| `other_urls.books` | integer | Book pages |
| `other_urls.info` | integer | Info pages |
| `other_urls.audiobooks` | integer | Audiobook pages |
| `other_urls.apps_editorial` | integer | Editorial pages |
| `index_urls` | array | URLs of the sitemap index files |
| `items[].alternate_countries` | array | Country codes of the app's store page versions, when include_countries is true |
| `other_urls.other` | integer | Other pages |
| `generation` | string | Sitemap generation ID |
| `generation_date` | string | Date of the generation (YYYY-MM-DD) |
| `file_count` | integer | Number of files in the generation |
| `file` | integer | File number returned |
| `file_url` | string | URL of the sitemap file |
| `file_last_modified` | string | When the file was last changed (e.g. `Tue, 22 Dec 2026 07:17:14 GMT`) |
| `next_file` | integer | Number of the next file |
| `index_last_modified` | string | When the sitemap index was last changed (e.g. `Mon, 21 Dec 2026 09:30:01 GMT`) |
| `file_url_template` | string | URL pattern of the generation's files |
| `count` | integer | Number of apps in the file |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleplay/sitemap?file=0" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleplay/sitemap",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"file": "0"}
)
print(response.json())
```

## Example Response

```json
{
  "items": [
    {
      "app_id": "com.garena.android.authenticator",
      "url": "https://play.google.com/store/apps/details?id=com.garena.android.authenticator",
      "alternate_country_count": 239,
      "alternate_countries": null
    },
    {
      "app_id": "com.wimmov.onceuponadime",
      "url": "https://play.google.com/store/apps/details?id=com.wimmov.onceuponadime",
      "alternate_country_count": 242,
      "alternate_countries": null
    }
  ],
  "other_urls": {
    "books": 317,
    "info": 16,
    "audiobooks": 20,
    "apps_editorial": 2,
    "other": 1
  },
  "index_urls": null,
  "generation": "2026-12-21_1797912123",
  "generation_date": "2026-12-21",
  "file_count": 89695,
  "file": 0,
  "file_url": "https://play.google.com/sitemaps/play_sitemaps_2026-12-21_1797912123-00000-of-89695.xml.gz",
  "file_last_modified": "2026-12-22 07:17:14",
  "next_file": 1,
  "index_last_modified": null,
  "file_url_template": null,
  "count": 57
}
```
