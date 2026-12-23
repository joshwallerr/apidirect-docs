# Crunchbase Event Details

Get a Crunchbase event by permalink, UUID, URL or name. Returns the dates, venue, location, description, industries, organizers, event and registration links, number of speakers and sponsors, and the first speakers, sponsors, hubs and news.

## Endpoint

```
GET /v1/crunchbase/event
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
| `event` | Yes | Event permalink (e.g. africa-mice-summit-2026), UUID, Crunchbase URL or name |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `ends_on` | string | End date (YYYY-MM-DD) |
| `facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `name` | string | Event name |
| `permalink` | string | Crunchbase permalink |
| `uuid` | string | Crunchbase UUID |
| `url` | string | Crunchbase page URL |
| `image_url` | string | Image URL |
| `short_description` | string | Short description |
| `categories` | array | Industries |
| `categories[].type` | string | `category` |
| `categories[].name` | string | Industry name |
| `categories[].permalink` | string | Crunchbase permalink |
| `categories[].uuid` | string | Crunchbase UUID |
| `categories[].image_url` | string | Image URL |
| `title` | string | Title of the profile page |
| `starts_on` | string | Start date (YYYY-MM-DD) |
| `locations` | array | Location, from city to continent |
| `locations[].type` | string | `location` |
| `locations[].name` | string | Place name |
| `locations[].permalink` | string | Crunchbase permalink |
| `locations[].uuid` | string | Crunchbase UUID |
| `locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `rank_event` | integer | Rank among events (1 is top) |
| `num_sponsors` | integer | Number of sponsors |
| `organizers` | array | Organizers |
| `organizers[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `organizers[].name` | string | Organizer's name |
| `organizers[].permalink` | string | Crunchbase permalink |
| `organizers[].uuid` | string | Crunchbase UUID |
| `organizers[].url` | string | Crunchbase page URL |
| `event_url` | string | Event website URL |
| `registration_url` | string | Registration page URL |
| `event_type` | array | Event types (e.g. `conference`) |
| `location_groups` | array | Regions it belongs to (e.g. `San Francisco Bay Area`) |
| `location_groups[].type` | string | `location` |
| `location_groups[].name` | string | Region name |
| `location_groups[].permalink` | string | Crunchbase permalink |
| `location_groups[].uuid` | string | Crunchbase UUID |
| `location_groups[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `venue_name` | string | Venue name |
| `description` | string | Full description |
| `num_speakers` | integer | Number of speakers |
| `lists` | object | First items of each list on the profile |
| `lists.speakers` | array | Speakers |
| `lists.speakers[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.speakers[].name` | string | Speaker's name |
| `lists.speakers[].permalink` | string | Crunchbase permalink |
| `lists.speakers[].uuid` | string | Crunchbase UUID |
| `lists.speakers[].url` | string | Crunchbase page URL |
| `lists.speakers[].image_url` | string | Image URL |
| `lists.speakers[].primary_job_title` | string | Main job title |
| `lists.speakers[].primary_organization` | object | Organization of the main job |
| `lists.speakers[].primary_organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.speakers[].primary_organization.name` | string | Organization name |
| `lists.speakers[].primary_organization.permalink` | string | Crunchbase permalink |
| `lists.speakers[].primary_organization.uuid` | string | Crunchbase UUID |
| `lists.speakers[].primary_organization.url` | string | Crunchbase page URL |
| `lists.speakers[].primary_organization.image_url` | string | Image URL |
| `lists.sponsors` | array | Sponsors |
| `lists.sponsors[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.sponsors[].name` | string | Sponsor's name |
| `lists.sponsors[].permalink` | string | Crunchbase permalink |
| `lists.sponsors[].uuid` | string | Crunchbase UUID |
| `lists.sponsors[].url` | string | Crunchbase page URL |
| `lists.sponsors[].image_url` | string | Image URL |
| `lists.sponsors[].short_description` | string | Short description |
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
| `lists.news_and_activity.items[].activity_properties.author_name` | string | Author's name |
| `lists.news_and_activity.items[].activity_properties.url` | string | Article URL |
| `lists.news_and_activity.items[].activity_properties.thumbnail` | string | Thumbnail image URL |
| `lists.news_and_activity.items[].activity_properties.title` | string | Article headline |
| `lists.news_and_activity.items[].activity_properties.publisher` | string | Publisher |
| `lists.news_and_activity.items[].activity_date` | string | Date of the item (YYYY-MM-DD) |
| `lists.hubs_featuring` | array | Hubs that feature it |
| `lists.hubs_featuring[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.hubs_featuring[].name` | string | Hub name |
| `lists.hubs_featuring[].permalink` | string | Crunchbase permalink |
| `lists.hubs_featuring[].uuid` | string | Crunchbase UUID |
| `lists.hubs_featuring[].url` | string | Crunchbase page URL |
| `lists.hubs_featuring[].image_url` | string | Image URL |
| `lists.hubs_featuring[].rank_hub` | integer | Rank among hubs (1 is top) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/event?event=africa-mice-summit-2026" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/event",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"event": "africa-mice-summit-2026"}
)
print(response.json())
```

## Example Response

```json
{
  "ends_on": "2026-12-02",
  "facet_ids": [
    "rank"
  ],
  "type": "event",
  "name": "Africa MICE Summit 2026",
  "permalink": "africa-mice-summit-2026",
  "uuid": "acbd0ec9-4483-4364-bda4-d22acebe87e3",
  "url": "https://www.crunchbase.com/event/africa-mice-summit-2026",
  "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/aae86bb69f484b70b15b15aaa63363d2",
  "short_description": "Building Africa's Business Events Ecosystem for Trade, Investment and Innovation",
  "categories": [
    {
      "type": "category",
      "name": "Events",
      "permalink": "events",
      "uuid": "d4a7bfe6-59ed-ae17-e043-1a7415745a0e",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/4935543a82d34d6f82df08a74c1751f4"
    },
    {
      "type": "category",
      "name": "Hospitality",
      "permalink": "hospitality",
      "uuid": "e7d8b7ca-c72b-7793-5a6d-2801f6a0e8ee",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/3e2f9230b9fb42bc8fe050c1baf72d19"
    }
  ],
  "title": "Africa MICE Summit 2026 - 2026-11-29",
  "starts_on": "2026-11-29",
  "locations": [
    {
      "type": "location",
      "name": "Mombasa",
      "permalink": "mombasa-coast",
      "uuid": "3e80df7f-ce73-0f84-0e3f-ebac217a8528",
      "location_type": "city"
    },
    {
      "type": "location",
      "name": "Coast",
      "permalink": "coast-kenya",
      "uuid": "07e90de4-0ebf-f9de-2da4-f3c279e4da21",
      "location_type": "region"
    }
  ],
  "rank_event": 466,
  "num_sponsors": 1,
  "organizers": [
    {
      "type": "person",
      "name": "Kezy Mukiri",
      "permalink": "kezy-mukiri",
      "uuid": "cf1799cf-546c-470c-a6a3-3b3df27ba996",
      "url": "https://www.crunchbase.com/person/kezy-mukiri"
    }
  ],
  "event_url": "https://dramacool9.vg/",
  "registration_url": "https://dramacool9.vg/",
  "event_type": [
    "conference"
  ],
  "location_groups": [
    {
      "type": "location",
      "name": "Europe, Middle East, and Africa (EMEA)",
      "permalink": "europe-middle-east-africa-emea",
      "uuid": "4e8be435-c63a-4aff-8a2f-44a880d9c341",
      "location_type": "group"
    }
  ],
  "venue_name": "Tembo International Convention Centre",
  "description": "The Africa MICE Summit is a premier learning and networking platform dedicated to advancing the Meetings, Incentives, Conferences and Exhibitions (MICE) Industry across Africa",
  "num_speakers": 7,
  "lists": {
    "speakers": [
      {
        "type": "person",
        "name": "Carina Bauer",
        "permalink": "carina-bauer",
        "uuid": "9640e0eb-27ed-441c-aff6-91f03051b762",
        "url": "https://www.crunchbase.com/person/carina-bauer",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/aj7d8herypr7kmtaj2ad",
        "primary_job_title": "CEO",
        "primary_organization": {
          "type": "organization",
          "name": "IMEX Group",
          "permalink": "imex-group",
          "uuid": "95142b55-071f-4076-b256-2ae59de287f7",
          "url": "https://www.crunchbase.com/organization/imex-group",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/jsrxikrc7ygc9ak7nke3"
        }
      },
      {
        "type": "person",
        "name": "Håvar Bauck",
        "permalink": "havar-bauck",
        "uuid": "501e80d5-b976-33e1-aac4-e6263c7e71ab",
        "url": "https://www.crunchbase.com/person/havar-bauck",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/goqtuxtdasehyfy0g6x8",
        "primary_job_title": "Co-CEO and Founder",
        "primary_organization": {
          "type": "organization",
          "name": "HotelOnline",
          "permalink": "hotelonline",
          "uuid": "8000e581-34f4-6074-759d-2752adfab394",
          "url": "https://www.crunchbase.com/organization/hotelonline",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/3377162df6ee420ea2d776ee937676fa"
        }
      }
    ],
    "sponsors": [
      {
        "type": "organization",
        "name": "HotelOnline",
        "permalink": "hotelonline",
        "uuid": "8000e581-34f4-6074-759d-2752adfab394",
        "url": "https://www.crunchbase.com/organization/hotelonline",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/3377162df6ee420ea2d776ee937676fa",
        "short_description": "HotelOnline travel technology and hospitality SaaS company."
      }
    ],
    "news_and_activity": {
      "count": 4,
      "items": [
        {
          "type": "press_reference",
          "name": "Kenya wins big as Vipingo Ridge named Africa’s Best Golf Real Estate Venue 2026",
          "uuid": "34a13bd7-c176-48ea-9683-58e4db668295",
          "activity_entities": [
            {
              "type": "event",
              "name": "Africa MICE Summit 2026",
              "permalink": "africa-mice-summit-2026",
              "uuid": "acbd0ec9-4483-4364-bda4-d22acebe87e3",
              "url": "https://www.crunchbase.com/event/africa-mice-summit-2026",
              "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/aae86bb69f484b70b15b15aaa63363d2"
            }
          ],
          "activity_properties": {
            "author_name": "KBC Digital",
            "url": "https://www.kbc.co.ke/kenya-wins-big-as-vipingo-ridge-named-africas-best-golf-real-estate-venue-2026/",
            "thumbnail": "https://www.kbc.co.ke/wp-content/uploads/2026/11/IMG-20261110-WA0002-860x484.jpg",
            "title": "Kenya wins big as Vipingo Ridge named Africa’s Best Golf Real Estate Venue 2026",
            "publisher": "Kenya Broadcasting Corporation"
          },
          "activity_date": "2026-11-10"
        }
      ]
    },
    "hubs_featuring": [
      {
        "type": "hub",
        "name": "Travel Companies With Less Than $500M in Revenue (Top 10K)",
        "permalink": "travel-companies-less-than-500m-in-revenue",
        "uuid": "78f588eb-6bd8-4c2b-9602-3be0bc8812a5",
        "url": "https://www.crunchbase.com/hub/travel-companies-less-than-500m-in-revenue",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/iszrtncgcdshl5ftfgze",
        "rank_hub": 15599
      },
      {
        "type": "hub",
        "name": "Africa Events Companies",
        "permalink": "africa-events-companies",
        "uuid": "745ba0dd-ce35-4d23-9efb-7c00757265ba",
        "url": "https://www.crunchbase.com/hub/africa-events-companies",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/yzlzhjqpparamrswaqa1",
        "rank_hub": 16617
      }
    ]
  }
}
```
