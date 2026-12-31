# Douyin User Videos

Get a Douyin user's videos, newest first, by profile URL or sec_uid. Returns caption, date, likes, comments, shares, saves, hashtags, music, covers and video file URLs for each video.

## Endpoint

```
GET /v1/douyin/user/videos
```

**Price:** $0.005 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Douyin profile URL or sec_uid (e.g. `MS4wLjABAAAAbmPi7D_jA3RTRXdvcraKs7o6R7iKW6L892ZB8iX91yUKv6hjhLPI_z8Hcr_1LPN_`) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 20 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `videos` | array | Array of the user's videos, newest first |
| `videos[].video_id` | string | Douyin video ID |
| `videos[].title` | string | Video caption |
| `videos[].url` | string | Link to the video |
| `videos[].date` | string | Date and time posted (UTC) |
| `videos[].date_timestamp` | integer | Date posted as a Unix timestamp in seconds |
| `videos[].duration_ms` | integer | Video length in milliseconds |
| `videos[].likes` | integer | Number of likes |
| `videos[].comments` | integer | Number of comments |
| `videos[].shares` | integer | Number of shares |
| `videos[].saves` | integer | Number of times the video was saved / favorited |
| `videos[].recommends` | integer | Number of users who recommended the video |
| `videos[].is_ad` | boolean | Whether the video is a paid ad |
| `videos[].is_pinned` | boolean | Whether the video is pinned to the author's profile |
| `videos[].author` | string | Author's Douyin username |
| `videos[].author_name` | string | Author's display name |
| `videos[].author_id` | string | Author's Douyin user ID |
| `videos[].author_sec_uid` | string | Author's secondary user ID (sec_uid) |
| `videos[].author_short_id` | string | Author's numeric short ID |
| `videos[].author_avatar` | string | URL to the author's profile picture |
| `videos[].author_bio` | string | Author's profile bio |
| `videos[].cover` | string | URL to the video cover image |
| `videos[].dynamic_cover` | string | URL to the animated cover image |
| `videos[].origin_cover` | string | URL to the original still cover frame |
| `videos[].video_url` | string | Watermark-free MP4 URL (temporary signed link) |
| `videos[].video_url_watermarked` | string | Watermarked MP4 URL |
| `videos[].size` | integer | File size of the watermark-free MP4 in bytes |
| `videos[].width` | integer | Video width in pixels |
| `videos[].height` | integer | Video height in pixels |
| `videos[].hashtags` | array | Hashtags in the caption, without the # |
| `videos[].music_id` | string | Douyin ID of the music track |
| `videos[].music_title` | string | Music track title |
| `videos[].music_author` | string | Music track artist / creator |
| `videos[].music_url` | string | MP3 URL for the music track |
| `videos[].music_cover` | string | URL to the music track's cover image |
| `videos[].music_original` | boolean | Whether the track is an original sound |
| `videos[].music_duration` | integer | Music track length in seconds |
| `videos[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/douyin/user/videos?url=MS4wLjABAAAAbmPi7D_jA3RTRXdvcraKs7o6R7iKW6L892ZB8iX91yUKv6hjhLPI_z8Hcr_1LPN_" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/douyin/user/videos",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "MS4wLjABAAAAbmPi7D_jA3RTRXdvcraKs7o6R7iKW6L892ZB8iX91yUKv6hjhLPI_z8Hcr_1LPN_"}
)
print(response.json())
```

## Example Response

```json
{
  "videos": [
    {
      "video_id": "7722087417896848691",
      "title": "各种口味的可乐谁更好喝？ #可乐 #三国志王道天下1224公测 #三国志王道天下 #三国志 #SLG",
      "url": null,
      "date": "2026-12-23 09:01:51",
      "date_timestamp": 1798016511,
      "duration_ms": 610000,
      "likes": 23240,
      "comments": 1516,
      "shares": 4845,
      "saves": 1893,
      "recommends": 325,
      "is_ad": false,
      "is_pinned": false,
      "author": null,
      "author_name": "一百八一杯",
      "author_id": "1429841744237453",
      "author_sec_uid": "MS4wLjABAAAAbmPi7D_jA3RTRXdvcraKs7o6R7iKW6L892ZB8iX91yUKv6hjhLPI_z8Hcr_1LPN_",
      "author_short_id": null,
      "author_avatar": "https://p3-pc.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_83cb667b9268b7bbb177f0ba33b06dac.jpeg?from=327834062",
      "author_bio": null,
      "cover": "https://p3-pc-sign.douyinpic.com/tos-cn-i-dy/f733a3de96354ba7b732cec483016946~tplv-dy-cropcenter:323:430.jpeg?lk3s=138a59ce&x-expires=2113952400&x-signature=kYDdvQi9KnyYHZxUF3loCzOZGW4%3D&from=327834062&s=PackSourceEnum_PUBLISH&se=true&sh=323_430&sc=cover&biz_tag=pcweb_cover&l=20261230094541DBAB8592ED5792DA1E2A",
      "dynamic_cover": "https://p3-pc-sign.douyinpic.com/obj/tos-cn-i-dy/f733a3de96354ba7b732cec483016946?lk3s=138a59ce&x-expires=1799802000&x-signature=CT7xi0EuXx%2BZ0SzqXSv1D9fLcNo%3D&from=327834062_large&s=PackSourceEnum_PUBLISH&se=false&sc=dynamic_cover&biz_tag=pcweb_cover&l=20261230094541DBAB8592ED5792DA1E2A",
      "origin_cover": "https://p9-pc-sign.douyinpic.com/tos-cn-p-0015/oEWHtAfdNKIBeX9YAbgQIPFEqO6C1rqaDnAlBq~tplv-dy-360p.jpeg?lk3s=138a59ce&x-expires=1799802000&x-signature=5jtWcLV%2BhJ%2FnyVi4PQfhWt4CBjw%3D&from=327834062&s=PackSourceEnum_PUBLISH&se=false&sc=origin_cover&biz_tag=pcweb_cover&l=20261230094541DBAB8592ED5792DA1E2A",
      "video_url": "https://v5-dy-ov-experiment.zjcdn.com/89b19b710339befdea5877e79dbea024/6b348ed6/video/tos/cn/tos-cn-ve-15/oQfnllbNKBAFQpeISEPItiAlCHWgKrCdDA9rEM/?a=6383&ch=10010&cr=3&dr=0&lr=all&cd=0%7C0%7C0%7C3&cv=1&br=2177&bt=2177&cs=0&ds=4&ft=ANlhAGb69DfxxOus~oJChufZlc-g_f32bLMyz1kuZmkaY3&mime_type=video_mp4&qs=0&rc=aGg5Zmk8Ozs0ZzQ5Mzo7OkBpMzQzdXA5cjk4ZjMzNGkzM0AtYTI0LjMyNmAxMTBfNF5iYSNjY2llMmRzX2lhLS1kLWFzcw%3D%3D&btag=c0000e00038000&cquery=100H_100K_100o_101r_100B&dy_q=1798595141&feature_id=37f92ebd2877ae8e7eba995d406c5150&l=20261230094541DBAB8592ED5792DA1E2A",
      "video_url_watermarked": null,
      "size": 170003915,
      "width": 1080,
      "height": 1920,
      "hashtags": [
        "可乐",
        "三国志王道天下1224公测",
        "三国志王道天下",
        "三国志",
        "SLG"
      ],
      "music_id": "7722087451058719542",
      "music_title": "@一百八一杯创作的原声",
      "music_author": "一百八一杯",
      "music_url": "https://sf11-cdn-tos.douyinstatic.com/obj/ies-music/7722087505516104511.mp3",
      "music_cover": "https://p3-pc.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_83cb667b9268b7bbb177f0ba33b06dac.jpeg?from=327834062",
      "music_original": true,
      "music_duration": 610
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 20
}
```
