# Facebook Marketplace Listing Details

Get a Facebook Marketplace listing by URL or listing ID. Returns the description, price, condition, attributes, category, location, photos and status, the seller's profile and ratings, and the make, model, year and odometer reading of a vehicle.

## Endpoint

```
GET /v1/facebook/marketplace/listing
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
| `url` | Yes | Marketplace listing URL or listing ID (e.g. `1646620730270405`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `listing` | object | The listing |
| `listing.listing_id` | string | Marketplace listing ID |
| `listing.title` | string | Listing title |
| `listing.custom_title` | string | Second title on vehicle and property listings (e.g. `2010 Hyundai genesis coupe 2.0T R-Spec Coupe 2D`) |
| `listing.url` | string | Listing URL |
| `listing.description` | string | Seller's description of the item |
| `listing.price` | number | Asking price |
| `listing.price_text` | string | Asking price as displayed, with its currency symbol |
| `listing.currency` | string | Currency code of the price (e.g. `USD`) |
| `listing.condition` | string | Item condition (e.g. `used_good`, `used_fair`, or `USED` on a vehicle) |
| `listing.condition_label` | string | Item condition as displayed (e.g. `Used - Fair`) |
| `listing.attributes` | array | Attributes of the item, such as its condition and material |
| `listing.attributes[].name` | string | Attribute name (e.g. `Material`) |
| `listing.attributes[].value` | string | Attribute value (e.g. `used_fair`) |
| `listing.attributes[].label` | string | Attribute value as displayed (e.g. `Used - Fair`) |
| `listing.category` | string | Name of the listing's Marketplace category (e.g. `Bicycles`) |
| `listing.category_slug` | string | Slug of the listing's Marketplace category (e.g. `bicycles`) |
| `listing.category_id` | string | ID of the listing's Marketplace category |
| `listing.category_path` | array | Marketplace categories from the top level down |
| `listing.category_path[].name` | string | Category name |
| `listing.category_path[].slug` | string | Category slug |
| `listing.category_path[].category_id` | string | Category ID |
| `listing.location` | string | Place the item is in (e.g. `Monroe, WA`) |
| `listing.latitude` | number | Approximate latitude of the item |
| `listing.longitude` | number | Approximate longitude of the item |
| `listing.date` | string | Date and time posted (UTC) |
| `listing.status` | string | Listing status (e.g. `AVAILABLE`, `SOLD`) |
| `listing.is_sold` | boolean | Whether the item is sold |
| `listing.is_pending` | boolean | Whether a sale is pending |
| `listing.is_live` | boolean | Whether the listing page is still online |
| `listing.images` | array | Photo URLs |
| `listing.image_captions` | array | Automatic descriptions of the photos (e.g. `May be an image of car and text`) |
| `listing.image_count` | integer | Number of photos |
| `listing.has_video` | boolean | Whether the listing has a video |
| `listing.delivery_types` | array | How the item can change hands (e.g. `IN_PERSON`, `PUBLIC_MEETUP`, `DOOR_PICKUP`, `DOOR_DROPOFF`, `SHIPPING_ONSITE`) |
| `listing.has_shipping` | boolean | Whether the seller offers shipping |
| `listing.seller_name` | string | Seller's name |
| `listing.seller_id` | string | Seller's Marketplace profile ID |
| `listing.seller_url` | string | Seller's Marketplace profile URL |
| `listing.seller_user_id` | string | Seller's Facebook user ID in its `pfbid` form |
| `listing.seller_avatar` | string | Seller's profile picture URL |
| `listing.seller_joined_at` | string | Date and time the seller joined Facebook (UTC) |
| `listing.seller_rating` | number | Seller's average rating out of 5 |
| `listing.seller_rating_count` | integer | Number of ratings behind `seller_rating` |
| `listing.is_seller_rating_private` | boolean | Whether the seller's ratings are private |
| `listing.seller_combined_rating` | number | Seller's combined average rating out of 5 |
| `listing.seller_combined_rating_count` | integer | Number of ratings behind `seller_combined_rating` |
| `listing.seller_verified` | boolean | Whether the seller is verified |
| `listing.seller_account_type` | string | Type of Facebook account the seller has (e.g. `User`) |
| `listing.seller_type` | string | Kind of seller on a vehicle listing (e.g. `PRIVATE_SELLER`, `DIRECT_DEALERSHIP`) |
| `listing.is_business_seller` | boolean | Whether the seller is a business |
| `listing.seller_badges` | array | Image URLs of the seller's badges |
| `listing.seller_badge_summary` | string | Text of the seller's badge (e.g. `Highly rated on Marketplace`) |
| `listing.dealership_name` | string | Name of the dealership selling the vehicle |
| `listing.seller_phone_number` | string | Seller's phone number with its country code |
| `listing.seller_phone_number_display` | string | Seller's phone number as displayed |
| `listing.vehicle` | object | Vehicle details, on a vehicle listing |
| `listing.vehicle.make` | string | Vehicle make (e.g. `Nissan`) |
| `listing.vehicle.model` | string | Vehicle model (e.g. `Frontier King Cab`) |
| `listing.vehicle.trim` | string | Vehicle trim (e.g. `S Pickup 2D 6 ft`) |
| `listing.vehicle.odometer` | number | Odometer reading |
| `listing.vehicle.odometer_unit` | string | Unit of the odometer reading (e.g. `MILES`) |
| `listing.vehicle.exterior_color` | string | Exterior color |
| `listing.vehicle.interior_color` | string | Interior color |
| `listing.vehicle.fuel_type` | string | Fuel type (e.g. `GASOLINE`) |
| `listing.vehicle.transmission` | string | Transmission type (e.g. `AUTOMATIC`) |
| `listing.vehicle.number_of_owners` | string | Number of owners the vehicle has had, as a word (e.g. `TWO`) |
| `listing.vehicle.payoff_status` | string | Whether the vehicle is paid off (e.g. `IS_PAID_OFF`) |
| `listing.vehicle.title_status` | string | Status of the vehicle's title (e.g. `CLEAN`) |
| `listing.vehicle.year` | integer | Model year |
| `listing.vehicle.mpg_city` | number | City fuel economy in miles per gallon |
| `listing.vehicle.mpg_highway` | number | Highway fuel economy in miles per gallon |
| `listing.vehicle.mpg_combined` | number | Combined city and highway fuel economy in miles per gallon |
| `listing.vehicle.safety_rating_overall` | string | Overall safety rating (e.g. `Not Rated`) |
| `listing.vehicle.safety_rating_front` | string | Front crash safety rating (e.g. `Not Rated`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/facebook/marketplace/listing?url=1646620730270405" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/facebook/marketplace/listing",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "1646620730270405"}
)
print(response.json())
```

## Example Response

```json
{
  "listing": {
    "listing_id": "1646620730270405",
    "title": "Bianchi Giro Road Bike Size 53",
    "custom_title": null,
    "url": "https://www.facebook.com/marketplace/item/1646620730270405/",
    "description": "Bianchi Giro size 53 road bike (set up for someone 5’6). Aluminum frame with carbon front forks. Shimano 105 cranks and derailleurs. Shifting and brakes both in functioning condition. Newer rear tire has very few miles on it. Pedals not included. Fast and light, originally over $1500. $200!",
    "price": 200.0,
    "price_text": "$200",
    "currency": "USD",
    "condition": "used_fair",
    "condition_label": "Used - Fair",
    "attributes": [
      {
        "name": "Condition",
        "value": "used_fair",
        "label": "Used - Fair"
      },
      {
        "name": "Bicycle Type",
        "value": "Road Bike",
        "label": "Road Bike"
      }
    ],
    "category": "Bicycles",
    "category_slug": "bicycles",
    "category_id": "1658310421102081",
    "category_path": [
      {
        "name": "Hobbies",
        "slug": "hobbies",
        "category_id": "459026188375950"
      }
    ],
    "location": "Monroe, WA",
    "latitude": 47.859191894531,
    "longitude": -121.98669433594,
    "date": "2026-11-23 03:14:03",
    "status": "SOLD",
    "is_sold": true,
    "is_pending": false,
    "is_live": true,
    "images": [
      "https://scontent-iad6-1.xx.fbcdn.net/v/t39.84726-6/921037235_2306650160130791_4121252702075978292_n.jpg?stp=dst-jpg_p720x720_tt6&_nc_cat=104&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=92e707&_nc_ohc=D9_grdRxQlQQ7kNvwGTsoH7&_nc_oc=AdoNXI2RDZwEvcT3mupoqeOK_dWHorj10MmHHVWVfaI-zJiuXS5G9VtF9pv54EsMqLA&_nc_zt=14&_nc_ht=scontent-iad6-1.xx&_nc_gid=NkjWqTwC-r3yoYP8TsCW0Q&_nc_ss=79389&oh=00_AQZ-R0jWdH1_lFsV4cTaI69MhVP5YZjziMX4EktE4V9d1A&oe=6B3A32C8",
      "https://scontent-iad6-1.xx.fbcdn.net/v/t45.5328-4/920091875_1757471239363980_6855885185393219237_n.jpg?stp=dst-jpg_p720x720_tt6&_nc_cat=100&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=247b10&_nc_ohc=6PWgkT5ev_UQ7kNvwGWYxZU&_nc_oc=AdpmqOY2YK-kffzD2aITjYRvmvDoRQA7r6fAZ0OBBuxLoH3MWSCnmwn9Lu9Z3VV2d4w&_nc_zt=23&_nc_ht=scontent-iad6-1.xx&_nc_gid=NkjWqTwC-r3yoYP8TsCW0Q&_nc_ss=79389&oh=00_AQYqA54nH88rEZB_c3Cetb2KItu3NgLIKb2X7lVct18MCA&oe=6B3A42F3",
      "https://scontent-iad3-1.xx.fbcdn.net/v/t45.5328-4/922108591_1393278252690323_9217500998465258642_n.jpg?stp=dst-jpg_p720x720_tt6&_nc_cat=104&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=247b10&_nc_ohc=_oImeMrGHycQ7kNvwHtV7Eo&_nc_oc=AdpTurm_F-r3M28fug-FbelmBUJjM1KeTenc0e4KdzcWV4ud5z6-d71-kg5BQveuHSc&_nc_zt=23&_nc_ht=scontent-iad3-1.xx&_nc_gid=NkjWqTwC-r3yoYP8TsCW0Q&_nc_ss=79389&oh=00_AQaNdYNsRdF4S2xy_JgsGFbBQPXrnGVmZCLpIdhWXj0Etw&oe=6B3A486D"
    ],
    "image_captions": [
      "No photo description available.",
      "No photo description available.",
      "No photo description available."
    ],
    "image_count": 7,
    "has_video": false,
    "delivery_types": [
      "IN_PERSON"
    ],
    "has_shipping": false,
    "seller_name": "Serene Robeson",
    "seller_id": "10159278573050383",
    "seller_url": "https://www.facebook.com/marketplace/profile/10159278573050383/",
    "seller_user_id": "pfbid02RVWztu5VA7bGZLRAtZMGSQfgyrCKcbmxPg3kio3DquxZuZjsvfbZZGxyA99yBNHTl",
    "seller_avatar": "https://scontent-iad3-1.xx.fbcdn.net/v/t39.30808-1/936038549_10176402181245383_3540691131614813365_n.jpg?stp=cp0_dst-jpg_tt6&cstp=mx720x720&ctp=s50x50&_nc_cat=107&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=e99d92&_nc_ohc=ppA2EA1poZcQ7kNvwEVKsyX&_nc_oc=AdpcsbJkd8rmEJnfLnOl2Qo6UKVGeFnpi2RfI3enmU-R-vf3A7ZsoXEtkfTfP4hEJ4U&_nc_zt=24&_nc_ht=scontent-iad3-1.xx&_nc_gid=kCUOSseHUUcScdmMlp01_g&_nc_ss=79389&oh=00_AQahwh5Cs_CX7hz8VLMrNB5-eoG1CF0mMUY-HU3vtU7Gkg&oe=6B3A42C3",
    "seller_joined_at": "2007-05-21 01:32:00",
    "seller_rating": 4.9,
    "seller_rating_count": 26,
    "is_seller_rating_private": false,
    "seller_combined_rating": 4.9,
    "seller_combined_rating_count": 33,
    "seller_verified": false,
    "seller_account_type": "User",
    "seller_type": null,
    "is_business_seller": false,
    "seller_badges": [
      "https://static.xx.fbcdn.net/rsrc.php/yy/r/brSpuhF6qCR.webp"
    ],
    "seller_badge_summary": "Highly rated on Marketplace",
    "dealership_name": null,
    "seller_phone_number": null,
    "seller_phone_number_display": null,
    "vehicle": null
  }
}
```
