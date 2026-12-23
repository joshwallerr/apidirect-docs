# Yelp Area Search

Search Yelp businesses for a keyword across a whole city or area, 25 per page. Returns name, rating, review count, price, categories, address, coordinates and distance from the middle of the area for each business.

## Endpoint

```
GET /v1/yelp/businesses/area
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
| `query` | Yes | What to search for: a keyword, service or category (e.g. `pizza`, `plumbers`) |
| `location` | Yes | City and state, or area, to search (e.g. `San Francisco, CA`) |
| `pages` | No | Number of pages to fetch, 1-40 (default: 1). Each page returns up to 25 results |
| `radius_km` | No | Distance around the middle point to search, in km, 1-40 (default: 12) |
| `lat` | No | Latitude of the middle point to search around |
| `lng` | No | Longitude of the middle point to search around |
| `include_details` | No | Set to true to add each business's website, phone, full address, opening hours, claimed status, owner and menu links |
| `include_contacts` | No | Set to true to add each business's email addresses, phone numbers and social profiles, along with the full details |
| `include_owner` | No | Set to true to add the owner's name, role and bio, the year established, specialties and the business's own description |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `businesses` | array | Array of matching businesses |
| `businesses[].business_id` | string | Yelp business ID |
| `businesses[].name` | string | Business name |
| `businesses[].slug` | string | Business's Yelp slug, the part of its URL after /biz/ |
| `businesses[].url` | string | Yelp page URL |
| `businesses[].rating` | number | Average star rating, 1 to 5 |
| `businesses[].review_count` | integer | Number of reviews |
| `businesses[].price` | string | Price tier as displayed, one to four currency symbols |
| `businesses[].price_level` | integer | Price tier as a number, 1 to 4 |
| `businesses[].categories` | array | Category names |
| `businesses[].address` | string | Street address |
| `businesses[].city` | string | City |
| `businesses[].state` | string | State or region code (e.g. `CA`) |
| `businesses[].image_url` | string | Main photo URL |
| `businesses[].category_aliases` | array | Category IDs (e.g. `tradamerican`) |
| `businesses[].latitude` | number | Latitude |
| `businesses[].longitude` | number | Longitude |
| `businesses[].distance_km` | number | Distance from the middle of the search area, in km |
| `location` | string | Echo of the location searched |
| `query` | string | Echo of the search query |
| `businesses[].street` | string | Street line of the address |
| `businesses[].postal_code` | string | Postal code |
| `businesses[].country_code` | string | Country code (e.g. `US`) |
| `businesses[].address_formatted` | string | Full address on one line |
| `businesses[].phone_number` | string | Phone number as displayed |
| `businesses[].phone_tracked` | string | Call tracking number shown on the Yelp page |
| `businesses[].website` | string | Business's own website URL |
| `businesses[].domain` | string | Domain of the website |
| `businesses[].category_primary` | string | Main category name |
| `businesses[].claimed` | boolean | Whether the owner has claimed the Yelp page |
| `businesses[].is_claimable` | boolean | Whether Yelp marks the page as claimable |
| `businesses[].is_closed` | boolean | Whether the business is marked closed |
| `businesses[].is_multi_location` | boolean | Whether the business has more than one location |
| `businesses[].has_storefront` | boolean | Whether the business has a storefront customers can visit |
| `businesses[].description` | string | Short summary of the business |
| `businesses[].business_description` | string | Description written by the business |
| `businesses[].year_established` | integer | Year the business was established |
| `businesses[].specialties` | string | Specialties, as written by the business |
| `businesses[].owner_name` | string | Owner's name |
| `businesses[].owner_role` | string | Owner's role (e.g. `Business Owner`) |
| `businesses[].owner_bio` | string | Owner's bio |
| `businesses[].menu_url` | string | Link to the business's menu |
| `businesses[].yelp_menu_url` | string | Menu page URL on Yelp |
| `businesses[].online_ordering` | boolean | Whether the business takes orders online |
| `businesses[].messaging_enabled` | boolean | Whether the business takes messages on Yelp |
| `businesses[].response_rate` | string | Share of messages answered (e.g. `100%`) |
| `businesses[].response_time` | string | Typical time to answer a message (e.g. `10 minutes`) |
| `businesses[].hours_week` | array | Opening hours for each day of the current week |
| `businesses[].hours_week[].day` | string | Day of the week (e.g. `Mon`) |
| `businesses[].hours_week[].hours` | array | Opening hours that day (e.g. `12:00 PM - 10:00 PM`) |
| `businesses[].hours_week[].special` | boolean | Whether special hours, such as a holiday's, apply that day |
| `businesses[].hours_today` | array | Today's opening hours |
| `businesses[].hours_updated` | string | When the hours were last updated, as displayed (e.g. `Updated 1 month ago`) |
| `businesses[].special_hours` | array | Upcoming special opening hours, such as holidays |
| `businesses[].special_hours[].date` | string | Date the special hours apply (YYYY-MM-DD) |
| `businesses[].special_hours[].holiday` | string | Holiday name, or `Special hours` |
| `businesses[].special_hours[].hours` | array | Opening hours that day, or `Closed` |
| `businesses[].photo_url` | string | Main photo URL |
| `businesses[].email` | string | Main email address |
| `businesses[].emails` | array | Email addresses of the business |
| `businesses[].contact_phones` | array | Phone numbers found on the business's website |
| `businesses[].owner_source_url` | string | Where the owner details were found (e.g. `yelp_owner_profile`) |
| `businesses[].website_kind` | string | Kind of website listed (e.g. `own` for the business's own site) |
| `businesses[].phones` | array | Phone numbers with their type and where each was found |
| `businesses[].phones[].number` | string | Phone number in international format (e.g. `+14158359888`) |
| `businesses[].phones[].type` | string | Line type (e.g. `fixed_line_or_mobile`) |
| `businesses[].phones[].source` | string | Where the number was found (e.g. `yelp`) |
| `businesses[].duplicate_of` | string | Business ID of an earlier result with the same website or phone |
| `businesses[].duplicate_group` | string | Business ID shared by every result with the same website or phone |
| `businesses[].duplicate_reason` | array | What the results share (e.g. `website`) |
| `businesses[].intermediary_signals` | array | Signals behind `suspected_intermediary` (e.g. `shared_website`) |
| `businesses[].suspected_intermediary` | boolean | Whether the contact details look like an intermediary's rather than the business's |
| `businesses[].email_details` | array | Email addresses with their type and the page each was found on |
| `businesses[].email_details[].email` | string | Email address |
| `businesses[].email_details[].type` | string | Address type (e.g. `role`, `business`) |
| `businesses[].email_details[].source_url` | string | Page the address was found on |
| `businesses[].socials` | array | Social media profiles |
| `businesses[].socials[].network` | string | Network (e.g. `instagram`, `facebook`) |
| `businesses[].socials[].url` | string | Profile URL |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/yelp/businesses/area?query=Plumbers&location=San%20Francisco%2C%20CA&pages=1" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/yelp/businesses/area",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "Plumbers", "location": "San Francisco, CA", "pages": "1"}
)
print(response.json())
```

## Example Response

```json
{
  "businesses": [
    {
      "business_id": "_CEdjay2w1sackOjTFBLgQ",
      "name": "Bay Area Plumbing",
      "slug": "bay-area-plumbing-san-francisco",
      "url": "https://www.yelp.com/biz/bay-area-plumbing-san-francisco",
      "rating": 4.8,
      "review_count": 176,
      "price": null,
      "price_level": null,
      "categories": [
        "Plumbing",
        "Water Heater Installation/Repair",
        "Water Purification Services"
      ],
      "address": "335 14th Ave",
      "city": "San Francisco",
      "state": null,
      "image_url": "https://s3-media0.fl.yelpcdn.com/bphoto/UL8HOtvVP129mImCNEsY4w/1000s.jpg",
      "category_aliases": [
        "plumbing",
        "waterheaterinstallrepair",
        "waterpurification"
      ],
      "latitude": 37.78189,
      "longitude": -122.47316,
      "distance_km": 5.08,
      "street": null,
      "postal_code": null,
      "country_code": null,
      "address_formatted": null,
      "phone_number": null,
      "phone_tracked": null,
      "website": null,
      "domain": null,
      "category_primary": null,
      "claimed": null,
      "is_claimable": null,
      "is_closed": null,
      "is_multi_location": null,
      "has_storefront": null,
      "description": null,
      "business_description": null,
      "year_established": null,
      "specialties": null,
      "owner_name": null,
      "owner_role": null,
      "owner_bio": null,
      "menu_url": null,
      "yelp_menu_url": null,
      "online_ordering": null,
      "messaging_enabled": null,
      "response_rate": null,
      "response_time": null,
      "hours_week": [],
      "hours_today": null,
      "hours_updated": null,
      "special_hours": [],
      "photo_url": null,
      "email": null,
      "emails": null,
      "contact_phones": null,
      "owner_source_url": null,
      "website_kind": null,
      "phones": [],
      "duplicate_of": null,
      "duplicate_group": null,
      "duplicate_reason": null,
      "intermediary_signals": null,
      "suspected_intermediary": null,
      "email_details": [],
      "socials": []
    }
  ],
  "location": "San Francisco, CA",
  "query": "Plumbers",
  "pages": 1,
  "count": 25
}
```
