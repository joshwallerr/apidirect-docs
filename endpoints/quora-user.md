# Quora User Profile

Get a Quora profile by name, link or user ID. Returns the credential, bio, follower and following counts, answer, question and post counts, content views, join date, work, education and locations, topics they know about and Spaces.

## Endpoint

```
GET /v1/quora/user
```

**Price:** $0.004 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `username` | Yes | Profile name from the profile link (e.g. Adam-DAngelo), the profile link or the numeric user ID |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user_id` | integer | User ID |
| `name` | string | Display name |
| `url` | string | Profile URL |
| `profile_pic_url` | string | Profile photo URL |
| `is_anonymous` | boolean | Whether the account is anonymous |
| `is_verified` | boolean | Whether the account is verified |
| `is_ai_account` | boolean | Whether it is an AI account |
| `is_machine_answer_bot` | boolean | Whether it is an automated answer bot |
| `followers` | integer | Number of followers |
| `credential` | object | Profile credential |
| `credential.text` | string | Credential as displayed |
| `credential.type` | string | Credential type, e.g. `work`, `school`, `location`, `lifeexperience` or `freeform` |
| `credential.credential_id` | integer | Credential ID |
| `biography` | string | Profile biography |
| `following` | integer | Number of people the person follows |
| `answer_count` | integer | Number of answers |
| `question_count` | integer | Number of questions asked |
| `post_count` | integer | Number of posts |
| `content_views` | integer | All-time views of the person's content |
| `answer_views` | integer | All-time views of the person's answers |
| `content_views_last_month` | integer | Views of the person's content in the last month |
| `date_joined` | string | Date and time the person joined (UTC) |
| `top_writer_years` | array | Years the person was a Top Writer |
| `published_in` | array | Publications the person's writing appeared in |
| `prize_winning_answers` | integer | Number of prize-winning answers |
| `award_winning_answers` | integer | Number of award-winning answers |
| `work` | array | Work credentials |
| `work[].text` | string | Credential as displayed |
| `work[].type` | string | Credential type (`work`) |
| `work[].credential_id` | integer | Credential ID |
| `work[].position` | string | Job title |
| `work[].company` | string | Company |
| `work[].start_year` | integer | Start year |
| `work[].current` | boolean | Whether it is current |
| `education` | array | Education credentials |
| `education[].text` | string | Credential as displayed |
| `education[].type` | string | Credential type (`school`) |
| `education[].credential_id` | integer | Credential ID |
| `education[].school` | string | School |
| `education[].degree` | string | Degree |
| `education[].concentration` | string | Field of study |
| `education[].end_year` | integer | End year |
| `locations` | array | Location credentials |
| `locations[].text` | string | Credential as displayed |
| `locations[].type` | string | Credential type (`location`) |
| `locations[].location` | string | Location |
| `locations[].start_year` | integer | Start year |
| `locations[].current` | boolean | Whether it is current |
| `knows_about` | array | Topics the person knows about |
| `knows_about[].topic_id` | integer | Topic ID |
| `knows_about[].name` | string | Topic name |
| `knows_about[].url` | string | Topic URL |
| `knows_about[].followers` | integer | Number of followers |
| `knows_about[].image_url` | string | Topic image URL |
| `knows_about[].answers_by_user` | integer | Number of answers the person wrote in the topic |
| `knows_about[].is_sensitive` | boolean | Whether it is marked sensitive |
| `spaces` | array | Spaces the person contributes to |
| `spaces[].space_id` | integer | Space ID |
| `spaces[].name` | string | Space name |
| `spaces[].url` | string | Space URL |
| `spaces[].icon_url` | string | Space icon URL |
| `spaces[].items_by_user` | integer | Number of items the person posted in the Space |
| `spaces[].user_role` | string | Person's role in the Space: `admin`, `moderator` or `contributor` |
| `spaces_count` | integer | Number of Spaces the person contributes to |
| `is_deceased` | boolean | Whether the person is marked as deceased |
| `is_notable` | boolean | Whether Quora marks the person as notable |
| `is_deactivated` | boolean | Whether the account is deactivated |
| `is_banned` | boolean | Whether the account is banned |
| `bio_links` | array | Links in the biography |
| `bio_links[].text` | string | Link text |
| `bio_links[].url` | string | Linked URL |
| `bio_links[].type` | string | What the link points to, e.g. `url` |
| `bio_images` | array | Images in the biography |
| `bio_images[].url` | string | Image URL |
| `bio_images[].master_url` | string | Original image URL |
| `bio_images[].width` | integer | Width in pixels |
| `bio_images[].height` | integer | Height in pixels |
| `bio_images[].is_sensitive` | boolean | Whether it is marked sensitive |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/user?username=Adam-DAngelo" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/user",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "Adam-DAngelo"}
)
print(response.json())
```

## Example Response

```json
{
  "user_id": 335,
  "name": "Adam D'Angelo",
  "url": "https://www.quora.com/profile/Adam-DAngelo",
  "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-335-200-pdwsbcspdxxmgonnabhpqvynvuwyqigr.jpeg",
  "is_anonymous": false,
  "is_verified": true,
  "is_ai_account": false,
  "is_machine_answer_bot": false,
  "followers": 545859,
  "credential": {
    "text": "Quora Founder",
    "type": "freeform",
    "credential_id": 70297
  },
  "biography": null,
  "following": 700,
  "answer_count": 998,
  "question_count": 1053,
  "post_count": 213,
  "content_views": 42755790,
  "answer_views": 42755790,
  "content_views_last_month": 46447,
  "date_joined": "2009-10-05 23:20:05",
  "top_writer_years": [
    2018,
    2017,
    2016
  ],
  "published_in": [
    "Forbes"
  ],
  "prize_winning_answers": 1,
  "award_winning_answers": 0,
  "work": [
    {
      "text": "CEO at Quora (company)",
      "type": "work",
      "credential_id": 70315,
      "position": "CEO",
      "company": "Quora (company)",
      "start_year": null,
      "current": true
    }
  ],
  "education": [
    {
      "text": "from California Institute of Technology (Caltech)",
      "type": "school",
      "credential_id": 70318,
      "school": "California Institute of Technology (Caltech)",
      "degree": null,
      "concentration": null,
      "end_year": null
    }
  ],
  "locations": [
    {
      "text": "Lives in Mountain View, CA",
      "type": "location",
      "location": "Mountain View, CA",
      "start_year": null,
      "current": true
    }
  ],
  "knows_about": [
    {
      "topic_id": 980,
      "name": "Computer Science",
      "url": "https://www.quora.com/topic/Computer-Science",
      "followers": 12417890,
      "image_url": "https://qph.cf2.quoracdn.net/main-thumb-t-980-100-H0buhDed9OV3rFiJlV9gj5ZOHtCovmDU.jpeg",
      "answers_by_user": 64,
      "is_sensitive": false
    },
    {
      "topic_id": 859,
      "name": "Facebook (company)",
      "url": "https://www.quora.com/topic/Facebook-company",
      "followers": 1167440,
      "image_url": "https://qph.cf2.quoracdn.net/main-thumb-t-859-100-Rv3Rsh1xFlWNvAbMby2aXTpRGEbc29Qj.jpeg",
      "answers_by_user": 62,
      "is_sensitive": false
    }
  ],
  "spaces": [
    {
      "space_id": 1574724,
      "name": "Travel Illustrated",
      "url": "https://travelillustrated.quora.com",
      "icon_url": "https://qph.cf2.quoracdn.net/main-thumb-ti-1574724-200-crkoewlzvvwlavtojjggghimolxpiefg.jpeg",
      "items_by_user": 117,
      "user_role": "admin"
    },
    {
      "space_id": 1577924,
      "name": "San Francisco Bay Area 🌁",
      "url": "https://sfba.quora.com",
      "icon_url": "https://qph.cf2.quoracdn.net/main-thumb-ti-1577924-200-cmxqspyuhukoeibjonfngwfiuzwuxvve.jpeg",
      "items_by_user": 102,
      "user_role": "admin"
    }
  ],
  "spaces_count": 14,
  "is_deceased": false,
  "is_notable": false,
  "is_deactivated": false,
  "is_banned": false,
  "bio_links": [],
  "bio_images": []
}
```
