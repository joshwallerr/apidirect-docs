# Quora Topic Answers

Get the answer feed of a Quora topic. Returns each answer in full with its question, author and credential, text, links, images, upvotes, views, shares, comment count and date.

## Endpoint

```
GET /v1/quora/topic/answers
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
| `topic` | Yes | Topic name from the topic link (e.g. Machine-Learning), the topic link or the numeric topic ID |
| `pages` | No | Number of pages to fetch, 1-2 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `topic` | object | The topic |
| `topic.topic_id` | integer | Topic ID |
| `topic.name` | string | Topic name |
| `topic.url` | string | Topic URL |
| `topic.followers` | integer | Number of followers |
| `answers` | array | Array of answers |
| `answers[].answer_id` | integer | Answer ID |
| `answers[].url` | string | Answer URL |
| `answers[].question` | object | Question the answer is on |
| `answers[].question.question_id` | integer | Question ID |
| `answers[].question.title` | string | Question title |
| `answers[].question.url` | string | Question URL |
| `answers[].question.slug` | string | Question slug, the part of its URL after quora.com/ |
| `answers[].question.answer_count` | integer | Number of answers |
| `answers[].author_id` | integer | Author's user ID |
| `answers[].author_name` | string | Author's display name |
| `answers[].author_url` | string | Author's profile URL |
| `answers[].author_avatar` | string | Author's photo URL |
| `answers[].author_is_anonymous` | boolean | Whether the author is anonymous |
| `answers[].author_verified` | boolean | Whether the author is verified |
| `answers[].author_is_ai_account` | boolean | Whether the author is an AI account |
| `answers[].author_is_bot` | boolean | Whether the author is an automated answer bot |
| `answers[].author_followers` | integer | Number of followers the author has |
| `answers[].author_credential` | object | Credential shown with the author's name |
| `answers[].author_credential.text` | string | Credential as displayed |
| `answers[].author_credential.type` | string | Credential type, e.g. `work`, `school`, `location`, `lifeexperience` or `freeform` |
| `answers[].author_credential.credential_id` | integer | Credential ID |
| `answers[].text` | string | Text content |
| `answers[].links` | array | Links in the text |
| `answers[].links[].text` | string | Link text |
| `answers[].links[].url` | string | Linked URL |
| `answers[].links[].type` | string | What the link points to, e.g. `url`, `user`, `topic`, `question`, `answer`, `tribe` or `tribe_item` |
| `answers[].images` | array | Images in the text |
| `answers[].images[].url` | string | Image URL |
| `answers[].images[].master_url` | string | Original image URL |
| `answers[].images[].width` | integer | Width in pixels |
| `answers[].images[].height` | integer | Height in pixels |
| `answers[].images[].caption` | string | Image caption |
| `answers[].images[].is_sensitive` | boolean | Whether it is marked sensitive |
| `answers[].embeds` | array | Embedded links and videos |
| `answers[].embeds[].type` | string | Embed type, e.g. `hyperlink_embed` or `yt-embed` |
| `answers[].embeds[].url` | string | Embedded URL |
| `answers[].embeds[].title` | string | Title of the embedded page |
| `answers[].embeds[].snippet` | string | Snippet of the embedded page |
| `answers[].embeds[].image_url` | string | Preview image URL |
| `answers[].date` | string | Date and time posted (UTC) |
| `answers[].updated_at` | string | Date and time last edited (UTC) |
| `answers[].upvotes` | integer | Number of upvotes |
| `answers[].views` | integer | Number of views |
| `answers[].shares` | integer | Number of shares |
| `answers[].comments` | integer | Number of comments |
| `answers[].requesters` | integer | Number of people who requested the answer |
| `answers[].is_ai_answer` | boolean | Whether it is an AI-generated answer |
| `answers[].is_short_content` | boolean | Whether it is marked as short content |
| `answers[].is_translated` | boolean | Whether it is a translation |
| `answers[].is_comments_disabled` | boolean | Whether comments are turned off |
| `answers[].access` | string | Access setting, e.g. `free` or `smart_distribution` |
| `answers[].not_for_reproduction` | boolean | Whether the author marked it not for reproduction |
| `answers[].type` | string | Item type, e.g. `answer` |
| `answers[].story_type` | string | Feed story type, e.g. `AnswerFeedStory` or `TribePostItemFeedStory` |
| `answers[].author_credential.position` | string | Job title |
| `answers[].author_credential.company` | string | Company |
| `answers[].author_credential.start_year` | integer | Start year |
| `answers[].author_credential.end_year` | integer | End year |
| `answers[].author_credential.current` | boolean | Whether it is current |
| `answers[].author_credential.school` | string | School |
| `answers[].author_credential.degree` | string | Degree |
| `answers[].author_credential.concentration` | string | Field of study |
| `answers[].author_credential.location` | string | Location |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/topic/answers?topic=Machine-Learning" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/topic/answers",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"topic": "Machine-Learning"}
)
print(response.json())
```

## Example Response

```json
{
  "topic": {
    "topic_id": 948,
    "name": "Machine Learning",
    "url": "https://www.quora.com/topic/Machine-Learning",
    "followers": 2494528
  },
  "answers": [
    {
      "answer_id": 1477743923488349,
      "url": "https://www.quora.com/How-good-do-the-AI-models-have-to-be-for-further-development-to-not-be-meaningful/answer/Damon-Kaswell",
      "question": {
        "question_id": 229472918,
        "title": "How good do the AI models have to be for further development to not be meaningful?",
        "url": "https://www.quora.com/How-good-do-the-AI-models-have-to-be-for-further-development-to-not-be-meaningful",
        "slug": "How-good-do-the-AI-models-have-to-be-for-further-development-to-not-be-meaningful",
        "answer_count": 5
      },
      "author_id": 89328071,
      "author_name": "Damon Kaswell",
      "author_url": "https://www.quora.com/profile/Damon-Kaswell",
      "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-89328071-200-ngefhltyvhhufcacglncyugbtupinuro.jpeg",
      "author_is_anonymous": false,
      "author_verified": false,
      "author_is_ai_account": false,
      "author_is_bot": false,
      "author_followers": 5470,
      "author_credential": {
        "text": "Application Developer at Large Multinational Corporation (2018-present)",
        "type": "work",
        "credential_id": 86604469,
        "position": "Application Developer",
        "company": "Large Multinational Corporation",
        "start_year": 2018,
        "end_year": null,
        "current": true,
        "school": null,
        "degree": null,
        "concentration": null,
        "location": null
      },
      "text": "I don't think that's the right question. A better one would be whether or not we're reaching the point of diminishing returns. And I'm pretty sure we are. In fact, I think we've been there for a while.\nThe first generation of LLMs were… well, they were garbage. They did a decent job of stringing words together into sentences, but very little of value could be gained from interacting with them. They were a neat scientific demo, but that was all.\nThe next generation was a huge leap over the previo…",
      "links": [],
      "images": [
        {
          "url": "https://qph.cf2.quoracdn.net/main-qimg-49eacb5a9641895494f0ac40d12e4bf0",
          "master_url": "https://qph.cf2.quoracdn.net/main-qimg-706f2bb1b2e9e6dd8652509bd531e5a1",
          "width": 1510,
          "height": 832,
          "caption": "Two very similar-looking graph lines. You'd think both look exponential at first.",
          "is_sensitive": false
        },
        {
          "url": "https://qph.cf2.quoracdn.net/main-qimg-b84a7f169820521dd08dd93cfd00b979",
          "master_url": "https://qph.cf2.quoracdn.net/main-qimg-859d77ab09b4f6d6a5d3222b87e8d52b",
          "width": 1127,
          "height": 789,
          "caption": "Zooming out on the graph, it's starting to become apparent that one of those lines isn't actually exponential.",
          "is_sensitive": false
        }
      ],
      "embeds": [],
      "date": "2026-11-09 18:35:00",
      "updated_at": "2026-11-09 21:25:49",
      "upvotes": 428,
      "views": 8329,
      "shares": 2,
      "comments": 53,
      "requesters": 0,
      "is_ai_answer": false,
      "is_short_content": false,
      "is_translated": false,
      "is_comments_disabled": false,
      "access": "free",
      "not_for_reproduction": false,
      "type": "answer",
      "story_type": "AnswerFeedStory"
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 20
}
```
