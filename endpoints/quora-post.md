# Quora Post Details

Get a single Quora post by link or ID. Returns the title, full text, embeds, author and credential, upvotes, views, shares, comment count, date, Space and topics.

## Endpoint

```
GET /v1/quora/post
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
| `url` | Yes | Post link (e.g. https://quorablog.quora.com/Welcome-John-Peacock-as-Quora-CEO) or numeric post ID |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `post_id` | integer | Post ID |
| `url` | string | Post URL |
| `title` | string | Post title |
| `author_id` | integer | Author's user ID |
| `author_name` | string | Author's display name |
| `author_url` | string | Author's profile URL |
| `author_avatar` | string | Author's photo URL |
| `author_is_anonymous` | boolean | Whether the author is anonymous |
| `author_verified` | boolean | Whether the author is verified |
| `author_is_ai_account` | boolean | Whether the author is an AI account |
| `author_is_bot` | boolean | Whether the author is an automated answer bot |
| `author_followers` | integer | Number of followers the author has |
| `author` | object | Author details |
| `author.credential` | object | Profile credential |
| `author.credential.text` | string | Credential as displayed |
| `author.credential.type` | string | Credential type, e.g. `work`, `school`, `location`, `lifeexperience` or `freeform` |
| `author.credential.credential_id` | integer | Credential ID |
| `author_credential` | object | Credential shown with the author's name |
| `author_credential.text` | string | Credential as displayed |
| `author_credential.type` | string | Credential type, e.g. `work`, `school`, `location`, `lifeexperience` or `freeform` |
| `author_credential.credential_id` | integer | Credential ID |
| `text` | string | Text content |
| `date` | string | Date and time posted (UTC) |
| `upvotes` | integer | Number of upvotes |
| `views` | integer | Number of views |
| `shares` | integer | Number of shares |
| `comments` | integer | Number of comments |
| `access` | string | Access setting, e.g. `free` or `smart_distribution` |
| `is_comments_disabled` | boolean | Whether comments are turned off |
| `space` | object | Space the post is in |
| `space.space_id` | integer | Space ID |
| `space.name` | string | Space name |
| `space.member_count` | integer | Number of members |
| `embeds` | array | Embedded links and videos |
| `embeds[].type` | string | Embed type, e.g. `hyperlink_embed` or `yt-embed` |
| `embeds[].url` | string | Embedded URL |
| `embeds[].title` | string | Title of the embedded page |
| `embeds[].snippet` | string | Snippet of the embedded page |
| `embeds[].image_url` | string | Preview image URL |
| `topics` | array | Topics it is tagged with |
| `topics[].topic_id` | integer | Topic ID |
| `topics[].name` | string | Topic name |
| `topics[].url` | string | Topic URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/post?url=258704983" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/post",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "258704983"}
)
print(response.json())
```

## Example Response

```json
{
  "post_id": 258704983,
  "url": "https://quorablog.quora.com/Welcome-John-Peacock-as-Quora-CEO",
  "title": "Welcome John Peacock as Quora CEO",
  "author_id": 335,
  "author_name": "Adam D'Angelo",
  "author_url": "https://www.quora.com/profile/Adam-DAngelo",
  "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-335-200-pdwsbcspdxxmgonnabhpqvynvuwyqigr.jpeg",
  "author_is_anonymous": false,
  "author_verified": true,
  "author_is_ai_account": false,
  "author_is_bot": false,
  "author_followers": 545859,
  "author": {
    "credential": {
      "text": "Quora Founder",
      "type": "freeform",
      "credential_id": 70297
    }
  },
  "author_credential": {
    "text": "Quora Founder",
    "type": "freeform",
    "credential_id": 70297
  },
  "text": "Today I announced to the Quora team that I am going to transition from CEO to Executive Chair. In this new role, I will continue to provide long-term strategic guidance and lead the board of directors.\nThe board has selected John Peacock to succeed me as CEO. John brings a strong background in consumer internet platform leadership. He joined us nine months ago as General Manager of Quora, and he has quickly earned the trust of the team. He has the full support of the board and our executive lead…",
  "date": "2026-11-09 21:32:51",
  "upvotes": 324,
  "views": 13217,
  "shares": 24,
  "comments": 0,
  "access": "free",
  "is_comments_disabled": true,
  "space": {
    "space_id": 3565,
    "name": "The Quora Blog",
    "member_count": 63928
  },
  "embeds": [],
  "topics": []
}
```
