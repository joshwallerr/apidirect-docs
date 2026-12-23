# Quora User Answers

Get a Quora user's answers in full, newest or most viewed first. Returns each answer's question, text, links, images, upvotes, views, shares, comment count and date.

## Endpoint

```
GET /v1/quora/user/answers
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
| `username` | Yes | Profile name from the profile link (e.g. Adam-DAngelo), the profile link or the numeric user ID |
| `sort_by` | No | Sort order: newest (default), most_viewed |
| `pages` | No | Number of pages to fetch, 1-2 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | object | The person |
| `user.user_id` | integer | User ID |
| `user.name` | string | Display name |
| `user.url` | string | Profile URL |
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
| `answers[].embeds` | array | Embedded links and videos |
| `answers[].embeds[].type` | string | Embed type, e.g. `hyperlink_embed` or `yt-embed` |
| `answers[].embeds[].url` | string | Embedded URL |
| `answers[].embeds[].title` | string | Title of the embedded page |
| `answers[].embeds[].snippet` | string | Snippet of the embedded page |
| `answers[].embeds[].image_url` | string | Preview image URL |
| `answers[].space` | object | Space the answer is in |
| `answers[].space.space_id` | integer | Space ID |
| `answers[].space.name` | string | Space name |
| `answers[].space.member_count` | integer | Number of members |
| `answers[].author_credential.location` | string | Location |
| `answers[].author_credential.start_year` | integer | Start year |
| `answers[].author_credential.end_year` | integer | End year |
| `answers[].author_credential.current` | boolean | Whether it is current |
| `answers[].author_credential.school` | string | School |
| `answers[].author_credential.degree` | string | Degree |
| `answers[].author_credential.concentration` | string | Field of study |
| `answers[].author_credential.position` | string | Job title |
| `answers[].author_credential.company` | string | Company |
| `answers[].url_on_original_question` | string | URL of the answer on the question it was written for |
| `has_next_page` | boolean | Whether more results are available |
| `username` | string | Username the request was for |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/user/answers?username=Adam-DAngelo" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/user/answers",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "Adam-DAngelo"}
)
print(response.json())
```

## Example Response

```json
{
  "user": {
    "user_id": 335,
    "name": null,
    "url": null
  },
  "answers": [
    {
      "answer_id": 273271356,
      "url": "https://quoraleadership.quora.com/When-are-you-guys-planning-to-introduce-dark-mode-as-every-other-major-media-app-has-already-done-it-1",
      "question": {
        "question_id": 89413083,
        "title": "When are you guys planning to introduce dark mode, as every other major media app has already done it?",
        "url": "https://quoraleadership.quora.com/When-are-you-guys-planning-to-introduce-dark-mode-as-every-other-major-media-app-has-already-done-it",
        "slug": "When-are-you-guys-planning-to-introduce-dark-mode-as-every-other-major-media-app-has-already-done-it",
        "answer_count": 1
      },
      "author_id": 335,
      "author_name": "Adam D'Angelo",
      "author_url": "https://www.quora.com/profile/Adam-DAngelo",
      "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-335-200-pdwsbcspdxxmgonnabhpqvynvuwyqigr.jpeg",
      "author_is_anonymous": false,
      "author_verified": true,
      "author_is_ai_account": false,
      "author_is_bot": false,
      "author_credential": {
        "text": "Quora Founder",
        "type": "freeform",
        "credential_id": 70297,
        "location": null,
        "start_year": null,
        "end_year": null,
        "current": null,
        "school": null,
        "degree": null,
        "concentration": null,
        "position": null,
        "company": null
      },
      "text": "We support dark mode on all platforms - you can enable it in your settings. If you’re on a mobile app, see:\nAnd if you’re on desktop or mobile web, see:",
      "links": [],
      "images": [],
      "date": "2021-03-30 02:35:58",
      "updated_at": null,
      "upvotes": 137,
      "views": 19454,
      "shares": 3,
      "comments": 4,
      "requesters": 0,
      "is_ai_answer": false,
      "is_short_content": true,
      "is_translated": false,
      "is_comments_disabled": false,
      "access": "free",
      "not_for_reproduction": false,
      "embeds": [
        {
          "type": "hyperlink_embed",
          "url": "https://productupdates.quora.com/Dark-Mode-now-on-the-Quora-app",
          "title": "Dark Mode now on the Quora app",
          "snippet": "Beginning today, we are rolling out dark mode for our Android and iOS apps. Switching to dark mode can be a great way to conserve your battery when using your favorite apps or just make for a more pleasant reading experience at night.\n\nTo turn on dark mode, you simply need to open Quora’s app, click on your profile icon, and tap the lightbulb. You can also navigate to the Settings page to turn on dark mode.\n \nIf you’re interested in dark mode but don’t see this option in your Android or iOS app,…",
          "image_url": "https://qph.cf2.quoracdn.net/main-qimg-e5a1671888a1965867248c865c75149d-pjlq"
        }
      ],
      "space": {
        "space_id": 1921174,
        "name": "Questions for Quora Leadership",
        "member_count": 2408
      },
      "url_on_original_question": null
    }
  ],
  "has_next_page": true,
  "username": "Adam-DAngelo",
  "sort_by": "newest",
  "pages": 1,
  "count": 20
}
```
