# Crunchbase Acquisition Details

Get a Crunchbase acquisition by permalink, UUID or URL. Returns the acquirer, the acquired company, deal type, status, what became of the acquired company and news about the deal.

## Endpoint

```
GET /v1/crunchbase/acquisition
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
| `acquisition` | Yes | Acquisition permalink (e.g. airbnb-acquires-gameplanner-ai--303c539e), UUID or Crunchbase URL |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `name` | string | Deal name (e.g. `GamePlanner.AI acquired by Airbnb`) |
| `permalink` | string | Crunchbase permalink |
| `uuid` | string | Crunchbase UUID |
| `url` | string | Crunchbase page URL |
| `image_url` | string | Image URL |
| `rank_acquisition` | integer | Rank among acquisitions (1 is top) |
| `acquirer` | object | Acquiring company |
| `acquirer.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `acquirer.name` | string | Acquiring company's name |
| `acquirer.permalink` | string | Crunchbase permalink |
| `acquirer.uuid` | string | Crunchbase UUID |
| `acquirer.url` | string | Crunchbase page URL |
| `acquirer.image_url` | string | Image URL |
| `acquirer.role` | string | `acquirer` |
| `acquiree` | object | Acquired company |
| `acquiree.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `acquiree.name` | string | Acquired company's name |
| `acquiree.permalink` | string | Crunchbase permalink |
| `acquiree.uuid` | string | Crunchbase UUID |
| `acquiree.url` | string | Crunchbase page URL |
| `acquiree.image_url` | string | Image URL |
| `acquiree.role` | string | `acquiree` |
| `acquisition_type` | string | `acquisition`, `merge`, `acquihire`, `lbo` or `management_buyout` |
| `status` | string | Deal status (e.g. `complete`) |
| `disposition_of_acquired` | string | What became of the acquired company (e.g. `combined`) |
| `lists` | object | First items of each list on the profile |
| `lists.acquiree` | array | Acquired company |
| `lists.acquiree[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.acquiree[].name` | string | Acquired company's name |
| `lists.acquiree[].permalink` | string | Crunchbase permalink |
| `lists.acquiree[].uuid` | string | Crunchbase UUID |
| `lists.acquiree[].url` | string | Crunchbase page URL |
| `lists.acquiree[].image_url` | string | Image URL |
| `lists.acquiree[].short_description` | string | Short description |
| `lists.acquirer` | array | Acquiring company |
| `lists.acquirer[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.acquirer[].name` | string | Acquiring company's name |
| `lists.acquirer[].permalink` | string | Crunchbase permalink |
| `lists.acquirer[].uuid` | string | Crunchbase UUID |
| `lists.acquirer[].url` | string | Crunchbase page URL |
| `lists.acquirer[].image_url` | string | Image URL |
| `lists.acquirer[].short_description` | string | Short description |
| `lists.news_and_activity` | object | News and activity |
| `lists.news_and_activity.count` | integer | Total number of news and activity items |
| `lists.news_and_activity.items` | array | Latest news and activity items |
| `lists.news_and_activity.items[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_and_activity.items[].name` | string | Headline of the article, or name of the record |
| `lists.news_and_activity.items[].uuid` | string | Crunchbase UUID |
| `lists.news_and_activity.items[].activity_entities` | array | Records the item is about |
| `lists.news_and_activity.items[].activity_entities[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_and_activity.items[].activity_entities[].name` | string | Name of the linked record |
| `lists.news_and_activity.items[].activity_entities[].permalink` | string | Crunchbase permalink |
| `lists.news_and_activity.items[].activity_entities[].uuid` | string | Crunchbase UUID |
| `lists.news_and_activity.items[].activity_entities[].url` | string | Crunchbase page URL |
| `lists.news_and_activity.items[].activity_entities[].image_url` | string | Image URL |
| `lists.news_and_activity.items[].activity_properties` | object | Details of the item |
| `lists.news_and_activity.items[].activity_properties.url` | string | Article URL |
| `lists.news_and_activity.items[].activity_properties.title` | string | Article headline |
| `lists.news_and_activity.items[].activity_date` | string | Date of the item (YYYY-MM-DD) |
| `lists.news_and_activity.items[].activity_properties.thumbnail` | string | Thumbnail image URL |
| `lists.news_and_activity.items[].activity_properties.publisher` | string | Publisher |
| `lists.news_and_activity.items[].activity_properties.author_name` | string | Author's name |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/acquisition?acquisition=airbnb-acquires-gameplanner-ai--303c539e" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/acquisition",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"acquisition": "airbnb-acquires-gameplanner-ai--303c539e"}
)
print(response.json())
```

## Example Response

```json
{
  "facet_ids": [
    "rank"
  ],
  "type": "acquisition",
  "name": "GamePlanner.AI acquired by Airbnb",
  "permalink": "airbnb-acquires-gameplanner-ai--303c539e",
  "uuid": "303c539e-07b7-4c1c-a558-72aa9020003f",
  "url": "https://www.crunchbase.com/acquisition/airbnb-acquires-gameplanner-ai--303c539e",
  "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/edypp0t6wvzqang5cj4v",
  "rank_acquisition": 95407,
  "acquirer": {
    "type": "organization",
    "name": "Airbnb",
    "permalink": "airbnb",
    "uuid": "bcb617c3-9e43-d5b0-1d14-82b795f2642f",
    "url": "https://www.crunchbase.com/organization/airbnb",
    "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/bomkrvppqn1pssoqsxqy",
    "role": "acquirer"
  },
  "acquiree": {
    "type": "organization",
    "name": "GamePlanner.AI",
    "permalink": "gameplanner-ai",
    "uuid": "63e189d2-dd1e-4547-bf25-05672331782e",
    "url": "https://www.crunchbase.com/organization/gameplanner-ai",
    "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/edypp0t6wvzqang5cj4v",
    "role": "acquiree"
  },
  "acquisition_type": "acquisition",
  "status": "complete",
  "disposition_of_acquired": "combined",
  "lists": {
    "acquiree": [
      {
        "type": "organization",
        "name": "GamePlanner.AI",
        "permalink": "gameplanner-ai",
        "uuid": "63e189d2-dd1e-4547-bf25-05672331782e",
        "url": "https://www.crunchbase.com/organization/gameplanner-ai",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/edypp0t6wvzqang5cj4v",
        "short_description": "GamePlanner.AI is an AI company focused on collaborative decision making."
      }
    ],
    "acquirer": [
      {
        "type": "organization",
        "name": "Airbnb",
        "permalink": "airbnb",
        "uuid": "bcb617c3-9e43-d5b0-1d14-82b795f2642f",
        "url": "https://www.crunchbase.com/organization/airbnb",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/bomkrvppqn1pssoqsxqy",
        "short_description": "Airbnb is an online community marketplace for people to list, discover, and book accommodations through mobile phones or the Internet."
      }
    ],
    "news_and_activity": {
      "count": 6,
      "items": [
        {
          "type": "press_reference",
          "name": "Airbnb has acquired GamePlanner.AI",
          "uuid": "63304c8d-4085-4d1b-92ee-d45ef1a3a5b1",
          "activity_entities": [
            {
              "type": "acquisition",
              "name": "GamePlanner.AI acquired by Airbnb",
              "permalink": "airbnb-acquires-gameplanner-ai--303c539e",
              "uuid": "303c539e-07b7-4c1c-a558-72aa9020003f",
              "url": "https://www.crunchbase.com/acquisition/airbnb-acquires-gameplanner-ai--303c539e",
              "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/edypp0t6wvzqang5cj4v"
            }
          ],
          "activity_properties": {
            "url": "https://news.airbnb.com/airbnb-has-acquired-gameplanner-ai/",
            "title": "Airbnb has acquired GamePlanner.AI",
            "thumbnail": "https://news.airbnb.com/wp-content/uploads/sites/4/2023/10/Newsroom_Header-EN-US.jpeg?resize=2000%2C1340",
            "publisher": "Airbnb Newsroom",
            "author_name": "Airbnb"
          },
          "activity_date": "2023-11-14"
        },
        {
          "type": "press_reference",
          "name": "Airbnb acquires secretive firm launched by Siri co-founder",
          "uuid": "64a26ae2-9dc3-4dea-9e58-23c0b6c25724",
          "activity_entities": [
            {
              "type": "acquisition",
              "name": "GamePlanner.AI acquired by Airbnb",
              "permalink": "airbnb-acquires-gameplanner-ai--303c539e",
              "uuid": "303c539e-07b7-4c1c-a558-72aa9020003f",
              "url": "https://www.crunchbase.com/acquisition/airbnb-acquires-gameplanner-ai--303c539e",
              "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/edypp0t6wvzqang5cj4v"
            }
          ],
          "activity_properties": {
            "url": "https://techcrunch.com/2023/11/14/airbnb-acquires-secretive-firm-launched-by-siri-co-founder/",
            "title": "Airbnb acquires secretive firm launched by Siri co-founder",
            "thumbnail": "https://techcrunch.com/wp-content/uploads/2019/11/GettyImages-482178514.jpg?w=1390&crop=1",
            "publisher": "TechCrunch",
            "author_name": "Kyle Wiggers"
          },
          "activity_date": "2023-11-14"
        }
      ]
    }
  }
}
```
