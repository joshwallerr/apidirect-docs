# Quora Answer Details

Get a single Quora answer by link or ID. Returns the full text, links, images, author and credential, upvotes, views, shares, comment count, the people who requested it, credibility facts and its question.

## Endpoint

```
GET /v1/quora/answer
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
| `url` | Yes | Answer link (e.g. https://www.quora.com/What-is-it-like-to-work-at-SpaceX/answer/Josh-Boehm) or numeric answer ID |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `answer_id` | integer | Answer ID |
| `url` | string | Answer URL |
| `question` | object | Question the answer is on |
| `question.question_id` | integer | Question ID |
| `question.title` | string | Question title |
| `question.url` | string | Question URL |
| `question.slug` | string | Question slug, the part of its URL after quora.com/ |
| `question.answer_count` | integer | Number of answers |
| `author_id` | integer | Author's user ID |
| `author_name` | string | Author's display name |
| `author_url` | string | Author's profile URL |
| `author_avatar` | string | Author's photo URL |
| `author_is_anonymous` | boolean | Whether the author is anonymous |
| `author_verified` | boolean | Whether the author is verified |
| `author_is_ai_account` | boolean | Whether the author is an AI account |
| `author_is_bot` | boolean | Whether the author is an automated answer bot |
| `author_credential` | object | Credential shown with the author's name |
| `author_credential.text` | string | Credential as displayed |
| `author_credential.type` | string | Credential type, e.g. `work`, `school`, `location`, `lifeexperience` or `freeform` |
| `author_credential.credential_id` | integer | Credential ID |
| `author_credential.position` | string | Job title |
| `author_credential.company` | string | Company |
| `author_credential.start_year` | integer | Start year |
| `author_credential.end_year` | integer | End year |
| `author_credential.current` | boolean | Whether it is current |
| `text` | string | Text content |
| `links` | array | Links in the text |
| `links[].text` | string | Link text |
| `links[].url` | string | Linked URL |
| `links[].type` | string | What the link points to, e.g. `url`, `user`, `topic`, `question`, `answer`, `tribe` or `tribe_item` |
| `images` | array | Images in the text |
| `images[].url` | string | Image URL |
| `images[].master_url` | string | Original image URL |
| `images[].width` | integer | Width in pixels |
| `images[].height` | integer | Height in pixels |
| `images[].caption` | string | Image caption |
| `images[].is_sensitive` | boolean | Whether it is marked sensitive |
| `embeds` | array | Embedded links and videos |
| `embeds[].type` | string | Embed type, e.g. `hyperlink_embed` or `yt-embed` |
| `embeds[].url` | string | Embedded URL |
| `embeds[].title` | string | Title of the embedded page |
| `embeds[].snippet` | string | Snippet of the embedded page |
| `embeds[].image_url` | string | Preview image URL |
| `date` | string | Date and time posted (UTC) |
| `updated_at` | string | Date and time last edited (UTC) |
| `upvotes` | integer | Number of upvotes |
| `views` | integer | Number of views |
| `shares` | integer | Number of shares |
| `comments` | integer | Number of comments |
| `requesters` | integer | Number of people who requested the answer |
| `is_ai_answer` | boolean | Whether it is an AI-generated answer |
| `is_translated` | boolean | Whether it is a translation |
| `is_comments_disabled` | boolean | Whether comments are turned off |
| `access` | string | Access setting, e.g. `free` or `smart_distribution` |
| `not_for_reproduction` | boolean | Whether the author marked it not for reproduction |
| `url_on_original_question` | string | URL of the answer on the question it was written for |
| `credibility_facts` | array | Credibility facts shown with the answer |
| `credibility_facts[].publishers` | array | Publications that featured the answer |
| `credibility_facts[].publisher_urls` | array | Links to the answer on those publications |
| `credibility_facts[].voter_credentials` | array | Credentials of notable upvoters |
| `credibility_facts[].voter_views` | integer | Total views of the author's answers |
| `credibility_facts[].voter_answers` | integer | Number of answers the author has written |
| `credibility_facts[].voters` | array | Notable upvoters |
| `credibility_facts[].voters[].user_id` | integer | User ID |
| `credibility_facts[].voters[].name` | string | Display name |
| `credibility_facts[].voters[].url` | string | Profile URL |
| `credibility_facts[].voters[].is_anonymous` | boolean | Whether the account is anonymous |
| `requested_by` | array | People who requested the answer |
| `requested_by[].user_id` | integer | User ID |
| `requested_by[].name` | string | Display name |
| `requested_by[].url` | string | Profile URL |
| `requested_by[].is_anonymous` | boolean | Whether the account is anonymous |
| `requested_by[].is_machine_answer_bot` | boolean | Whether it is an automated answer bot |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/answer?url=15932040" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/answer",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "15932040"}
)
print(response.json())
```

## Example Response

```json
{
  "answer_id": 15932040,
  "url": "https://www.quora.com/What-is-it-like-to-work-at-SpaceX/answer/Josh-Boehm",
  "question": {
    "question_id": 414400,
    "title": "What is it like to work at SpaceX?",
    "url": "https://www.quora.com/What-is-it-like-to-work-at-SpaceX",
    "slug": "What-is-it-like-to-work-at-SpaceX",
    "answer_count": 17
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
    "text": "former Head of Software Quality Assurance at SpaceX (2012-2015)",
    "type": "work",
    "credential_id": 556806,
    "position": "Head of Software Quality Assurance",
    "company": "SpaceX (company)",
    "start_year": 2012,
    "end_year": 2015,
    "current": false
  },
  "text": "SpaceX has become quite a large organization over the last few years, yet it still maintains a startup mentality and feel to it. Despite its size there's a fairly flat organizational structure. For example, I reported to the CIO, which was only a couple levels down from Elon.\nI actually started out as an intern, and converted to full-time after a year of continuously extending the 3 month program. Even when I was an intern though, I felt like a full part of the company. If you do get hired on fu…",
  "links": [
    {
      "text": "IMDB",
      "url": "http://www.imdb.com/title/tt1228705/trivia?item=tr1378156",
      "type": "url"
    },
    {
      "text": "International Traffic in Arms Regulations",
      "url": "https://en.wikipedia.org/wiki/International_Traffic_in_Arms_Regulations",
      "type": "url"
    }
  ],
  "images": [
    {
      "url": "https://qph.cf2.quoracdn.net/main-qimg-5cd47ea961effd8897a812d1d7d2959f.webp",
      "master_url": "https://qph.cf2.quoracdn.net/main-qimg-5cd47ea961effd8897a812d1d7d2959f-lq",
      "width": 533,
      "height": 347,
      "caption": null,
      "is_sensitive": false
    },
    {
      "url": "https://qph.cf2.quoracdn.net/main-qimg-651aae2794df672d0a2e9a24cc1e858e.webp",
      "master_url": "https://qph.cf2.quoracdn.net/main-qimg-651aae2794df672d0a2e9a24cc1e858e-lq",
      "width": 594,
      "height": 645,
      "caption": null,
      "is_sensitive": false
    }
  ],
  "embeds": [
    {
      "type": "yt-embed",
      "url": "https://youtu.be/EuG2AVFB-g0",
      "title": null,
      "snippet": null,
      "image_url": null
    }
  ],
  "date": "2015-09-30 15:31:46",
  "updated_at": "2015-10-20 05:23:37",
  "upvotes": 2221,
  "views": 213170,
  "shares": 18,
  "comments": 45,
  "requesters": 4,
  "is_ai_answer": false,
  "is_translated": false,
  "is_comments_disabled": false,
  "access": "free",
  "not_for_reproduction": true,
  "url_on_original_question": "https://www.quora.com/What-is-it-like-to-work-at-SpaceX/answer/Josh-Boehm",
  "credibility_facts": [
    {
      "publishers": [],
      "publisher_urls": [],
      "voter_credentials": [
        "former Aerospace Engineer at SpaceX (2008-2019)",
        "former Management  at SpaceX (2005-2011)"
      ],
      "voter_views": null,
      "voter_answers": null,
      "voters": [
        {
          "user_id": 426297909,
          "name": "Craig Meierhenry",
          "url": "https://www.quora.com/profile/Craig-Meierhenry",
          "is_anonymous": false
        },
        {
          "user_id": 71680245,
          "name": "Kenneth Hatter",
          "url": "https://www.quora.com/profile/Kenneth-Hatter",
          "is_anonymous": false
        }
      ]
    },
    {
      "publishers": [
        "HuffPost",
        "Forbes",
        "Apple News"
      ],
      "publisher_urls": [
        "http://www.huffingtonpost.com/entry/working-at-spacex-was-an-incredibly-rewarding-experience_us_5927270ee4b065b396c06b1c",
        "https://www.forbes.com/sites/quora/2017/06/05/what-is-it-like-to-work-at-spacex/#4103413e4634",
        "https://apple.news/Ap7gj_iYLQWeXbuBuhbf9vg"
      ],
      "voter_credentials": [],
      "voter_views": null,
      "voter_answers": null,
      "voters": []
    }
  ],
  "requested_by": [
    {
      "user_id": 129687634,
      "name": "Robert De Bruce",
      "url": "https://www.quora.com/profile/Robert-De-Bruce-1",
      "is_anonymous": false,
      "is_machine_answer_bot": false
    },
    {
      "user_id": 3597795,
      "name": "Thomas Aquinas",
      "url": "https://www.quora.com/profile/Thomas-Aquinas-1",
      "is_anonymous": false,
      "is_machine_answer_bot": false
    }
  ]
}
```
