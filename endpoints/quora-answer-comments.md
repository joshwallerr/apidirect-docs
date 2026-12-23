# Quora Answer Comments

Get the comments on a Quora answer, in recommended, newest or oldest order. Returns each comment's text, links, author, upvotes and date, with its first replies.

## Endpoint

```
GET /v1/quora/answer/comments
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
| `url` | Yes | Answer link (e.g. https://www.quora.com/What-is-it-like-to-work-at-SpaceX/answer/Josh-Boehm) or numeric answer ID |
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
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `sort_by` | string | Sort order used |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/answer/comments?url=1477743924946626" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/answer/comments",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "1477743924946626"}
)
print(response.json())
```

## Example Response

```json
{
  "target": {
    "type": "answer",
    "id": 1477743924946626
  },
  "comments": [
    {
      "comment_id": 527280246,
      "url": "https://www.quora.com/Is-it-true-that-no-programmers-will-be-needed-within-5-years-due-to-AI/answer/George-Marks-1?comment_id=527280246&comment_type=2",
      "is_reply": false,
      "author_id": 442696828,
      "author_name": "Alex T. Ogichi",
      "author_url": "https://www.quora.com/profile/Alex-T-Ogichi",
      "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-442696828-200-cazshrcxmfiwxhkjmzujmuldivwbomde.jpeg",
      "author_is_anonymous": false,
      "author_verified": false,
      "author_is_ai_account": false,
      "author_is_bot": false,
      "text": "> Typing out code was never the bottleneck; solving the underlying business and architectural problems was. While AI speeds up both, shipping code produced by AI without highly skilled professionals reviewing it is a recipe for disaster. At my company, a midsized firm doing a few hundred million in revenue, heavy AI adoption actually forced us to make our code reviews stricter. After all, how could we protect our systems against subpar code if we did not know how to code at a high level ourselves?",
      "date": "2026-12-02 14:04:51",
      "upvotes": 146,
      "content_type": "answer_comment",
      "is_deleted": false,
      "author_is_space_admin": false,
      "author_is_space_moderator": false,
      "replies": [
        {
          "comment_id": 527514222,
          "url": "https://www.quora.com/Is-it-true-that-no-programmers-will-be-needed-within-5-years-due-to-AI/answer/George-Marks-1?comment_id=527514222&comment_type=2",
          "is_reply": true,
          "author_id": 116745345,
          "author_name": "David Avila",
          "author_url": "https://www.quora.com/profile/David-Avila-16",
          "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-116745345-200-acjlufkqaliztorprtexulqtwzktojed.jpeg",
          "author_is_anonymous": false,
          "author_verified": false,
          "author_is_ai_account": false,
          "author_is_bot": false,
          "text": "This!\nProgramming is easy with AI, architecture is hard, and code review even harder.\nJuniors will be replaced, architects no",
          "date": "2026-12-05 18:33:15",
          "upvotes": 62,
          "content_type": "answer_comment",
          "is_deleted": false,
          "author_is_space_admin": false,
          "author_is_space_moderator": false,
          "has_more_replies": true,
          "links": []
        },
        {
          "comment_id": 527618568,
          "url": "https://www.quora.com/Is-it-true-that-no-programmers-will-be-needed-within-5-years-due-to-AI/answer/George-Marks-1?comment_id=527618568&comment_type=2",
          "is_reply": true,
          "author_id": 45549413,
          "author_name": "Roger Balakrishnan",
          "author_url": "https://www.quora.com/profile/Roger-Balakrishnan-1",
          "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-45549413-200-tqvchgbbonwejixikblwiwxbbdaqeqex.jpeg",
          "author_is_anonymous": false,
          "author_verified": false,
          "author_is_ai_account": false,
          "author_is_bot": false,
          "text": "100% agree, churning out code was never the hard part. I think there are times when ai/SI will give prototype code where it would take days to research solutions but my experience is the code is not if high quality and would only pass SI code review.",
          "date": "2026-12-07 05:21:07",
          "upvotes": 8,
          "content_type": "answer_comment",
          "is_deleted": false,
          "author_is_space_admin": false,
          "author_is_space_moderator": false,
          "has_more_replies": true,
          "links": []
        }
      ],
      "has_more_replies": false
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "sort_by": "recommended",
  "count": 10
}
```
