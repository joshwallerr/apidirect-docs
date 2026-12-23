# Product Hunt Topics

List Product Hunt topics. Returns each topic's name, slug, description, follower count and image, plus the trending topics.

## Endpoint

```
GET /v1/producthunt/topics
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
| `page` | No | Page number (default: 1) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `topics` | array | Array of topics |
| `topics[].topic_id` | string | Topic ID |
| `topics[].slug` | string | Topic slug |
| `topics[].name` | string | Topic name |
| `topics[].description` | string | Topic description |
| `topics[].followers` | integer | Number of followers |
| `topics[].image_url` | string | Topic image URL |
| `has_next_page` | boolean | Whether more results are available |
| `trending_topics` | array | Array of trending topics |
| `trending_topics[].topic_id` | string | Topic ID |
| `trending_topics[].slug` | string | Topic slug |
| `trending_topics[].name` | string | Topic name |
| `trending_topics[].description` | string | Topic description |
| `trending_topics[].followers` | integer | Number of followers |
| `trending_topics[].image_url` | string | Topic image URL |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/topics" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/topics",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "topics": [
    {
      "topic_id": "803",
      "slug": "3d-modeling",
      "name": "3D Modeling",
      "description": "3D modeling turns ideas into virtual objects for games, film, and AR/VR. This mix spans creation tools, AI asset generators, engines, GPUs, and collab hubs.",
      "followers": 2119,
      "image_url": "https://ph-files.imgix.net/65eac01d-ff77-4a08-9d9d-d203b4132a63.png?auto=format"
    },
    {
      "topic_id": "97",
      "slug": "3d-printer",
      "name": "3D Printer",
      "description": "Magically go from digital renditions to touchable prototypes. 3D printing lets you think, create and build multidimension things, from jewelry to toys to selfies (yes, really).",
      "followers": 9107,
      "image_url": "https://ph-files.imgix.net/4c2907eb-9ee0-4fdb-9b7c-bb332863776a.jpeg?auto=format"
    }
  ],
  "has_next_page": true,
  "trending_topics": [
    {
      "topic_id": "44",
      "slug": "design-tools",
      "name": "Design Tools",
      "description": "Design is more than just pretty pixels (no offense, pretty pixels). A good design tool can upgrade your UX, improve your workflow and help bring your creative ideas to life ",
      "followers": 264851,
      "image_url": "https://ph-files.imgix.net/d545b370-91c4-434f-b816-e0585dafbf98.png?auto=format"
    },
    {
      "topic_id": "104",
      "slug": "social-media",
      "name": "Social Media",
      "description": "#GrowthHack your Twitter following and become a social media ninja with these tools. But first, follow us at @ProductHunt. #teamfollowback",
      "followers": 89737,
      "image_url": "https://ph-files.imgix.net/caa0dfc2-a385-45f0-a53e-2ddd2ae6f118.png?auto=format"
    }
  ],
  "page": 1,
  "count": 20
}
```
