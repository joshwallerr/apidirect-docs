# Douyin Related Videos

Get the videos Douyin relates to a video, by URL or video ID. Returns caption, link, date, likes, comments, shares, saves, author, hashtags, music, covers and video file URLs for each one.

## Endpoint

```
GET /v1/douyin/video/related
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
| `videos` | array | Array of related videos |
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
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/douyin/video/related?url=7536099766132935974" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/douyin/video/related",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "7536099766132935974"}
)
print(response.json())
```

## Example Response

```json
{
  "videos": [
    {
      "video_id": "7714727860992265522",
      "title": "当有人说喝不出咖啡风味时！ 按我现在的方法冲！还怕喝不出风味？#咖啡 #咖啡日常 #咖啡推荐 #抖音电商精选计划",
      "url": "https://www.iesdouyin.com/share/video/7714727860992265522/?region=US&mid=7714727964579302185&u_code=0&did=MS4wLjABAAAAAnagYILTjImvHoRhjYQO17hBXeRgqlgWUUfbNtqe_kbc3UqwnZVRGgBFUUIEKwaw&iid=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ&with_sec_did=1&video_share_track_ver=&titleType=title&share_sign=CIyZxmbGDrHjrM4CcpdEydQ_iDeiYATM5ih6IU8UPqc-&share_version=290100&ts=1798595134&from_aid=6383&from_ssr=1&share_track_info=%7B%22link_description_type%22%3A%22%22%7D",
      "date": "2026-12-02 15:24:55",
      "date_timestamp": 1796225095,
      "duration_ms": 18646,
      "likes": 3393,
      "comments": 170,
      "shares": 2255,
      "saves": 2206,
      "recommends": 56,
      "is_pinned": false,
      "author": "90408459063",
      "author_name": "胖哥玩咖啡",
      "author_id": "1983999397863688",
      "author_sec_uid": "MS4wLjABAAAA_KR16AW0BPVW4DslxCByIAUBsVXIsXOeAzd-ikXxEh9LJUdZDtgwX92ALrOXRXr7",
      "author_short_id": "90408459063",
      "author_avatar": "https://p3-pc.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-i-0813c001_oMUWECke7DAbZGAvAWF7A9qAAAPgtCVOIKfi5E.jpeg?from=327834062",
      "author_bio": "咖啡爱好者\n喜欢尝试不一样的咖啡\n如果你也喜欢咖啡\n❤可以点赞-关注-收藏哟",
      "cover": "https://p3-pc-sign.douyinpic.com/image-cut-tos-priv/5556e3a3f0273b5ec655b26fc09c2046~tplv-dy-resize-origshort-autoq-75:330.jpeg?lk3s=138a59ce&x-expires=2113952400&x-signature=CEfGOiEOPxbyd0%2B6lxGCApOkRwE%3D&from=327834062&s=PackSourceEnum_WEBPC_RELATED_AWEME&se=false&sc=cover&biz_tag=pcweb_cover&l=20261230094533D405FE17179190722A3E",
      "dynamic_cover": "https://p3-pc-sign.douyinpic.com/obj/tos-cn-i-dy/1d6f0f37808641a7b963936d9055f399?lk3s=138a59ce&x-expires=1799802000&x-signature=Dy0LzGgLAK1IV6JObjZUS6Kz7nA%3D&from=327834062_large&s=PackSourceEnum_WEBPC_RELATED_AWEME&se=false&sc=dynamic_cover&biz_tag=pcweb_cover&l=20261230094533D405FE17179190722A3E",
      "origin_cover": "https://p3-pc-sign.douyinpic.com/tos-cn-p-0015/ogEBkeWIQ1fD7CAOAiEEGfEZFBA7sBIqlHd0NI~tplv-dy-360p.jpeg?lk3s=138a59ce&x-expires=1799802000&x-signature=T1t1XqqqmeSvmRxkUzqxJm3pm3s%3D&from=327834062&s=PackSourceEnum_WEBPC_RELATED_AWEME&se=false&sc=origin_cover&biz_tag=pcweb_cover&l=20261230094533D405FE17179190722A3E",
      "video_url": "https://v3-web-prime.douyinvod.com/video/tos/cn/tos-cn-ve-15/oYfquWgQfACaQ1DiBrwQe0EAAF7DGIyFdEEIBH/?a=6383&ch=164&cr=3&dr=0&lr=all&cd=0%7C0%7C0%7C3&cv=1&br=2418&bt=2418&cs=0&ds=4&ft=nr0qBegdsQOCCp5Sup-Q6_Mme-rLWa5eF1NHpqd-IiHUaBiwUBMEq&mime_type=video_mp4&qs=0&rc=Omk5Mzs3aGc6aDM3OzYzOUBpankzOW85cjs2ZjMzNGkzM0BgYzQ2MDRjNS4xNWIwMjZeYSMwcWhhMmRrYzVhLS1kLS9zcw%3D%3D&btag=c0000e00010000&cquery=100o_101s_100B_100H_100K&dy_q=1798595134&expire=1798605952&feature_id=37f92ebd2877ae8e7eba995d406c5150&l=20261230094533D405FE17179190722A3E&ply_type=4&policy=4&signature=9c9aa3079c843b695a06bee78fc791cc&tk=webid",
      "video_url_watermarked": "https://v3-web-prime.douyinvod.com/video/cn/mps/logo/r/p/v0200fg10000dc83f8nog65ld6k0tv3g/8ac415d9f6124cba90638a8d5e117b4f/mp4/main.mp4?a=6383&ch=164&cr=3&dr=0&lr=all&cd=0%7C0%7C0%7C3&cv=1&br=0&bt=0&cs=0&ds=3&eid=1284&ft=nr0qBegdsQOCCp5Sup-Q6_Mme-rLWa5eF1NHpqd-IiHUaBiwUBMEq&mime_type=video_mp4&qs=0&rc=aWU0aGdkNjNkZjU5PDg3ZEBpankzOW85cjs2ZjMzNGkzM0AxNC4yNTUzNl8xLmNhLmA1YSMwcWhhMmRrYzVhLS1kLS9zcw%3D%3D&btag=c0000e00010000&cquery=101s_100B_100H_100K_100o&definition=720p&dy_q=1798595134&expire=1798605952&item_id=7714727860992265522&l=20261230094533D405FE17179190722A3E&l=20261230094533D405FE17179190722A3E&logo_type=aweme_search_suffix&ply_type=4&policy=4&signature=768b480a16dfbe7970aaab71cb0b66f8&tk=webid",
      "size": 5771852,
      "width": 2160,
      "height": 3840,
      "hashtags": [
        "咖啡",
        "咖啡日常",
        "咖啡推荐",
        "抖音电商精选计划"
      ],
      "music_id": "7714727964579302185",
      "music_title": "@胖哥玩咖啡创作的原声",
      "music_author": "胖哥玩咖啡",
      "music_url": "https://sf6-cdn-tos.douyinstatic.com/obj/ies-music/7714728063963122475.mp3",
      "music_cover": "https://p3-pc.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-i-0813c001_oMUWECke7DAbZGAvAWF7A9qAAAPgtCVOIKfi5E.jpeg?from=327834062",
      "music_original": null,
      "music_duration": 18
    }
  ],
  "count": 10
}
```
