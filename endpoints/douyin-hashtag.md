# Douyin Hashtag Details

Get a Douyin hashtag by page URL or hashtag ID. Returns its name, description, number of videos, total views, cover image, link and creation date.

## Endpoint

```
GET /v1/douyin/hashtag
```

**Price:** $0.005 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Douyin hashtag page URL or hashtag ID (e.g. `1578875091218462`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `hashtag` | object | The hashtag |
| `hashtag.hashtag_id` | string | Numeric hashtag ID |
| `hashtag.name` | string | Hashtag name, without the # |
| `hashtag.description` | string | Hashtag description |
| `hashtag.video_count` | integer | Number of videos using the hashtag |
| `hashtag.views` | integer | Total views across the hashtag's videos |
| `hashtag.is_commerce` | boolean | Whether Douyin flags the hashtag as commercial |
| `hashtag.cover` | string | Cover image URL |
| `hashtag.url` | string | Link to the hashtag page |
| `hashtag.created_at` | string | Date and time the hashtag was created (UTC) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/douyin/hashtag?url=1578875091218462" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/douyin/hashtag",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "1578875091218462"}
)
print(response.json())
```

## Example Response

```json
{
  "hashtag": {
    "hashtag_id": "1578875091218462",
    "name": "冰美式",
    "description": "夏天就要喝冰美式！不同口味冰美式等你解锁，赢官方流量！",
    "video_count": 493325,
    "views": 4312169990,
    "is_commerce": false,
    "cover": "https://p26-sign.douyinpic.com/obj/image-cut-tos/32e6caff565c1dd02caf4002d334104f.jpg?lk3s=21e102be&x-expires=1798635600&x-signature=MWnDyUnbjARr%2BI1jojD%2FIxv1v5k%3D&from=568394430&s=PackSourceEnum_CHALLENGE_AWEME&se=false&sc=cover&biz_tag=aweme_challenge&l=20261230094546682ADC6988FB44203F33",
    "url": "https://www.iesdouyin.com/share/challenge/1578875091218462/?u_code=0&from_ssr=1",
    "created_at": "2017-09-18 11:03:43"
  }
}
```
