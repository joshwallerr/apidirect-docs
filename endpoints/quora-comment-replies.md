# Quora Comment Replies

Get the replies to a comment on a Quora answer, question or post, by the comment's ID. Returns each reply's text, links, author, upvotes and date.

## Endpoint

```
GET /v1/quora/comment/replies
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `comment_id` | Yes | ID of the comment, from the comment_id of a comment |
| `content_type` | No | Type of the comment, from the content_type of the same comment: answer_comment (default), question_comment, post_comment |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `replies` | array | Array of replies |
| `replies[].comment_id` | integer | Comment ID |
| `replies[].url` | string | Reply URL |
| `replies[].is_reply` | boolean | Whether it replies to another comment |
| `replies[].author_id` | integer | Author's user ID |
| `replies[].author_name` | string | Author's display name |
| `replies[].author_url` | string | Author's profile URL |
| `replies[].author_avatar` | string | Author's photo URL |
| `replies[].author_is_anonymous` | boolean | Whether the author is anonymous |
| `replies[].author_verified` | boolean | Whether the author is verified |
| `replies[].author_is_ai_account` | boolean | Whether the author is an AI account |
| `replies[].author_is_bot` | boolean | Whether the author is an automated answer bot |
| `replies[].text` | string | Text content |
| `replies[].links` | array | Links in the text |
| `replies[].links[].text` | string | Link text |
| `replies[].links[].url` | string | Linked URL |
| `replies[].links[].type` | string | What the link points to, e.g. `url`, `user`, `topic`, `question`, `answer`, `tribe` or `tribe_item` |
| `replies[].date` | string | Date and time posted (UTC) |
| `replies[].upvotes` | integer | Number of upvotes |
| `replies[].content_type` | string | Comment type: `answer_comment`, `question_comment` or `post_comment` |
| `replies[].is_deleted` | boolean | Whether it was deleted |
| `replies[].author_is_space_admin` | boolean | Whether the author is an admin of the Space |
| `replies[].author_is_space_moderator` | boolean | Whether the author is a moderator of the Space |
| `replies[].has_more_replies` | boolean | Whether more replies are available |
| `comment_id` | integer | ID of the comment the replies belong to |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `content_type` | string | Comment type: `answer_comment`, `question_comment` or `post_comment` |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/comment/replies?comment_id=13232232" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/comment/replies",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"comment_id": "13232232"}
)
print(response.json())
```

## Example Response

```json
{
  "replies": [
    {
      "comment_id": 13232731,
      "url": "https://www.quora.com/What-is-it-like-to-work-at-SpaceX/answer/Josh-Boehm?comment_id=13232731&comment_type=2",
      "is_reply": true,
      "author_id": 98865892,
      "author_name": "Josh Boehm",
      "author_url": "https://www.quora.com/profile/Josh-Boehm",
      "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-98865892-200-yrualoxybidiptmpgdiezbjbjloiabjj.jpeg",
      "author_is_anonymous": false,
      "author_verified": false,
      "author_is_ai_account": false,
      "author_is_bot": false,
      "text": "Haha no I don't, but I have a very dedicated co-founder and partner (Ryan Lester) who quit SpaceX a year before I did to work full time on Cyph.\nThat and the past few years throwing myself in my work has been a much needed distraction for me.",
      "links": [
        {
          "text": "Ryan Lester",
          "url": "https://www.quora.com/profile/Ryan-Lester",
          "type": "user"
        }
      ],
      "date": "2015-10-01 19:48:56",
      "upvotes": 7,
      "content_type": "answer_comment",
      "is_deleted": false,
      "author_is_space_admin": false,
      "author_is_space_moderator": false,
      "has_more_replies": false
    }
  ],
  "comment_id": 13232232,
  "has_next_page": false,
  "pages": 1,
  "content_type": "answer_comment",
  "count": 1
}
```
