# Quora Post Comments

Get the comments on a Quora post, in recommended, newest or oldest order. Returns each comment's text, links, images, author, upvotes and date, with its first replies.

## Endpoint

```
GET /v1/quora/post/comments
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
| `url` | Yes | Post link (e.g. https://quorablog.quora.com/Welcome-John-Peacock-as-Quora-CEO) or numeric post ID |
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
| `comments[].replies` | array | First replies to the comment |
| `comments[].replies[].comment_id` | integer | Comment ID |
| `comments[].replies[].url` | string | Reply URL |
| `comments[].replies[].is_reply` | boolean | Whether it replies to another comment |
| `comments[].replies[].author_id` | integer | Author's user ID |
| `comments[].replies[].author_name` | string | Author's display name |
| `comments[].replies[].author_url` | string | Author's profile URL |
| `comments[].replies[].author_avatar` | string | Author's photo URL |
| `comments[].replies[].author_is_anonymous` | boolean | Whether the author is anonymous |
| `comments[].replies[].author_verified` | boolean | Whether the author is verified |
| `comments[].replies[].author_is_ai_account` | boolean | Whether the author is an AI account |
| `comments[].replies[].author_is_bot` | boolean | Whether the author is an automated answer bot |
| `comments[].replies[].text` | string | Text content |
| `comments[].replies[].date` | string | Date and time posted (UTC) |
| `comments[].replies[].upvotes` | integer | Number of upvotes |
| `comments[].replies[].content_type` | string | Comment type: `answer_comment`, `question_comment` or `post_comment` |
| `comments[].replies[].is_deleted` | boolean | Whether it was deleted |
| `comments[].replies[].author_is_space_admin` | boolean | Whether the author is an admin of the Space |
| `comments[].replies[].author_is_space_moderator` | boolean | Whether the author is a moderator of the Space |
| `comments[].replies[].has_more_replies` | boolean | Whether more replies are available |
| `comments[].has_more_replies` | boolean | Whether more replies are available |
| `comments[].replies[].links` | array | Links in the text |
| `comments[].replies[].links[].text` | string | Link text |
| `comments[].replies[].links[].url` | string | Linked URL |
| `comments[].replies[].links[].type` | string | What the link points to, e.g. `url`, `user`, `topic`, `question`, `answer`, `tribe` or `tribe_item` |
| `comments[].links` | array | Links in the text |
| `comments[].links[].text` | string | Link text |
| `comments[].links[].url` | string | Linked URL |
| `comments[].links[].type` | string | What the link points to, e.g. `url`, `user`, `topic`, `question`, `answer`, `tribe` or `tribe_item` |
| `comments[].images` | array | Images in the text |
| `comments[].images[].url` | string | Image URL |
| `comments[].images[].master_url` | string | Original image URL |
| `comments[].images[].width` | integer | Width in pixels |
| `comments[].images[].height` | integer | Height in pixels |
| `comments[].images[].caption` | string | Image caption |
| `comments[].images[].is_sensitive` | boolean | Whether it is marked sensitive |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `sort_by` | string | Sort order used |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/post/comments?url=158288269" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/post/comments",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "158288269"}
)
print(response.json())
```

## Example Response

```json
{
  "target": {
    "type": "post",
    "id": 158288269
  },
  "comments": [
    {
      "comment_id": 92090092,
      "url": "https://quorablog.quora.com/New-on-Poe-Creator-monetization-via-price-per-message?comment_id=92090092&comment_type=3",
      "is_reply": false,
      "author_id": 415650257,
      "author_name": "Reba Schneider",
      "author_url": "https://www.quora.com/profile/Reba-Schneider-1",
      "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-415650257-200-uqjyahthzxemyimnjdziyiblbwctvgcu.jpeg",
      "author_is_anonymous": false,
      "author_verified": false,
      "author_is_ai_account": false,
      "author_is_bot": false,
      "text": "This has absolutely nothing to do with Quora, correct?",
      "date": "2024-04-08 19:32:03",
      "upvotes": 16,
      "content_type": "post_comment",
      "is_deleted": false,
      "author_is_space_admin": false,
      "author_is_space_moderator": false,
      "replies": [
        {
          "comment_id": 92090896,
          "url": "https://quorablog.quora.com/New-on-Poe-Creator-monetization-via-price-per-message?comment_id=92090896&comment_type=3",
          "is_reply": true,
          "author_id": 15988276,
          "author_name": "Eivind",
          "author_url": "https://www.quora.com/profile/Eivind-19",
          "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-15988276-200-kwfkpfulhuxszplrabuvtfkvoethqyrb.jpeg",
          "author_is_anonymous": false,
          "author_verified": false,
          "author_is_ai_account": false,
          "author_is_bot": false,
          "text": "I mean, if you judge by the posts here on the official Quora blog — then management has ENTIRELY abandoned Quora, there’s a skeleton-staff left perhaps keeping the servers online. But nothing new is happening.\nInstead LLMs is the latest bandwagon they want in on, and where all the developer-effort is directed.\nDo a count yourself over the last year. You’ll see piles and piles of LLM-related posts, and exceedingly close to nothing at all about Quora.",
          "date": "2024-04-08 19:40:16",
          "upvotes": 18,
          "content_type": "post_comment",
          "is_deleted": false,
          "author_is_space_admin": false,
          "author_is_space_moderator": false,
          "has_more_replies": true,
          "links": []
        }
      ],
      "has_more_replies": false,
      "links": [],
      "images": []
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "sort_by": "recommended",
  "count": 10
}
```
