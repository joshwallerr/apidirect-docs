# Zillow Agent Profile

Get a Zillow agent's profile by username or profile URL. Returns contact details, license, specialties, languages, service areas, rating, sales counts, price range, homes for sale, sold and for rent, and client reviews.

## Endpoint

```
GET /v1/zillow/agent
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
| `username` | Yes | Agent's Zillow username or profile URL (e.g. `ericbramlett`) |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/request) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `agent` | object | The agent |
| `agent.name` | string | Name of the agent or team |
| `agent.username` | string | Zillow username |
| `agent.business_name` | string | Name of the agent's brokerage |
| `agent.title` | string | Title on the profile (e.g. `Broker/Owner`) |
| `agent.biography` | string | Profile biography, as text or HTML |
| `agent.agent_id` | string | Zillow agent ID |
| `agent.profile_pic_url` | string | Profile photo URL |
| `agent.is_top_agent` | boolean | Whether the agent has Zillow's Top Agent badge |
| `agent.rating` | number | Average rating out of 5 |
| `agent.review_count` | integer | Number of reviews |
| `agent.years_experience` | integer | Number of years of experience |
| `agent.specialties` | array | Specialties (e.g. `Buyer's Agent`, `Relocation`) |
| `agent.website` | string | Website URL |
| `agent.license_number` | string | License number |
| `agent.license_state` | string | 2-letter code of the state that issued the license |
| `agent.license_type` | string | License type (e.g. `agent`) |
| `agent.license_status` | string | License status (e.g. `active`, `expired`) |
| `agent.sales_all_time` | integer | Total number of sales |
| `agent.sales_last_12_months` | integer | Number of sales in the last 12 months |
| `agent.price_range` | string | Range of sale prices as displayed |
| `agent.average_price` | string | Average sale price as displayed |
| `agent.business_city` | string | City of the agent's business |
| `agent.business_state` | string | 2-letter state code of the agent's business |
| `agent.url` | string | Profile page URL |
| `agent.phone_number` | string | Phone number |
| `agent.email` | string | Email address |
| `agent.service_areas` | array | Areas the agent serves |
| `agent.service_areas[].region_id` | integer | Zillow region ID |
| `agent.service_areas[].name` | string | Area name (e.g. `Manor, TX`) |
| `agent.service_areas[].url` | string | Zillow page URL of the area |
| `agent.languages` | array | Languages spoken (e.g. `Spanish`) |
| `for_sale_listings` | array | Homes the agent has for sale |
| `for_sale_listings[].zpid` | string | Zillow property ID (zpid) |
| `for_sale_listings[].url` | string | Property page URL |
| `for_sale_listings[].price` | number | Asking price in US dollars |
| `for_sale_listings[].bedrooms` | integer | Number of bedrooms |
| `for_sale_listings[].bathrooms` | number | Number of bathrooms |
| `for_sale_listings[].home_type` | string | Home type (e.g. `singleFamily`, `condo`, `townhome`) |
| `for_sale_listings[].status` | string | Listing status (e.g. `newConstruction`, or `fsba` for a home for sale by an agent) |
| `for_sale_listings[].address` | string | Street address |
| `for_sale_listings[].city` | string | City |
| `for_sale_listings[].state` | string | 2-letter state code |
| `for_sale_listings[].zipcode` | string | ZIP code |
| `for_sale_listings[].latitude` | number | Latitude |
| `for_sale_listings[].longitude` | number | Longitude |
| `for_sale_listings[].image_url` | string | Main image URL |
| `for_sale_listings[].broker_name` | string | Name of the listing brokerage |
| `sold_listings` | array | Homes sold with the agent representing the buyer or the seller |
| `sold_listings[].zpid` | string | Zillow property ID (zpid) |
| `sold_listings[].url` | string | Property page URL |
| `sold_listings[].sold_date` | string | Date the home was sold |
| `sold_listings[].represented` | string | Side the agent represented (e.g. `Buyer`, `Seller`) |
| `sold_listings[].bedrooms` | integer | Number of bedrooms |
| `sold_listings[].bathrooms` | number | Number of bathrooms |
| `sold_listings[].sqft` | integer | Living area in square feet |
| `sold_listings[].address` | string | Street address |
| `sold_listings[].city` | string | City |
| `sold_listings[].state` | string | 2-letter state code |
| `sold_listings[].latitude` | number | Latitude |
| `sold_listings[].longitude` | number | Longitude |
| `sold_listings[].image_url` | string | Main image URL |
| `sold_listings[].sold_price` | number | Sale price in US dollars |
| `rental_listings` | array | Homes the agent has for rent |
| `rental_listings[].zpid` | string | Zillow property ID (zpid) |
| `rental_listings[].url` | string | Property page URL |
| `rental_listings[].price` | number | Monthly rent in US dollars |
| `rental_listings[].bedrooms` | integer | Number of bedrooms |
| `rental_listings[].bathrooms` | number | Number of bathrooms |
| `rental_listings[].home_type` | string | Home type (e.g. `singleFamily`, `townhome`) |
| `rental_listings[].status` | string | Listing status (e.g. `forRent`) |
| `rental_listings[].address` | string | Street address |
| `rental_listings[].city` | string | City |
| `rental_listings[].state` | string | 2-letter state code |
| `rental_listings[].zipcode` | string | ZIP code |
| `rental_listings[].latitude` | number | Latitude |
| `rental_listings[].longitude` | number | Longitude |
| `rental_listings[].image_url` | string | Main image URL |
| `rental_listings[].broker_name` | string | Name of the listing brokerage |
| `reviews` | array | Client reviews of the agent |
| `reviews[].rating` | number | Star rating, 1 to 5 |
| `reviews[].review_text` | string | Review text |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/agent?username=SproutRealty" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/agent",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "SproutRealty"}
)
print(response.json())
```

## Example Response

```json
{
  "agent": {
    "name": "Sprout Realty",
    "username": "SproutRealty",
    "business_name": "Sprout Realty",
    "title": "Broker",
    "biography": "<p>Sprout Realty is a homegrown Austin brokerage with over 100 agents now servicing the Austin and Dallas Markets.  With over a billion dollar in sales we have the expertise to represent you and your families.</p>\n",
    "agent_id": "X1-ZUx1kddxcxa7ex_17jmc",
    "profile_pic_url": "https://photos.zillowstatic.com/fp/666898dea138c47c6b0f5ddf07079d8a-h_l.jpg",
    "is_top_agent": true,
    "rating": 5,
    "review_count": 433,
    "years_experience": 9,
    "specialties": [
      "Buyer's Agent",
      "Listing Agent",
      "Relocation",
      "Property Management"
    ],
    "website": "https://www.sprouthomes.com",
    "license_number": "9006127",
    "license_state": "TX",
    "license_type": "agent",
    "license_status": "active",
    "sales_all_time": 1173,
    "sales_last_12_months": 124,
    "price_range": "$20K-$441M",
    "average_price": "$1.6M",
    "business_city": "Austin",
    "business_state": "TX",
    "url": "https://www.zillow.com/profile/SproutRealty/",
    "phone_number": "(512) 770-6526",
    "email": "barrett@sprouthomes.com",
    "service_areas": [
      {
        "region_id": 1440,
        "name": "Travis County, TX",
        "url": "https://www.zillow.com/travis-county-tx/"
      },
      {
        "region_id": 2164,
        "name": "Caldwell County, TX",
        "url": "https://www.zillow.com/caldwell-county-tx/"
      }
    ],
    "languages": [
      "Spanish",
      "Russian"
    ]
  },
  "for_sale_listings": [
    {
      "zpid": "2065611021",
      "url": "https://www.zillow.com/homedetails/1795-Scull-Rd-San-Marcos-TX-78666/2065611021_zpid/",
      "price": 850000,
      "bedrooms": 4,
      "bathrooms": 5,
      "home_type": "singleFamily",
      "status": "newConstruction",
      "address": "1795 Scull Rd, San Marcos, TX 78666",
      "city": "San Marcos",
      "state": "TX",
      "zipcode": "78666",
      "latitude": 29.845045,
      "longitude": -97.88008,
      "image_url": "https://photos.zillowstatic.com/fp/592b4ec08a28e60ed66d9ac33ef2e169-a_a.jpg",
      "broker_name": "Sprout Realty"
    },
    {
      "zpid": "125917326",
      "url": "https://www.zillow.com/homedetails/20811-Greenpark-Dr-Lago-Vista-TX-78645/125917326_zpid/",
      "price": 850000,
      "bedrooms": 3,
      "bathrooms": 4,
      "home_type": "singleFamily",
      "status": "newConstruction",
      "address": "20811 Greenpark Dr, Lago Vista, TX 78645",
      "city": "Lago Vista",
      "state": "TX",
      "zipcode": "78645",
      "latitude": 30.437302,
      "longitude": -98.00282,
      "image_url": "https://photos.zillowstatic.com/fp/6a4357c305b41d8cf9530b1ea3b83d64-a_a.jpg",
      "broker_name": "Sprout Realty"
    }
  ],
  "sold_listings": [
    {
      "zpid": "29465925",
      "url": "https://www.zillow.com/homedetails/2303-Webberwood-Dr-Webberville-TX-78621/29465925_zpid/",
      "sold_date": "2026-12-23",
      "represented": "Buyer",
      "bedrooms": 4,
      "bathrooms": 3,
      "sqft": 2016,
      "address": "2303 Webberwood Dr, Webberville, TX, 78621",
      "city": "Webberville",
      "state": "TX",
      "latitude": 30.215162,
      "longitude": -97.49188,
      "image_url": "https://photos.zillowstatic.com/fp/2cc0f5c64f30732569d11482be97460c-p_b.jpg",
      "sold_price": null
    },
    {
      "zpid": "29453067",
      "url": "https://www.zillow.com/homedetails/1113-Orchard-Park-Cir-Pflugerville-TX-78660/29453067_zpid/",
      "sold_date": "2026-11-06",
      "represented": "Buyer",
      "bedrooms": 3,
      "bathrooms": 3,
      "sqft": 1221,
      "address": "1113 Orchard Park Cir, Pflugerville, TX, 78660",
      "city": "Pflugerville",
      "state": "TX",
      "latitude": 30.453455,
      "longitude": -97.6484,
      "image_url": "https://photos.zillowstatic.com/fp/bdc564c62562617a99c23a3fab6df8d9-p_b.jpg",
      "sold_price": null
    }
  ],
  "rental_listings": [
    {
      "zpid": "29600495",
      "url": "https://www.zillow.com/homedetails/1610-Juniper-Ridge-Loop-Cedar-Park-TX-78613/29600495_zpid/",
      "price": 2995,
      "bedrooms": 4,
      "bathrooms": 3,
      "home_type": "singleFamily",
      "status": "forRent",
      "address": "1610 Juniper Ridge Loop, Cedar Park, TX 78613",
      "city": "Cedar Park",
      "state": "TX",
      "zipcode": "78613",
      "latitude": 30.482666,
      "longitude": -97.83585,
      "image_url": "https://photos.zillowstatic.com/fp/90ac2852c09a0ae60ea89c0e422a74a9-a_a.jpg",
      "broker_name": "Sprout Realty"
    },
    {
      "zpid": "80094571",
      "url": "https://www.zillow.com/homedetails/200-Rose-Mallow-Way-Austin-TX-78748/80094571_zpid/",
      "price": 2745,
      "bedrooms": 3,
      "bathrooms": 3,
      "home_type": "singleFamily",
      "status": "forRent",
      "address": "200 Rose Mallow Way, Austin, TX 78748",
      "city": "Austin",
      "state": "TX",
      "zipcode": "78748",
      "latitude": 30.146898,
      "longitude": -97.80595,
      "image_url": "https://photos.zillowstatic.com/fp/89e7eb572ec13cfb3126b07f89aacbd4-a_a.jpg",
      "broker_name": "Sprout Realty"
    }
  ],
  "reviews": [
    {
      "rating": 5,
      "review_text": "Isaac made every part of the process smooth and easy to understand. I felt very well taken care of. I would definitely call him again if I needed help finding another property "
    },
    {
      "rating": 5,
      "review_text": "Buying a home can be stressful, but Michelle Ochoa made the entire experience in Kyle, TX feel seamless. From day one, she was always responsive to our questions and kept us informed at every step. She stood by us through all the negotiations with skill and patience, and she was truly instrumental in getting us into our dream home. We are so grateful for her hard work and dedication—we cannot recommend her highly enough!"
    }
  ]
}
```
