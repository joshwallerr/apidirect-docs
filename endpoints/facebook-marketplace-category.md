# Facebook Marketplace Category Listings

Get the Facebook Marketplace listings of a category in a city, such as vehicles, electronics or property rentals. Returns each listing's title, price, city, date posted, photo and sold or pending status. Filters by price, condition and delivery method.

## Endpoint

```
GET /v1/facebook/marketplace/category
```

**Price:** $0.0075 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `category` | Yes | Marketplace category: apparel, classifieds, electronics, entertainment, family, free, garden, hobbies, home, home_improvements, instruments, pets, property_for_sale, property_rentals, sports, toys, vehicles |
| `location` | No | US metro (albuquerque, anchorage, atlanta, austin, baltimore, boise, boston, buffalo, charlotte, chicago, cincinnati, cleveland, columbus, dallas, denver, detroit, honolulu, houston, indianapolis, jacksonville, kansascity, la, louisville, memphis, miami, milwaukee, minneapolis, nashville, neworleans, nyc, omaha, orlando, philly, phoenix, pittsburgh, portland, raleigh, richmond, saltlakecity, sanantonio, sandiego, sanfrancisco, seattle, stlouis, tampa, tucson, vegas) or the Facebook location ID of any city (e.g. `110843418940484`), from /v1/facebook/locations (default: nyc) |
| `min_price` | No | Lowest price to include |
| `max_price` | No | Highest price to include |
| `condition` | No | Item condition: new, used_like_new, used_good, used_fair |
| `sort_by` | No | Sort order: relevance (default), newest, lowest_price, highest_price, nearest |
| `delivery` | No | Delivery method: local_pickup, shipping |
| `pages` | No | Number of pages to fetch, 1-12 (default: 1). Each page returns up to 24 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `listings` | array | Array of listings |
| `listings[].listing_id` | string | Marketplace listing ID |
| `listings[].title` | string | Listing title |
| `listings[].custom_title` | string | Second title on vehicle and property listings (e.g. `2010 Hyundai genesis coupe 2.0T R-Spec Coupe 2D`) |
| `listings[].subtitles` | array | Extra lines on the listing card, such as a vehicle's mileage (e.g. `120K miles`) |
| `listings[].url` | string | Listing URL |
| `listings[].price` | number | Asking price |
| `listings[].price_text` | string | Asking price as displayed, with its currency symbol |
| `listings[].original_price` | number | Asking price before the seller lowered it |
| `listings[].currency` | string | Currency code of the price (e.g. `USD`) |
| `listings[].city` | string | City the item is in |
| `listings[].state` | string | State or region the item is in, as a code (e.g. `WA`) |
| `listings[].city_id` | string | Facebook location ID of the city |
| `listings[].date` | string | Date and time posted (UTC) |
| `listings[].is_sold` | boolean | Whether the item is sold |
| `listings[].is_pending` | boolean | Whether a sale is pending |
| `listings[].is_live` | boolean | Whether the listing page is still online |
| `listings[].category_id` | string | ID of the listing's Marketplace category |
| `listings[].image_url` | string | Main photo URL |
| `listings[].has_video` | boolean | Whether the listing has a video |
| `listings[].delivery_types` | array | How the item can change hands (e.g. `IN_PERSON`, `PUBLIC_MEETUP`, `DOOR_PICKUP`, `DOOR_DROPOFF`, `SHIPPING_ONSITE`) |
| `location` | string | Name of the location searched |
| `location_id` | string | Facebook location ID of the location searched |
| `currency` | string | Currency code of the listings' prices |
| `category_name` | string | Name of the category (e.g. `Electronics`) |
| `category_id` | string | ID of the category requested |
| `sort_by` | string | Echo of the sort order |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/facebook/marketplace/category?category=electronics&location=nyc" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/facebook/marketplace/category",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"category": "electronics", "location": "nyc"}
)
print(response.json())
```

## Example Response

```json
{
  "listings": [
    {
      "listing_id": "1657149592214565",
      "title": "Apple AirPods 3rd Gen",
      "custom_title": null,
      "subtitles": [],
      "url": "https://www.facebook.com/marketplace/item/1657149592214565/",
      "price": 35.0,
      "price_text": "$35",
      "original_price": null,
      "currency": "USD",
      "city": "Fresh Meadows",
      "state": "NY",
      "city_id": "108424279189115",
      "date": "2026-12-30 01:56:18",
      "is_sold": false,
      "is_pending": false,
      "is_live": true,
      "category_id": "1792291877663080",
      "image_url": "https://scontent-lga3-3.xx.fbcdn.net/v/t39.84726-6/990668203_2095583797727294_1415169810403604682_n.jpg?stp=c0.43.261.261a_dst-jpg_p261x260_tt6&_nc_cat=105&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=92e707&_nc_ohc=kIh84fLDR8EQ7kNvwFa4N0D&_nc_oc=AdqcKConLHqaCudTWOD6VB-HA--5eqaDGFnRjrfkJu5HSkTPhXf79cUmlqd7k7Uceys&_nc_zt=14&_nc_ht=scontent-lga3-3.xx&_nc_gid=BwVrSZb6-aIOdzoiXWC2Ig&_nc_ss=79389&oh=00_AQbrOnmdZTmgJvR9qDg-zrtQjkMuc63rQXJUC8uxa8IYoQ&oe=6B3A6CE8",
      "has_video": false,
      "delivery_types": [
        "IN_PERSON",
        "PUBLIC_MEETUP",
        "DOOR_PICKUP"
      ]
    }
  ],
  "location": "New York, New York",
  "location_id": "108424279189115",
  "currency": "USD",
  "category_name": "Electronics",
  "category_id": "479353692612078",
  "sort_by": "relevance",
  "pages": 1,
  "count": 24
}
```
