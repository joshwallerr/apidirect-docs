# Quora Question Details

Get a Quora question by link, slug or ID. Returns the title, view count, follower count, answer counts, merged question count, date asked, asker, topics and related questions.

## Endpoint

```
GET /v1/quora/question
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
| `url` | Yes | Question link (e.g. https://www.quora.com/What-is-it-like-to-work-at-SpaceX), slug or numeric question ID |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `question_id` | integer | Question ID |
| `title` | string | Question title |
| `url` | string | Question URL |
| `slug` | string | Question slug, the part of its URL after quora.com/ |
| `answer_count` | integer | Number of answers |
| `listed_answer_count` | integer | Number of answers listed on the question page |
| `all_related_count` | integer | Number of answers under All related, including answers to related and merged questions |
| `followers` | integer | Number of followers |
| `views` | integer | Number of views |
| `merged_question_count` | integer | Number of questions merged into this one |
| `comments` | integer | Number of comments |
| `date` | string | Date and time asked (UTC) |
| `last_followed_at` | string | Date and time someone last followed the question (UTC) |
| `author_id` | integer | Author's user ID |
| `author_name` | string | Author's display name |
| `author_url` | string | Author's profile URL |
| `author_avatar` | string | Author's photo URL |
| `author_is_anonymous` | boolean | Whether the author is anonymous |
| `author_verified` | boolean | Whether the author is verified |
| `author_is_ai_account` | boolean | Whether the author is an AI account |
| `author_is_bot` | boolean | Whether the author is an automated answer bot |
| `is_locked` | boolean | Whether it is locked |
| `is_deleted` | boolean | Whether it was deleted |
| `language` | string | Language code (e.g. `en`) |
| `topics` | array | Topics it is tagged with |
| `topics[].topic_id` | integer | Topic ID |
| `topics[].name` | string | Topic name |
| `topics[].url` | string | Topic URL |
| `related_questions` | array | Related questions shown with the question |
| `related_questions[].question_id` | integer | Question ID |
| `related_questions[].title` | string | Question title |
| `related_questions[].url` | string | Question URL |
| `related_questions[].slug` | string | Question slug, the part of its URL after quora.com/ |
| `related_questions[].views` | integer | Number of views |
| `redirected_from` | object | Question that was requested, when its link leads to this one |
| `redirected_from.question_id` | integer | ID of the requested question |
| `redirected_from.slug` | string | Slug of the requested question |
| `redirected_from.url` | string | URL of the requested question |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/question?url=https%3A%2F%2Fwww.quora.com%2FWhy-do-you-want-to-work-at-SpaceX" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/question",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.quora.com/Why-do-you-want-to-work-at-SpaceX"}
)
print(response.json())
```

## Example Response

```json
{
  "question_id": 24046823,
  "title": "Why do you want to work at SpaceX?",
  "url": "https://www.quora.com/Why-do-you-want-to-work-at-SpaceX",
  "slug": "Why-do-you-want-to-work-at-SpaceX",
  "answer_count": 10,
  "listed_answer_count": 10,
  "all_related_count": 40,
  "followers": 28,
  "views": 29392,
  "merged_question_count": 0,
  "comments": 0,
  "date": "2018-02-12 01:16:53",
  "last_followed_at": "2020-09-06 05:35:41",
  "author_id": 141382325,
  "author_name": "Elliott Esponda",
  "author_url": "https://www.quora.com/profile/Elliott-Esponda",
  "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-141382325-200-tqvdpcrupnhlxrsdyubyuftxemjunxxh.jpeg",
  "author_is_anonymous": false,
  "author_verified": false,
  "author_is_ai_account": false,
  "author_is_bot": false,
  "is_locked": false,
  "is_deleted": false,
  "language": "en",
  "topics": [
    {
      "topic_id": 2629,
      "name": "Space Travel",
      "url": "https://www.quora.com/topic/Space-Travel"
    },
    {
      "topic_id": 3718,
      "name": "Space Exploration",
      "url": "https://www.quora.com/topic/Space-Exploration-1"
    }
  ],
  "related_questions": [
    {
      "question_id": 73108527,
      "title": "Is SpaceX a stressful place to work at?",
      "url": "https://www.quora.com/Is-SpaceX-a-stressful-place-to-work-at",
      "slug": "Is-SpaceX-a-stressful-place-to-work-at",
      "views": 326787
    },
    {
      "question_id": 173730719,
      "title": "Do people regret joining or working for SpaceX, Tesla, or Musk after having worked there for some time? If yes, why?",
      "url": "https://www.quora.com/Do-people-regret-joining-or-working-for-SpaceX-Tesla-or-Musk-after-having-worked-there-for-some-time-If-yes-why",
      "slug": "Do-people-regret-joining-or-working-for-SpaceX-Tesla-or-Musk-after-having-worked-there-for-some-time-If-yes-why",
      "views": 2368
    }
  ],
  "redirected_from": null
}
```
