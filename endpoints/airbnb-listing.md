# Airbnb Listing Details

Get an Airbnb listing by URL or listing ID. Returns title, property and room type, guest capacity, rating breakdown, description, highlights, amenities, rooms, house rules, images, coordinates and the host's profile.

## Endpoint

```
GET /v1/airbnb/listing
```

**Price:** $0.0075 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Airbnb listing URL or listing ID (e.g. `29587529`) |
| `language` | No | Language of the returned text, as a 2-letter code (e.g. `es`) (default: en) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `listing` | object | The listing |
| `listing.listing_id` | string | Airbnb listing ID |
| `listing.url` | string | Listing page URL |
| `listing.headline` | string | Summary line (e.g. `Rental unit in Lisbon · ★4.7 · 1 bedroom · 2 beds · 1 bath`) |
| `listing.title` | string | Listing title |
| `listing.property_type` | string | Property type (e.g. `Entire rental unit`) |
| `listing.room_type` | string | Room type (e.g. `Entire home/apt`, `Private room`) |
| `listing.max_guests` | integer | Maximum number of guests |
| `listing.is_superhost` | boolean | Whether the listing's host is a Superhost |
| `listing.rating` | number | Average rating out of 5 |
| `listing.review_count` | integer | Number of reviews |
| `listing.rating_breakdown` | object | Average rating in each category |
| `listing.rating_breakdown.accuracy` | number | Accuracy rating out of 5 |
| `listing.rating_breakdown.checkin` | number | Check-in rating out of 5 |
| `listing.rating_breakdown.cleanliness` | number | Cleanliness rating out of 5 |
| `listing.rating_breakdown.communication` | number | Communication rating out of 5 |
| `listing.rating_breakdown.location` | number | Location rating out of 5 |
| `listing.rating_breakdown.value` | number | Value rating out of 5 |
| `listing.city` | string | City the listing is in |
| `listing.neighborhood` | string | Area shown for the listing (e.g. `Misericórdia, Lisbon`) |
| `listing.country_code` | string | Two-letter country code (e.g. `PT`) |
| `listing.latitude` | number | Latitude of the listing |
| `listing.longitude` | number | Longitude of the listing |
| `listing.is_exact_location` | boolean | Whether the coordinates are the exact location |
| `listing.location_summary` | string | Short text about the surrounding area |
| `listing.description` | string | Full description, as HTML |
| `listing.overview` | array | Guest capacity and layout (e.g. `3 guests`, `1 bedroom`) |
| `listing.house_rules` | array | House rules (e.g. `No smoking`) |
| `listing.highlights` | array | Highlights of the listing |
| `listing.highlights[].title` | string | Highlight title |
| `listing.highlights[].body` | string | Highlight text |
| `listing.amenities` | array | Amenities shown on the listing page |
| `listing.amenities[].name` | string | Amenity name (e.g. `Hair dryer`) |
| `listing.amenities[].description` | string | Detail shown under the amenity (e.g. `Sheets provided`) |
| `listing.amenities[].group` | string | Group the amenity is listed under (e.g. `Bathroom`) |
| `listing.amenities[].is_available` | boolean | Whether the listing has the amenity |
| `listing.rooms` | array | Sleeping arrangement by room |
| `listing.rooms[].name` | string | Room name (e.g. `Bedroom`) |
| `listing.rooms[].details` | string | Beds in the room (e.g. `1 double bed`) |
| `listing.images` | array | Image URLs |
| `listing.image_rooms` | array | Room or photo group each image belongs to, in the same order as `images` |
| `listing.image_captions` | array | Caption of each image, in the same order as `images` |
| `listing.image_count` | integer | Number of images |
| `listing.host` | object | The listing's host |
| `listing.host.name` | string | Host's display name |
| `listing.host.host_id` | string | Host ID |
| `listing.host.is_superhost` | boolean | Whether the host is a Superhost |
| `listing.host.is_verified` | boolean | Whether the host is verified |
| `listing.host.rating` | number | Host's average rating out of 5 |
| `listing.host.review_count` | integer | Number of reviews the host has received |
| `listing.host.years_hosting` | integer | Time hosting, in full years |
| `listing.host.months_hosting` | integer | Time hosting, in months |
| `listing.host.response_rate` | string | Host's response rate as displayed (e.g. `100%`) |
| `listing.host.response_time` | string | How quickly the host responds, as displayed (e.g. `Responds within an hour`) |
| `listing.host.about` | string | Text the host wrote about themselves |
| `listing.host.languages` | array | Languages the host speaks |
| `listing.host.highlights` | array | Facts from the host's profile (e.g. `Born in the 80s`) |
| `listing.host.profile_pic_url` | string | Host's profile photo URL |
| `listing.host.cohosts` | array | Array of co-hosts |
| `listing.host.cohosts[].name` | string | Co-host's display name |
| `listing.host.cohosts[].host_id` | string | Co-host ID |
| `listing.host.cohosts[].is_superhost` | boolean | Whether the co-host is a Superhost |
| `listing.host.cohosts[].profile_pic_url` | string | Co-host's profile photo URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/airbnb/listing?url=29587529" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/airbnb/listing",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "29587529"}
)
print(response.json())
```

## Example Response

```json
{
  "listing": {
    "listing_id": "29587529",
    "url": "https://www.airbnb.com/rooms/29587529",
    "headline": "Rental unit in Lisbon · ★4.7 · 1 bedroom · 2 beds · 1 bath",
    "title": "Bairro Alto 3 - In the Heart of Lisbon",
    "property_type": "Entire rental unit",
    "room_type": "Entire home/apt",
    "max_guests": 3,
    "is_superhost": true,
    "rating": 4.7,
    "review_count": 529,
    "rating_breakdown": {
      "accuracy": 4.75,
      "checkin": 4.84,
      "cleanliness": 4.72,
      "communication": 4.9,
      "location": 4.7,
      "value": 4.61
    },
    "city": "Lisbon",
    "neighborhood": "Misericórdia, Lisbon",
    "country_code": "PT",
    "latitude": 38.71337,
    "longitude": -9.14532,
    "is_exact_location": false,
    "location_summary": "After dark, nightlife fills the area, while historic bookshops invite browsing and the riverfront draws walkers to the water.",
    "description": "Discover Lisbon like a real Lisboner. Located in the heart of Bairro Alto, this apartment combines the charm of a Portuguese home with all the modern comforts. Step outside and explore restaurants, viewpoints, historic trams, and vibrant nightlife, all within a few minutes' walk.<br /><br />✓ Bairro Alto<br />✓ Within walking distance of Chiado<br />✓ Tram 28 nearby<br />✓ Restaurants and bars<br />✓ Self check-in<br />✓ Fast wifi<br />✓ Ideal for couples<br /><br /><b>The space</b><br />The ide…",
    "overview": [
      "3 guests",
      "1 bedroom",
      "2 beds",
      "1 bath"
    ],
    "house_rules": [
      "Up to 3 overnight guests",
      "No pets",
      "No smoking"
    ],
    "highlights": [
      {
        "title": "Near Praça Luís de Camões",
        "body": "Praça Luís de Camões is a short walk away, with Chiado and Bairro Alto’s lively streets nearby."
      },
      {
        "title": "Kitchen with in-unit laundry",
        "body": "A full kitchen, dishwasher, and in-unit washer make it easy to handle meals and laundry during your stay."
      }
    ],
    "amenities": [
      {
        "name": "Pack ’n play/Travel crib - available upon request",
        "description": "Sheets provided",
        "group": "Family",
        "is_available": true
      },
      {
        "name": "Standalone high chair - available upon request",
        "description": "With straps/harness",
        "group": "Family",
        "is_available": true
      }
    ],
    "rooms": [
      {
        "name": "Bedroom",
        "details": "1 double bed"
      },
      {
        "name": "Living room",
        "details": "1 sofa bed"
      }
    ],
    "images": [
      "https://a0.muscache.com/im/pictures/f271d774-69ba-4bc0-97b7-9d3ece709d56.jpg",
      "https://a0.muscache.com/im/pictures/b46bb1ca-14cf-474d-b4ee-4ab8dd6fe005.jpg",
      "https://a0.muscache.com/im/pictures/d0a3bfa6-e573-4f13-b98f-802210e50fbb.jpg"
    ],
    "image_rooms": [
      "Living room",
      "Living room",
      "Living room"
    ],
    "image_captions": [
      null,
      null,
      null
    ],
    "image_count": 28,
    "host": {
      "name": "Alexandra - DomuSoul",
      "host_id": "65122532",
      "is_superhost": true,
      "is_verified": true,
      "rating": 4.78,
      "review_count": 9619,
      "years_hosting": 10,
      "months_hosting": 129,
      "response_rate": "100%",
      "response_time": "Responds within an hour",
      "about": "DomuSoul was born from a home and a passion for hosting.\nWhat started with a single apartment has grown into a large team dedicated to creating special stays.\nWe believe that a home can be much more than just a place to sleep.\nThat's why we take care of every detail of our apartments and share with our guests the knowledge and discoveries that make each place special.\nAt DomuSoul, we don't just want to welcome guests. We want to take care of your experience in Portugal.",
      "languages": null,
      "highlights": [
        "My work: tourism",
        "Favorite song in high school: oh pretty woman de Roy Orbison",
        "Business"
      ],
      "profile_pic_url": "https://a0.muscache.com/im/pictures/user/User/original/54ba173c-c725-4a49-9bc5-873ec1b26b13.jpeg",
      "cohosts": [
        {
          "name": "Equipa Alexandra",
          "host_id": "1528317936922465780",
          "is_superhost": false,
          "profile_pic_url": "https://a0.muscache.com/im/pictures/user/User/original/2ef16dcd-8b01-436e-9d2d-f14a82b23613.jpeg?aki_policy=profile_x_medium"
        }
      ]
    }
  }
}
```
