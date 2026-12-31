# Douyin Video Search

Search Douyin videos by keyword. Returns caption, link, date, likes, comments, shares, saves, author, hashtags, music, covers and video file URLs for each video. Supports sort order and filters for publish time and video length.

## Endpoint

```
GET /v1/douyin/videos
```

**Price:** $0.0375 per page
**Free tier:** 20 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.0375 |
| 10,001 to 50,000 | $0.0319 |
| 50,001 to 250,000 | $0.0281 |
| 250,001 to 1,000,000 | $0.0225 |
| Over 1,000,000 | $0.015 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Search keyword |
| `sort_by` | No | Sort order: relevance (default), most_liked, newest |
| `publish_time` | No | How many days back to search, with `0` for any time: 0 (default), 1, 7, 180 |
| `duration` | No | Video length to include: all (default), under_1m, 1_5m, over_5m |
| `pages` | No | Number of pages to fetch, 1-26 (default: 1). Each page returns up to 8 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `videos` | array | Array of matching videos |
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
| `videos[].is_pinned` | boolean | Whether the video is pinned to the author's profile |
| `videos[].author` | string | Author's Douyin username |
| `videos[].author_name` | string | Author's display name |
| `videos[].author_id` | string | Author's Douyin user ID |
| `videos[].author_sec_uid` | string | Author's secondary user ID (sec_uid) |
| `videos[].author_short_id` | string | Author's numeric short ID |
| `videos[].author_avatar` | string | URL to the author's profile picture |
| `videos[].author_followers` | integer | Author's number of followers |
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
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/douyin/videos?query=%E5%92%96%E5%95%A1" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/douyin/videos",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "咖啡"}
)
print(response.json())
```

## Example Response

```json
{
  "videos": [
    {
      "video_id": "7553178216526073134",
      "title": "咖啡到底健不健康？每天喝是“续命”还是“伤身”？ #咖啡的好处 #咖啡日常 #喝咖啡主打一个养生 #长期喝咖啡对身体的影响 #咖啡不断加加加加到厌倦",
      "url": "https://www.iesdouyin.com/share/video/7553178216526073134/?region=US&mid=7553178297912478510&u_code=0&did=MS4wLjABAAAAb-iinDLSo_rSDR48iQ9XoGglzK5j8ihgNGou_FmaTASI1eFy32Q6vvY9lfyrUcA-&iid=MS4wLjABAAAAkJ5XuZifC91CRGaXI9ZZlxafTGZgcqwddlAJUyYMgy_Srri09vvkhlFPCu6k1NNO&with_sec_did=1&video_share_track_ver=&titleType=title&share_sign=REzYoRVek2GlsWyuLhXxXHnwpGYc5If7p.QQ8Pu5oeA-&share_version=320900&ts=1798603730&from_aid=615883&from_ssr=1&share_track_info=%7B%22link_description_type%22%3A%22%22%7D",
      "date": "2025-09-23 10:00:00",
      "date_timestamp": 1758621600,
      "duration_ms": 219058,
      "likes": 77167,
      "comments": 6375,
      "shares": 51233,
      "saves": 21907,
      "recommends": 4095,
      "is_pinned": false,
      "author": "boshining",
      "author_name": "薄世宁医生",
      "author_id": "61238059783",
      "author_sec_uid": "MS4wLjABAAAAz1lOStxwzCZF5cJ3h8Sa2FPQ_8_l_vQdpdKEm1oEF_k",
      "author_short_id": "67574896",
      "author_avatar": "https://p3.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-i-0813c001_oQEnWAoADHRAQheALujAL8vbIIV7EbBfeIB9bU.webp?from=327834062",
      "author_followers": 6578604,
      "author_bio": "工作在临床一线第25年的ICU医生；\n中国好书、文津奖著作《命悬一线 我不放手》作者；中国好书《薄世宁医学通识讲义》作者；\n从循证出发，讲述人们应该了解的健康知识",
      "cover": "https://p11-sign.douyinpic.com/tos-cn-i-dy/c253b8170d4a4288ad8d1d230eaff440~noop.webp?lk3s=138a59ce&x-expires=1799812800&x-signature=OtyVbotoGZGgPc0%2BJk%2BBCR4U%2F%2FA%3D&from=327834062_large&s=PackSourceEnum_SEARCH_VID&se=false&sc=cover&biz_tag=aweme_video&l=20261230120850E2F55B6F28923BB9CB9F",
      "dynamic_cover": "https://p11-sign.douyinpic.com/obj/tos-cn-i-dy/c253b8170d4a4288ad8d1d230eaff440?lk3s=138a59ce&x-expires=1799812800&x-signature=%2BbAbTGU25gHnAJBRqTUM9u%2FcbZA%3D&from=327834062_large&s=PackSourceEnum_SEARCH_VID&se=false&sc=dynamic_cover&biz_tag=aweme_video&l=20261230120850E2F55B6F28923BB9CB9F",
      "origin_cover": "https://p11-sign.douyinpic.com/tos-cn-p-0015/oYeRFG7vBMGpeSQIsRL1pIH5BWFmIAC0IfBGkA~tplv-dy-360p.webp?lk3s=138a59ce&x-expires=1799812800&x-signature=gjOJLaCwz0hZDYbS5DniyzmaqEk%3D&from=327834062&s=PackSourceEnum_SEARCH_VID&se=false&sc=origin_cover&biz_tag=aweme_video&l=20261230120850E2F55B6F28923BB9CB9F",
      "video_url": "https://v3-search.douyinvod.com/fc41f7271fc97397485a9731ec5fb8f9/6b3492bd/video/tos/cn/tos-cn-ve-15/oAICyNpefSCRLBA0Q19s7ReGAIXBG4gmk8pPIl/?a=615883&ch=11&cr=3&dr=0&lr=all&cd=0%7C0%7C0%7C3&cv=1&br=945&bt=945&cs=0&ds=6&ft=Xo0TLaZqsQOCCp5Sup-Q6_Mme-rLWa5eFa5vpqd-I9VKmCuwUBMEq&mime_type=video_mp4&qs=0&rc=NTlpO2llOzU0NjxkOGRoZUBpM3l2bHc5cmc3NjMzNGkzM0AzNjA1MmEtX2ExLzQ0X15jYSNfM2ExMmQ0YTZhLS1kLTBzcw%3D%3D&btag=c0000e00028000&dy_q=1798603730&feature_id=f0150a16a324336cda5d6dd0b69ed299&l=20261230120850E2F55B6F28923BB9CB9F",
      "video_url_watermarked": "https://v3-search.douyinvod.com/a47ed864a3629140b88188f11e924009/6b3492bd/video/tos/cn/tos-cn-ve-15/oopIDNAp8Ie3kJmRAshqISQSe1BndCBGeG07pL/?a=615883&ch=11&cr=3&dr=0&lr=all&cd=0%7C0%7C0%7C3&cv=1&br=1364&bt=1364&cs=0&ds=3&ft=Xo0TLaZqsQOCCp5Sup-Q6_Mme-rLWa5eFa5vpqd-I9VKmCuwUBMEq&mime_type=video_mp4&qs=0&rc=OmllN2Y2ZjNkN2k7ZTc1N0BpM3l2bHc5cmc3NjMzNGkzM0BgYzBgNjZfNjUxMTQ0LmMwYSNfM2ExMmQ0YTZhLS1kLTBzcw%3D%3D&btag=c0000e00028000&dy_q=1798603730&feature_id=dc6e471fd69cf67451806384e04f2b47&l=20261230120850E2F55B6F28923BB9CB9F",
      "size": 26524689,
      "width": 576,
      "height": 1024,
      "hashtags": [
        "咖啡的好处",
        "咖啡日常",
        "喝咖啡主打一个养生",
        "长期喝咖啡对身体的影响",
        "咖啡不断加加加加到厌倦"
      ],
      "music_id": "7553178297912478510",
      "music_title": "@薄世宁医生创作的原声",
      "music_author": "薄世宁医生",
      "music_url": "https://sf6-cdn-tos.douyinstatic.com/obj/ies-music/7553178299095108402.mp3",
      "music_cover": "https://p3.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-i-0813c001_oQEnWAoADHRAQheALujAL8vbIIV7EbBfeIB9bU.webp?from=327834062",
      "music_original": true,
      "music_duration": 219
    }
  ],
  "has_next_page": true,
  "query": "咖啡",
  "sort_by": "relevance",
  "pages": 1,
  "count": 7
}
```
