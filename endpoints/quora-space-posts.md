# Quora Space Posts

Get the posts in a Quora Space. Returns each post's title, full text, links, images, embeds, author and credential, upvotes, views, shares, comment count and date.

## Endpoint

```
GET /v1/quora/space/posts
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
| `space` | Yes | Space name from the Space link (e.g. pythonprogramming), the Space link or the numeric Space ID |
| `pages` | No | Number of pages to fetch, 1-2 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `space` | object | The Space |
| `space.space_id` | integer | Space ID |
| `posts` | array | Array of posts |
| `posts[].post_id` | integer | Post ID |
| `posts[].url` | string | Post URL |
| `posts[].title` | string | Post title |
| `posts[].author_id` | integer | Author's user ID |
| `posts[].author_name` | string | Author's display name |
| `posts[].author_url` | string | Author's profile URL |
| `posts[].author_avatar` | string | Author's photo URL |
| `posts[].author_is_anonymous` | boolean | Whether the author is anonymous |
| `posts[].author_verified` | boolean | Whether the author is verified |
| `posts[].author_is_ai_account` | boolean | Whether the author is an AI account |
| `posts[].author_is_bot` | boolean | Whether the author is an automated answer bot |
| `posts[].author_followers` | integer | Number of followers the author has |
| `posts[].author_credential` | object | Credential shown with the author's name |
| `posts[].author_credential.text` | string | Credential as displayed |
| `posts[].author_credential.type` | string | Credential type, e.g. `work`, `school`, `location`, `lifeexperience` or `freeform` |
| `posts[].author_credential.credential_id` | integer | Credential ID |
| `posts[].text` | string | Text content |
| `posts[].date` | string | Date and time posted (UTC) |
| `posts[].updated_at` | string | Date and time last edited (UTC) |
| `posts[].upvotes` | integer | Number of upvotes |
| `posts[].views` | integer | Number of views |
| `posts[].shares` | integer | Number of shares |
| `posts[].comments` | integer | Number of comments |
| `posts[].access` | string | Access setting, e.g. `free` or `smart_distribution` |
| `posts[].is_comments_disabled` | boolean | Whether comments are turned off |
| `posts[].space` | object | Space the post is in |
| `posts[].space.space_id` | integer | Space ID |
| `posts[].space.name` | string | Space name |
| `posts[].space.followers` | integer | Number of followers |
| `posts[].space.member_count` | integer | Number of members |
| `posts[].answer_id` | integer | Answer ID, on answer rows |
| `posts[].question_id` | integer | Question ID, on question rows |
| `posts[].slug` | string | Question slug, on question rows |
| `posts[].answered_at` | string | Date and time answered (UTC), on answer rows |
| `posts[].asked_at` | string | Date and time asked (UTC), on question rows |
| `posts[].answer_count` | integer | Number of answers, on question rows |
| `posts[].question` | object | The question an answer row answers |
| `posts[].question.question_id` | integer | Question ID |
| `posts[].question.title` | string | Question title |
| `posts[].question.url` | string | Question URL |
| `posts[].question.slug` | string | Question slug, the part of its URL after quora.com/ |
| `posts[].type` | string | Item type, e.g. `post` |
| `posts[].story_type` | string | Feed story type, e.g. `AnswerFeedStory` or `TribePostItemFeedStory` |
| `posts[].author` | object | Author details |
| `posts[].author.business_status` | string | Business account status, e.g. `verified` or `unverified` |
| `posts[].embeds` | array | Embedded links and videos |
| `posts[].embeds[].type` | string | Embed type, e.g. `hyperlink_embed` or `yt-embed` |
| `posts[].embeds[].url` | string | Embedded URL |
| `posts[].embeds[].title` | string | Title of the embedded page |
| `posts[].embeds[].snippet` | string | Snippet of the embedded page |
| `posts[].embeds[].image_url` | string | Preview image URL |
| `posts[].links` | array | Links in the text |
| `posts[].links[].text` | string | Link text |
| `posts[].links[].url` | string | Linked URL |
| `posts[].links[].type` | string | What the link points to, e.g. `url`, `user`, `topic`, `question`, `answer`, `tribe` or `tribe_item` |
| `posts[].images` | array | Images in the text |
| `posts[].images[].url` | string | Image URL |
| `posts[].images[].master_url` | string | Original image URL |
| `posts[].images[].width` | integer | Width in pixels |
| `posts[].images[].height` | integer | Height in pixels |
| `posts[].images[].caption` | string | Image caption |
| `posts[].images[].is_sensitive` | boolean | Whether it is marked sensitive |
| `posts[].author_credential.position` | string | Job title |
| `posts[].author_credential.company` | string | Company |
| `posts[].author_credential.start_year` | integer | Start year |
| `posts[].author_credential.end_year` | integer | End year |
| `posts[].author_credential.current` | boolean | Whether it is current |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/space/posts?space=quorablog" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/space/posts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"space": "quorablog"}
)
print(response.json())
```

## Example Response

```json
{
  "space": {
    "space_id": 3565
  },
  "posts": [
    {
      "post_id": 158288269,
      "url": "https://quorablog.quora.com/New-on-Poe-Creator-monetization-via-price-per-message",
      "title": "New on Poe: Creator monetization via price per message",
      "author_id": 335,
      "author_name": "Adam D'Angelo",
      "author_url": "https://www.quora.com/profile/Adam-DAngelo",
      "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-335-200-pdwsbcspdxxmgonnabhpqvynvuwyqigr.jpeg",
      "author_is_anonymous": false,
      "author_verified": true,
      "author_is_ai_account": false,
      "author_is_bot": false,
      "author_followers": 545859,
      "author_credential": {
        "text": "Quora CEO",
        "type": "lifeexperience",
        "credential_id": 69310,
        "position": null,
        "company": null,
        "start_year": null,
        "end_year": null,
        "current": null
      },
      "text": "Today we’re excited to introduce a new way for creators to generate revenue on Poe: price per message! This mechanism enables creators to set a price for messages to their bots and generate revenue every time a user sends a message. Users will see prices expressed in terms of compute points, and messages to these bots will use the same points budget those users have as a free user or paid subscriber.\nWe anticipate bots across a wide variety of domains to generate earnings, including around tutor…",
      "date": "2024-04-08 17:55:08",
      "updated_at": null,
      "upvotes": 142,
      "views": 66848,
      "shares": 11,
      "comments": 44,
      "access": "free",
      "is_comments_disabled": false,
      "space": {
        "space_id": 3565,
        "name": "The Quora Blog",
        "followers": 63921,
        "member_count": 63928
      },
      "answer_id": null,
      "question_id": null,
      "slug": null,
      "answered_at": null,
      "asked_at": null,
      "answer_count": null,
      "question": null,
      "type": "post",
      "story_type": "TribePostItemFeedStory",
      "author": null,
      "embeds": [],
      "links": [
        {
          "text": "poe.com",
          "url": "http://poe.com",
          "type": "url"
        },
        {
          "text": "poe.com/creators",
          "url": "https://poe.com/creators",
          "type": "url"
        }
      ],
      "images": [
        {
          "url": "https://qph.cf2.quoracdn.net/main-qimg-8697e7b54bb29c88178989863621dc57",
          "master_url": "https://qph.cf2.quoracdn.net/main-qimg-f4cf146e107101a62ecb100000cfb58f",
          "width": 1920,
          "height": 1080,
          "caption": null,
          "is_sensitive": false
        }
      ]
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 20
}
```
