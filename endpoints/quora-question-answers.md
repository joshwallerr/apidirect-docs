# Quora Question Answers

Get the answers to a Quora question in full, in recommended, most upvoted or newest order. Returns each answer's text, links, images, author and credential, upvotes, views, shares, comment count and date. Choose the question's own answers or all related answers.

## Endpoint

```
GET /v1/quora/question/answers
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
| `url` | Yes | Question link (e.g. https://www.quora.com/What-is-it-like-to-work-at-SpaceX), slug or numeric question ID |
| `sort_by` | No | Sort order: recommended (default), most_upvoted, newest |
| `filter` | No | Answers to include when sort_by is recommended; all_related adds answers to related and merged questions: all_related (default), answers |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 42 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `inline_related_questions` | array | Related questions shown between the answers |
| `inline_related_questions[].question_id` | integer | Question ID |
| `inline_related_questions[].title` | string | Question title |
| `inline_related_questions[].url` | string | Question URL |
| `inline_related_questions[].slug` | string | Question slug, the part of its URL after quora.com/ |
| `answers` | array | Array of answers |
| `answers[].answer_id` | integer | Answer ID |
| `answers[].url` | string | Answer URL |
| `answers[].relation` | string | How the answer relates to the question: `direct`, `equivalent` (answers a merged question), `related` (answers a related question) or `ai_answer` |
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
| `answers[].author_credential.position` | string | Job title |
| `answers[].author_credential.company` | string | Company |
| `answers[].author_credential.start_year` | integer | Start year |
| `answers[].author_credential.end_year` | integer | End year |
| `answers[].author_credential.current` | boolean | Whether it is current |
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
| `answers[].credibility_facts` | array | Credibility facts shown with the answer |
| `answers[].credibility_facts[].publishers` | array | Publications that featured the answer |
| `answers[].credibility_facts[].publisher_urls` | array | Links to the answer on those publications |
| `answers[].credibility_facts[].voter_credentials` | array | Credentials of notable upvoters |
| `answers[].credibility_facts[].voter_views` | integer | Total views of the author's answers |
| `answers[].credibility_facts[].voter_answers` | integer | Number of answers the author has written |
| `answers[].credibility_facts[].voters` | array | Notable upvoters |
| `answers[].credibility_facts[].voters[].user_id` | integer | User ID |
| `answers[].credibility_facts[].voters[].name` | string | Display name |
| `answers[].credibility_facts[].voters[].url` | string | Profile URL |
| `answers[].credibility_facts[].voters[].is_anonymous` | boolean | Whether the account is anonymous |
| `answers[].position` | integer | Position in the answer list |
| `answers[].url_on_original_question` | string | URL of the answer on the question it was written for |
| `answers[].answered_question` | object | Question it answers, for merged and related answers |
| `answers[].answered_question.question_id` | integer | Question ID |
| `answers[].author_credential.school` | string | School |
| `answers[].author_credential.degree` | string | Degree |
| `answers[].author_credential.concentration` | string | Field of study |
| `question_id` | integer | Question ID |
| `slug` | string | Question slug, the part of its URL after quora.com/ |
| `has_next_page` | boolean | Whether more results are available |
| `answer_count` | integer | Number of answers |
| `listed_answer_count` | integer | Number of answers listed on the question page |
| `answer_count_header` | integer | Answer count shown above the answer list |
| `collapsed_answers` | integer | Number of collapsed answers |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `filter` | string | Filter used |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/question/answers?url=414400" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/question/answers",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "414400"}
)
print(response.json())
```

## Example Response

```json
{
  "inline_related_questions": [
    {
      "question_id": 18151285,
      "title": "If you are an engineer at SpaceX, can you approach Elon and talk?",
      "url": "https://www.quora.com/If-you-are-an-engineer-at-SpaceX-can-you-approach-Elon-and-talk",
      "slug": "If-you-are-an-engineer-at-SpaceX-can-you-approach-Elon-and-talk"
    },
    {
      "question_id": 24046823,
      "title": "Why do you want to work at SpaceX?",
      "url": "https://www.quora.com/Why-do-you-want-to-work-at-SpaceX",
      "slug": "Why-do-you-want-to-work-at-SpaceX"
    }
  ],
  "answers": [
    {
      "answer_id": 16063765,
      "url": "https://www.quora.com/What-are-some-interesting-facts-about-working-at-SpaceX/answer/Josh-Boehm",
      "relation": "related",
      "question": {
        "question_id": 3176887,
        "title": "What are some interesting facts about working at SpaceX?",
        "url": "https://www.quora.com/What-are-some-interesting-facts-about-working-at-SpaceX",
        "slug": "What-are-some-interesting-facts-about-working-at-SpaceX",
        "answer_count": 5
      },
      "author_id": 98865892,
      "author_name": "Josh Boehm",
      "author_url": "https://www.quora.com/profile/Josh-Boehm",
      "author_avatar": "https://qph.cf2.quoracdn.net/main-thumb-98865892-200-yrualoxybidiptmpgdiezbjbjloiabjj.jpeg",
      "author_is_anonymous": false,
      "author_verified": false,
      "author_is_ai_account": false,
      "author_is_bot": false,
      "author_credential": {
        "text": "Former SpaceX Employee, collaborated with Tesla, Co-Founder of Cyph.com",
        "type": "freeform",
        "credential_id": 556797,
        "position": null,
        "company": null,
        "start_year": null,
        "end_year": null,
        "current": null,
        "school": null,
        "degree": null,
        "concentration": null
      },
      "text": "There's free coffee, froyo, and an in-office masseuse. \nIt has its own restaurant (Elon refuses to let anyone call it a cafeteria) called the Lunch Pad. Get it? Haaa! Food is $3-5\nThere's cool furniture and artwork made from not-for-flight parts.\nSince a rocket is so similar to an ICBM, they are considered munitions according to International Traffic in Arms Regulations, and thus we can only hire and work with US citizens.\nAs an employee you can pretty much go to any part of the factory and get…",
      "links": [
        {
          "text": "International Traffic in Arms Regulations",
          "url": "https://en.wikipedia.org/wiki/International_Traffic_in_Arms_Regulations",
          "type": "url"
        },
        {
          "text": "It is said that near his cubicle, Elon Musk has two giant posters of Mars - a before, and after scenario, once he's colonized the planet. Does anyone have a photo?",
          "url": "https://www.quora.com/It-is-said-that-near-his-cubicle-Elon-Musk-has-two-giant-posters-of-Mars-a-before-and-after-scenario-once-hes-colonized-the-planet-Does-anyone-have-a-photo",
          "type": "question"
        }
      ],
      "images": [
        {
          "url": "https://qph.cf2.quoracdn.net/main-qimg-da9eff2f26ab0fa86069a9045fc67baa-lq",
          "master_url": "https://qph.cf2.quoracdn.net/main-qimg-8b53a9854c039155c4804077d730ec79-c",
          "width": 1000,
          "height": 667,
          "caption": null,
          "is_sensitive": false
        },
        {
          "url": "https://qph.cf2.quoracdn.net/main-qimg-6ed19b6232e1dcb385f24fb238f93d1b-pjlq",
          "master_url": "https://qph.cf2.quoracdn.net/main-qimg-57ea2f9e0b806f85973a90de45c24071",
          "width": 960,
          "height": 540,
          "caption": null,
          "is_sensitive": false
        }
      ],
      "embeds": [],
      "date": "2015-10-06 11:30:37",
      "updated_at": "2015-10-18 06:20:57",
      "upvotes": 6879,
      "views": 351753,
      "shares": 77,
      "comments": 55,
      "requesters": 0,
      "is_ai_answer": false,
      "is_short_content": false,
      "is_translated": false,
      "is_comments_disabled": false,
      "access": "free",
      "not_for_reproduction": true,
      "credibility_facts": [
        {
          "publishers": [],
          "publisher_urls": [],
          "voter_credentials": [],
          "voter_views": 4544393,
          "voter_answers": 174,
          "voters": []
        }
      ],
      "position": 25,
      "url_on_original_question": null,
      "answered_question": {
        "question_id": 3176887
      }
    }
  ],
  "question_id": 414400,
  "slug": "What-is-it-like-to-work-at-SpaceX",
  "has_next_page": true,
  "answer_count": 17,
  "listed_answer_count": 15,
  "answer_count_header": 17,
  "collapsed_answers": 0,
  "sort_by": "recommended",
  "pages": 1,
  "filter": "all_related",
  "count": 42
}
```
