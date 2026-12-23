# Quora Question Comments

Get the comments on a Quora question, in recommended, newest or oldest order. Returns each comment's text, links, author, upvotes and date.

## Endpoint

```
GET /v1/quora/question/comments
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
| `url` | Yes | Question link (e.g. https://www.quora.com/What-is-it-like-to-work-at-SpaceX), slug or numeric question ID |
| `sort_by` | No | Sort order: recommended (default), newest, oldest |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `target` | object | Item the comments belong to |
| `target.type` | string | `question`, `answer` or `post` |
| `target.id` | integer | ID of the item |
| `comments` | array | Array of comments |
| `comments[].comment_id` | integer | Comment ID |
| `comments[].url` | string | Comment URL |
| `comments[].is_reply` | boolean | Whether it replies to another comment |
| `comments[].author_id` | integer | Author's user ID |
| `comments[].author_name` | string | Author's display name |
| `comments[].author_url` | string | Author's profile URL |
| `comments[].author_avatar` | string | Author's photo URL |
| `comments[].author_is_anonymous` | boolean | Whether the author is anonymous |
| `comments[].author_verified` | boolean | Whether the author is verified |
| `comments[].author_is_ai_account` | boolean | Whether the author is an AI account |
| `comments[].author_is_bot` | boolean | Whether the author is an automated answer bot |
| `comments[].text` | string | Text content |
| `comments[].date` | string | Date and time posted (UTC) |
| `comments[].upvotes` | integer | Number of upvotes |
| `comments[].content_type` | string | Comment type: `answer_comment`, `question_comment` or `post_comment` |
| `comments[].is_deleted` | boolean | Whether it was deleted |
| `comments[].author_is_space_admin` | boolean | Whether the author is an admin of the Space |
| `comments[].author_is_space_moderator` | boolean | Whether the author is a moderator of the Space |
| `comments[].has_more_replies` | boolean | Whether more replies are available |
| `comments[].links` | array | Links in the text |
| `comments[].links[].text` | string | Link text |
| `comments[].links[].url` | string | Linked URL |
| `comments[].links[].type` | string | What the link points to, e.g. `url`, `user`, `topic`, `question`, `answer`, `tribe` or `tribe_item` |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `sort_by` | string | Sort order used |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/question/comments?url=34510310" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/question/comments",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "34510310"}
)
print(response.json())
```

## Example Response

```json
{
  "target": {
    "type": "question",
    "id": 34510310
  },
  "comments": [
    {
      "comment_id": 6939294,
      "url": "https://www.quora.com/What-are-the-biggest-mysteries-in-biology?comment_id=6939294&comment_type=1",
      "is_reply": false,
      "author_id": 267324358,
      "author_name": "Volkan Tekin",
      "author_url": "https://www.quora.com/profile/Volkan-Tekin",
      "author_avatar": "https://qsf.cf2.quoracdn.net/-4-images.new_grid.profile_default.png-26-688c79556f251aa0.png",
      "author_is_anonymous": false,
      "author_verified": false,
      "author_is_ai_account": false,
      "author_is_bot": false,
      "text": "Immunology. If someone could explain all immunity, we solve biology mostly",
      "date": "2018-09-22 16:15:34",
      "upvotes": 0,
      "content_type": "question_comment",
      "is_deleted": false,
      "author_is_space_admin": false,
      "author_is_space_moderator": false,
      "has_more_replies": false,
      "links": []
    },
    {
      "comment_id": 14177472,
      "url": "https://www.quora.com/What-are-the-biggest-mysteries-in-biology?comment_id=14177472&comment_type=1",
      "is_reply": false,
      "author_id": 201394133,
      "author_name": "Volodymyr Bezverkhniy",
      "author_url": "https://www.quora.com/profile/Volodymyr-Bezverkhniy",
      "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-201394133-200-fflqxaeidsjulrmfyjkcegzlcwetnwyh.jpeg",
      "author_is_anonymous": false,
      "author_verified": false,
      "author_is_ai_account": false,
      "author_is_bot": false,
      "text": "I think that the biggest mystery in biology is how information about our body is encrypted in DNA, and most importantly, how it works. A complete understanding of this process will allow us to create new species, for example, a centaur. It will also be possible to increase or decrease the size of animals, change their diet and much more. In short, everything will be possible! Let's say we want to make a cat out of a tiger, etc. (in fact, nature has already done this, the DNA of a cat and the DNA…",
      "date": "2025-05-02 19:20:35",
      "upvotes": 0,
      "content_type": "question_comment",
      "is_deleted": false,
      "author_is_space_admin": false,
      "author_is_space_moderator": false,
      "has_more_replies": false,
      "links": []
    }
  ],
  "has_next_page": false,
  "pages": 1,
  "sort_by": "recommended",
  "count": 2
}
```
