# Yelp Business Details

Get a Yelp business's full profile by business ID. Returns rating, reviews at each star rating, categories, price, phone, website, address, opening and special hours, amenities, claimed status, owner and menu links. Set include_contacts for email addresses and social profiles.

## Endpoint

```
GET /v1/yelp/business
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
| `business_id` | Yes | Yelp business ID (e.g. `mSMZJj2pFvttWLpcDmgrEA`) |
| `include_contacts` | No | Set to true to add email addresses, phone numbers and social profiles from the business's own website |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `business` | object | The business |
| `business.business_id` | string | Yelp business ID |
| `business.name` | string | Business name |
| `business.slug` | string | Business's Yelp slug, the part of its URL after /biz/ |
| `business.url` | string | Yelp page URL |
| `business.rating` | number | Average star rating, 1 to 5 |
| `business.review_count` | integer | Number of reviews |
| `business.categories` | array | Category names |
| `business.phone_number` | string | Phone number as displayed |
| `business.address` | string | Street address |
| `business.city` | string | City |
| `business.state` | string | State or region code (e.g. `CA`) |
| `business.zipcode` | string | Postal code |
| `business.neighborhoods` | array | Neighborhoods the business is in |
| `business.latitude` | number | Latitude |
| `business.longitude` | number | Longitude |
| `business.amenities` | array | Amenities and attributes listed for the business |
| `business.amenities[].name` | string | Amenity name (e.g. `OutdoorSeating`) |
| `business.amenities[].value` | boolean | Whether the amenity applies |
| `business.hours` | array | Regular opening hours |
| `business.hours[].days` | array | Regular hours for each day of the week |
| `business.hours[].days[].day_of_week_short` | string | Day of the week, short (e.g. `Mon`) |
| `business.hours[].days[].day_of_week` | string | Day of the week (e.g. `Monday`) |
| `business.hours[].days[].regular_hours` | array | Regular opening hours that day |
| `business.primary_photo_url` | string | Main photo URL |
| `business.country` | string | Country code (e.g. `US`) |
| `business.is_claimed` | boolean | Whether the owner has claimed the Yelp page |
| `business.is_closed` | boolean | Whether the business is marked closed |
| `business.street` | string | Street line of the address |
| `business.postal_code` | string | Postal code |
| `business.country_code` | string | Country code (e.g. `US`) |
| `business.address_formatted` | string | Full address on one line |
| `business.website` | string | Business's own website URL |
| `business.domain` | string | Domain of the website |
| `business.category_aliases` | array | Category IDs (e.g. `tradamerican`) |
| `business.category_primary` | string | Main category name |
| `business.price` | string | Price tier as displayed, one to four currency symbols |
| `business.price_level` | integer | Price tier as a number, 1 to 4 |
| `business.claimed` | boolean | Whether the owner has claimed the Yelp page |
| `business.is_claimable` | boolean | Whether Yelp marks the page as claimable |
| `business.is_multi_location` | boolean | Whether the business has more than one location |
| `business.has_storefront` | boolean | Whether the business has a storefront customers can visit |
| `business.description` | string | Short summary of the business |
| `business.business_description` | string | Description written by the business |
| `business.year_established` | integer | Year the business was established |
| `business.specialties` | string | Specialties, as written by the business |
| `business.owner_name` | string | Owner's name |
| `business.owner_role` | string | Owner's role (e.g. `Business Owner`) |
| `business.owner_bio` | string | Owner's bio |
| `business.menu_url` | string | Link to the business's menu |
| `business.yelp_menu_url` | string | Menu page URL on Yelp |
| `business.online_ordering` | boolean | Whether the business takes orders online |
| `business.messaging_enabled` | boolean | Whether the business takes messages on Yelp |
| `business.response_rate` | string | Share of messages answered (e.g. `100%`) |
| `business.response_time` | string | Typical time to answer a message (e.g. `10 minutes`) |
| `business.hours_week` | array | Opening hours for each day of the current week |
| `business.hours_week[].day` | string | Day of the week (e.g. `Mon`) |
| `business.hours_week[].hours` | array | Opening hours that day (e.g. `12:00 PM - 10:00 PM`) |
| `business.hours_week[].special` | boolean | Whether special hours, such as a holiday's, apply that day |
| `business.hours_today` | array | Today's opening hours |
| `business.hours_updated` | string | When the hours were last updated, as displayed (e.g. `Updated 1 month ago`) |
| `business.special_hours` | array | Upcoming special opening hours, such as holidays |
| `business.special_hours[].date` | string | Date the special hours apply (YYYY-MM-DD) |
| `business.special_hours[].holiday` | string | Holiday name, or `Special hours` |
| `business.special_hours[].hours` | array | Opening hours that day, or `Closed` |
| `business.photo_url` | string | Main photo URL |
| `reviews_per_rating` | object | Number of reviews at each star rating |
| `reviews_per_rating.5` | integer | Number of 5-star reviews |
| `reviews_per_rating.4` | integer | Number of 4-star reviews |
| `reviews_per_rating.3` | integer | Number of 3-star reviews |
| `reviews_per_rating.2` | integer | Number of 2-star reviews |
| `reviews_per_rating.1` | integer | Number of 1-star reviews |
| `not_recommended_count` | integer | Number of Yelp's not recommended reviews |
| `claimed_review_count` | integer | Number of reviews stated on the business's profile |
| `business.price_range` | string | Price tier as displayed, one to four currency symbols |
| `business.email` | string | Main email address |
| `business.emails` | array | Email addresses of the business |
| `business.socials` | array | Social media profiles |
| `business.socials[].network` | string | Network (e.g. `instagram`, `facebook`) |
| `business.socials[].url` | string | Profile URL |
| `business.email_details` | array | Email addresses with their type and the page each was found on |
| `business.email_details[].email` | string | Email address |
| `business.email_details[].type` | string | Address type (e.g. `role`, `business`) |
| `business.email_details[].source_url` | string | Page the address was found on |
| `business.website_kind` | string | Kind of website listed (e.g. `own` for the business's own site) |
| `business.phones` | array | Phone numbers with their type and where each was found |
| `business.phones[].number` | string | Phone number in international format (e.g. `+14158359888`) |
| `business.phones[].type` | string | Line type (e.g. `fixed_line_or_mobile`) |
| `business.phones[].source` | string | Where the number was found (e.g. `yelp`) |
| `business.suspected_intermediary` | boolean | Whether the contact details look like an intermediary's rather than the business's |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/yelp/business?business_id=gZz9A8k8ORC_xl0aHxtY4w" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/yelp/business",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"business_id": "gZz9A8k8ORC_xl0aHxtY4w"}
)
print(response.json())
```

## Example Response

```json
{
  "business": {
    "business_id": "gZz9A8k8ORC_xl0aHxtY4w",
    "name": "Monkey Bar",
    "slug": "monkey-bar-new-york-4",
    "url": "https://www.yelp.com/biz/monkey-bar-new-york-4",
    "rating": 4.3,
    "review_count": 595,
    "categories": [
      "American",
      "Bars"
    ],
    "phone_number": "(212) 404-0365",
    "address": "60 E 54th St",
    "city": "New York",
    "state": "NY",
    "zipcode": "10022",
    "neighborhoods": [
      "Midtown East"
    ],
    "latitude": 40.7598899,
    "longitude": -73.9732086,
    "amenities": [
      {
        "name": "GenderNeutralRestrooms",
        "value": true
      },
      {
        "name": "BusinessAcceptsCreditCards",
        "value": true
      }
    ],
    "hours": [
      {
        "days": [
          {
            "day_of_week_short": "Mon",
            "day_of_week": "Monday",
            "regular_hours": [
              "7:00 AM - 10:30 PM"
            ]
          },
          {
            "day_of_week_short": "Tue",
            "day_of_week": "Tuesday",
            "regular_hours": [
              "7:00 AM - 11:00 PM"
            ]
          }
        ]
      }
    ],
    "primary_photo_url": "https://s3-media0.fl.yelpcdn.com/bphoto/im09tWGUi4jzVCaKa0uriw/l.jpg",
    "country": "US",
    "is_claimed": true,
    "is_closed": false,
    "street": "60 E 54th St",
    "postal_code": "10022",
    "country_code": "US",
    "address_formatted": "60 E 54th St, New York, NY 10022",
    "website": "http://www.nycmonkeybar.com",
    "domain": "nycmonkeybar.com",
    "category_aliases": [
      "tradamerican",
      "bars"
    ],
    "category_primary": "American",
    "price": null,
    "price_level": null,
    "claimed": true,
    "is_claimable": false,
    "is_multi_location": true,
    "has_storefront": true,
    "description": "Jazz vibes with truffle monkey bread and prime beef French dip in a playful setting.",
    "business_description": null,
    "year_established": null,
    "specialties": "Born in 1936, Monkey Bar is the heartbeat of Midtown dining with its timeless fare and iconic vibe.",
    "owner_name": null,
    "owner_role": null,
    "owner_bio": null,
    "menu_url": "https://www.nycmonkeybar.com/menus",
    "yelp_menu_url": "https://www.yelp.com/menu/monkey-bar-new-york-4",
    "online_ordering": false,
    "messaging_enabled": false,
    "response_rate": null,
    "response_time": null,
    "hours_week": [
      {
        "day": "Thu",
        "hours": [
          "12:00 PM - 8:00 PM"
        ],
        "special": true
      },
      {
        "day": "Fri",
        "hours": [
          "12:00 PM - 8:00 PM"
        ],
        "special": true
      }
    ],
    "hours_today": [
      "7:00 AM - 11:00 PM"
    ],
    "hours_updated": "Updated a few days ago",
    "special_hours": [
      {
        "date": "2026-12-24",
        "holiday": "Christmas Eve",
        "hours": [
          "12:00 PM - 8:00 PM"
        ]
      },
      {
        "date": "2026-12-25",
        "holiday": "Christmas Day",
        "hours": [
          "12:00 PM - 8:00 PM"
        ]
      }
    ],
    "photo_url": "https://s3-media0.fl.yelpcdn.com/bphoto/im09tWGUi4jzVCaKa0uriw/l.jpg",
    "price_range": null,
    "email": null,
    "emails": null,
    "socials": [],
    "email_details": [],
    "website_kind": null,
    "phones": [],
    "suspected_intermediary": null
  },
  "reviews_per_rating": {
    "5": 361,
    "4": 140,
    "3": 45,
    "2": 27,
    "1": 22
  },
  "not_recommended_count": 0,
  "claimed_review_count": 595
}
```
