# Douyin Music Details

Get a Douyin music track by music page URL or music ID. Returns its title, artist, duration, audio URL, cover image, number of videos using it and the user who owns it.

## Endpoint

```
GET /v1/douyin/music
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
| `url` | Yes | Douyin music page URL or music ID (e.g. `7536099885423037203`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `music` | object | The music track |
| `music.music_id` | string | Numeric music ID |
| `music.title` | string | Music track title |
| `music.artist` | string | Artist / creator of the music track |
| `music.is_original` | boolean | Whether it is an original sound rather than a licensed track |
| `music.duration` | integer | Duration in seconds |
| `music.play_url` | string | Audio playback URL (temporary signed link) |
| `music.cover` | string | Cover image URL |
| `music.video_count` | integer | Number of videos using the music track |
| `music.owner_id` | string | Douyin user ID of the music track's owner |
| `music.owner_username` | string | Douyin username of the music track's owner |
| `music.owner_name` | string | Display name of the music track's owner |
| `music.owner_sec_uid` | string | Secondary user ID (sec_uid) of the music track's owner |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/douyin/music?url=7536099885423037203" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/douyin/music",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "7536099885423037203"}
)
print(response.json())
```

## Example Response

```json
{
  "music": {
    "music_id": "7536099885423037203",
    "title": "@一百八一杯创作的原声",
    "artist": "一百八一杯",
    "is_original": true,
    "duration": 369,
    "play_url": "https://v3-music.douyinstatic.com/a4f5c28ba7e7b23f3d2fd3c82c4c417c/6b5bf0bd/video/tos/cn/tos-cn-ve-2178-ce/o0KEoCIzvIGFThgYX4pfL7VJeb8QKRMQmeINhT/?a=1128&ch=0&cr=3&dr=0&er=2&cd=0%7C0%7C0%7C3&br=125&bt=125&ft=rKR81md4d95~~iSYsiI9B4yoFIKrHgSFS4u8BXZCnz-gvoxdxRyqkZ&mime_type=audio_mpeg&qs=6&rc=ZTs3O2U4Mzo4aDc7aWU7OUBpM3J3NXA5cnNzNTMzbDU7NEA2MmFfXi0wNjQxLTNiNjAtYSNocjBzMmRraV5hLS1kNWJzcw%3D%3D&btag=c0210e400b0001&cdn_type=1&cquery=100h&dy_q=1798595148&l=202612300945486B6E0FEF30981C233927&n80=1&n80_dm=bjk4LXYtbmNkbmFiMy5kb3V5aW52b2QuY29t&n80_tk=99f2e34d6267b9f121c0f0a7effdd2c9&pdp=xyp0&pwid=1&req_cdn_type=r",
    "cover": "https://p3.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_83cb667b9268b7bbb177f0ba33b06dac.webp?from=889713528",
    "video_count": 54,
    "owner_id": "1429841744237453",
    "owner_username": "yibei180",
    "owner_name": "一百八一杯",
    "owner_sec_uid": "MS4wLjABAAAAbmPi7D_jA3RTRXdvcraKs7o6R7iKW6L892ZB8iX91yUKv6hjhLPI_z8Hcr_1LPN_"
  }
}
```
