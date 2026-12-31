# Douyin Video Details

Get a Douyin video by URL or video ID. Returns the caption, date, likes, comments, shares, saves, hashtags, cover images, watermark-free and watermarked video URLs, music track and author details.

## Endpoint

```
GET /v1/douyin/video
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
| `url` | Yes | Douyin video page URL or video ID (e.g. `7536099766132935974`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `video` | object | The video |
| `video.video_id` | string | Douyin video ID |
| `video.title` | string | Video caption |
| `video.url` | string | Link to the video |
| `video.date` | string | Date and time posted (UTC) |
| `video.date_timestamp` | integer | Date posted as a Unix timestamp in seconds |
| `video.duration_ms` | integer | Video length in milliseconds |
| `video.likes` | integer | Number of likes |
| `video.comments` | integer | Number of comments |
| `video.shares` | integer | Number of shares |
| `video.saves` | integer | Number of times the video was saved / favorited |
| `video.recommends` | integer | Number of users who recommended the video |
| `video.is_ad` | boolean | Whether the video is a paid ad |
| `video.is_pinned` | boolean | Whether the video is pinned to the author's profile |
| `video.author` | string | Author's Douyin username |
| `video.author_name` | string | Author's display name |
| `video.author_id` | string | Author's Douyin user ID |
| `video.author_sec_uid` | string | Author's secondary user ID (sec_uid) |
| `video.author_short_id` | string | Author's numeric short ID |
| `video.author_avatar` | string | URL to the author's profile picture |
| `video.author_followers` | integer | Author's number of followers |
| `video.author_bio` | string | Author's profile bio |
| `video.cover` | string | URL to the video cover image |
| `video.dynamic_cover` | string | URL to the animated cover image |
| `video.origin_cover` | string | URL to the original still cover frame |
| `video.video_url` | string | Watermark-free MP4 URL (temporary signed link) |
| `video.video_url_watermarked` | string | Watermarked MP4 URL |
| `video.size` | integer | File size of the watermark-free MP4 in bytes |
| `video.width` | integer | Video width in pixels |
| `video.height` | integer | Video height in pixels |
| `video.hashtags` | array | Hashtags in the caption, without the # |
| `video.music_id` | string | Douyin ID of the music track |
| `video.music_title` | string | Music track title |
| `video.music_author` | string | Music track artist / creator |
| `video.music_url` | string | MP3 URL for the music track |
| `video.music_cover` | string | URL to the music track's cover image |
| `video.music_original` | boolean | Whether the track is an original sound |
| `video.music_duration` | integer | Music track length in seconds |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/douyin/video?url=7536099766132935974" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/douyin/video",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "7536099766132935974"}
)
print(response.json())
```

## Example Response

```json
{
  "video": {
    "video_id": "7536099766132935974",
    "title": "谁们家的咖啡最好喝？ #咖啡 #冰美式 #星巴克 #瑞幸咖啡 #蜜雪冰城",
    "url": "https://www.iesdouyin.com/share/video/7536099766132935974/?region=US&mid=7536099885423037203&u_code=-1&did=MS4wLjABAAAAAhWmifBCw7gKxr-GTbVdV1a8AlK2qHAwYUThcdqBeAHYB15nM8EgCTnUbQ7Sgknv&iid=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ&with_sec_did=1&video_share_track_ver=&titleType=title&share_sign=mXoC8yy.eo7oR.7EG2ffPTmrYfElEsehnOKAeaYoE0I-&share_version=290100&ts=1798595128&from_aid=6383&from_ssr=1&share_track_info=%7B%22link_description_type%22%3A%22%22%7D",
    "date": "2025-08-08 09:00:00",
    "date_timestamp": 1754643600,
    "duration_ms": 369767,
    "likes": 147257,
    "comments": 16663,
    "shares": 85289,
    "saves": 13011,
    "recommends": 3822,
    "is_ad": false,
    "is_pinned": false,
    "author": "yibei180",
    "author_name": "一百八一杯",
    "author_id": "1429841744237453",
    "author_sec_uid": "MS4wLjABAAAAbmPi7D_jA3RTRXdvcraKs7o6R7iKW6L892ZB8iX91yUKv6hjhLPI_z8Hcr_1LPN_",
    "author_short_id": "90511952894",
    "author_avatar": "https://p3-pc.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_83cb667b9268b7bbb177f0ba33b06dac.jpeg?from=327834062",
    "author_followers": 2653349,
    "author_bio": "酒不是什么好东西，但该死的它真迷人……",
    "cover": "https://p3-pc-sign.douyinpic.com/image-cut-tos-priv/2d355b96ab4e37ca132924ae3c5688eb~tplv-dy-resize-origshort-autoq-75:330.jpeg?lk3s=138a59ce&x-expires=2113952400&x-signature=IjS9oFblRjGxOfOrgGEaEp6P13s%3D&from=327834062&s=PackSourceEnum_AWEME_DETAIL&se=false&sc=cover&biz_tag=pcweb_cover&l=202612300945284802DF3E2C68D9DEEB58",
    "dynamic_cover": "https://p3-pc-sign.douyinpic.com/obj/tos-cn-i-dy/da78459aff994d588592a3f8aa179187?lk3s=138a59ce&x-expires=1799802000&x-signature=E8NT5g6iWBUZ4BEOtMhawGKCO2s%3D&from=327834062_large&s=PackSourceEnum_AWEME_DETAIL&se=false&sc=dynamic_cover&biz_tag=pcweb_cover&l=202612300945284802DF3E2C68D9DEEB58",
    "origin_cover": "https://p3-pc-sign.douyinpic.com/tos-cn-p-0015/oIeuVAVaZCBczEIomlFfABgrRmgyoqIg9gDpAA~tplv-dy-360p.jpeg?lk3s=138a59ce&x-expires=1799802000&x-signature=vfZJMb%2FM5WsH98sFSj4keT3Ov8M%3D&from=327834062&s=PackSourceEnum_AWEME_DETAIL&se=false&sc=origin_cover&biz_tag=pcweb_cover&l=202612300945284802DF3E2C68D9DEEB58",
    "video_url": "https://v5-dy-ov-experiment.zjcdn.com/84a0dd7695b9c5aface7a1efe294517b/6b348dd9/video/tos/cn/tos-cn-ve-15/osZBXqAfeV1oFAApQoAU9wjDgEGACGi9gml0Iy/?a=6383&ch=26&cr=3&dr=0&lr=all&cd=0%7C0%7C0%7C3&cv=1&br=1681&bt=1681&cs=0&ds=4&ft=c2YTctGHQPRUCAfuu.6.AYWSY-WexaDtG5N5GWAq8_45a&mime_type=video_mp4&qs=0&rc=ZDhkZGY7PDZkODQ2Mzs7M0BpM2tnOm45cjNzNTMzNGkzM0BeMTY2M2E1NS0xLi5jMTUtYSNpXmpsMmQ0aF5hLS1kLS9zcw%3D%3D&btag=c0000e00030000&cquery=100w_100B_100H_100K_100o&dy_q=1798595128&feature_id=46a7bb47b4fd1280f3d3825bf2b29388&l=202612300945284802DF3E2C68D9DEEB58",
    "video_url_watermarked": "https://www.douyin.com/aweme/v1/play/?video_id=v0200fg10000d2apk07og65ko7mdahl0&line=0&ratio=540p&watermark=1&media_type=4&vr_type=0&improve_bitrate=0&biz_sign=NRPI1lC4AlkgB1YZ_o3Jx_AfESRKvePEcuaRp84_JCqwTcZpApYGnc4W-riE9VaaOzLa7CA0Ou-V1V2BgVYaeN8W7E3NDGbNHaUZIZuaRMUGyO7s5wbVW7et0I2xs1hA&logo_name=aweme_search_suffix&source=PackSourceEnum_AWEME_DETAIL",
    "size": 79584565,
    "width": 1080,
    "height": 1920,
    "hashtags": [
      "咖啡",
      "冰美式",
      "星巴克",
      "瑞幸咖啡",
      "蜜雪冰城"
    ],
    "music_id": "7536099885423037203",
    "music_title": "@一百八一杯创作的原声",
    "music_author": "一百八一杯",
    "music_url": "https://lf9-music-east.douyinstatic.com/obj/ies-music-hj/7536099961084152636.mp3",
    "music_cover": "https://p3-pc.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_83cb667b9268b7bbb177f0ba33b06dac.jpeg?from=327834062",
    "music_original": true,
    "music_duration": 369
  }
}
```
