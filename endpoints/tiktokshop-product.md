# TikTok Shop Product Details

Get a TikTok Shop product by URL or product ID. Returns price, description, images, options, variants with their own price and stock, shipping, promotions, categories and seller, plus a selection of reviews and the rating breakdown.

## Endpoint

```
GET /v1/tiktokshop/product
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
| `url` | Yes | TikTok Shop product URL or product ID (e.g. `1730071339155624540`) |
| `country` | No | TikTok Shop market, as a two-letter country code: us (default), gb, my, sg, th, ph, vn, id, jp, mx |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `product` | object | The product |
| `product.product_id` | string | TikTok Shop product ID |
| `product.title` | string | Product title |
| `product.url` | string | Product page URL |
| `product.price` | number | Current price |
| `product.original_price` | number | Price before the discount |
| `product.currency` | string | Currency code of the prices |
| `product.currency_symbol` | string | Currency symbol of the prices |
| `product.discount_pct` | number | Percent off the original price |
| `product.is_on_sale` | boolean | Whether the price is discounted |
| `product.rating` | number | Average rating out of 5 |
| `product.review_count` | integer | Number of reviews |
| `product.sold_count` | integer | Number of units sold |
| `product.sold_count_note` | string | What `sold_count` counts, as displayed on the product page |
| `product.brand` | string | Brand name |
| `product.images` | array | Image URLs |
| `product.description` | string | Product description |
| `product.description_images` | array | URLs of the images in the description |
| `product.category_path` | array | Categories of the product, from the top level down |
| `product.category_path[].category_id` | string | Category ID |
| `product.category_path[].name` | string | Category name |
| `product.category_path[].level` | integer | Level in the category tree (`1` for a top-level category) |
| `product.category_path[].is_leaf` | boolean | Whether the category is at the lowest level of its branch |
| `product.category_path[].parent_category_id` | string | ID of the parent category (`0` for a top-level category) |
| `product.specifications` | array | Specifications as name and value pairs |
| `product.specifications[].name` | string | Specification name |
| `product.specifications[].value` | string | Specification value |
| `product.options` | array | The choices a buyer makes, such as size or color |
| `product.options[].name` | string | Option name (e.g. `Size`) |
| `product.options[].values` | array | Values the option can take |
| `product.variants` | array | Variants of the product, each with its own price and stock |
| `product.variants[].sku_id` | string | SKU ID of the variant |
| `product.variants[].title` | string | Variant name, made of its option values |
| `product.variants[].stock` | integer | Number of units in stock |
| `product.variants[].is_available` | boolean | Whether the variant is in stock |
| `product.variants[].options` | array | The option values that make up the variant |
| `product.variants[].options[].name` | string | Option name (e.g. `Size`) |
| `product.variants[].options[].value` | string | Option value (e.g. `Updated Packaging`) |
| `product.variants[].image_url` | string | Variant image URL |
| `product.variants[].is_pre_order` | boolean | Whether the variant is a pre-order |
| `product.variants[].price` | number | Current price of the variant |
| `product.variants[].original_price` | number | Price before the discount |
| `product.variants[].currency` | string | Currency code of the prices |
| `product.variants[].currency_symbol` | string | Currency symbol of the prices |
| `product.variants[].discount_pct` | number | Percent off the original price |
| `product.variants[].is_on_sale` | boolean | Whether the price is discounted |
| `product.variants[].purchase_limit` | integer | Purchase limit, in units |
| `product.variants[].status` | integer | Status code: `0` or `1` for a variant in stock, `2` for a variant out of stock |
| `product.variants[].unavailable_reason` | string | Message displayed when the variant is out of stock (e.g. `This item is out of stock`) |
| `product.variants[].warehouse_id` | string | ID of the warehouse that holds the variant |
| `product.variant_count` | integer | Number of variants |
| `product.total_stock` | integer | Number of units in stock across all variants |
| `product.is_available` | boolean | Whether the product is in stock |
| `product.shipping` | object | Shipping cost and delivery estimate |
| `product.shipping.delivery_days_min` | integer | Fewest days until delivery |
| `product.shipping.delivery_days_max` | integer | Most days until delivery |
| `product.shipping.cost` | number | Shipping cost |
| `product.shipping.currency` | string | Currency code of the shipping cost |
| `product.shipping.service_name` | string | Name of the shipping service (e.g. `Standard shipping`) |
| `product.shipping.is_free` | boolean | Whether shipping is free |
| `product.shipping.original_cost` | number | Shipping cost before the discount |
| `product.shipping.delivery_date_text` | string | Delivery window as displayed (e.g. `Dec 30 - Jan 4`) |
| `product.shipping.delivery_type` | string | Fulfillment type: `fbt` (Fulfilled by TikTok), `3pl` (third-party logistics) or `4pl` (fourth-party logistics) |
| `product.shipping.ship_from` | string | Where the product ships from (e.g. `local`) |
| `product.shipping.has_next_day_delivery` | boolean | Whether next-day delivery is offered |
| `product.shipping.service_id` | string | ID of the shipping service |
| `product.seller` | object | The seller's profile |
| `product.seller.seller_id` | string | TikTok Shop seller ID |
| `product.seller.name` | string | Seller name |
| `product.seller.creator_name` | string | Seller's creator name on TikTok |
| `product.seller.description` | string | Seller description |
| `product.seller.country` | string | Two-letter country code of the market the seller's store is in |
| `product.seller.url` | string | Store page URL |
| `product.seller.logo` | string | Seller's logo URL |
| `product.seller.rating` | number | Average rating out of 5 |
| `product.seller.best_rating` | number | Highest value on the rating scale |
| `product.seller.worst_rating` | number | Lowest value on the rating scale |
| `product.seller.review_count` | integer | Number of reviews the seller has received |
| `product.seller.sold_count` | integer | Number of units the seller has sold |
| `product.seller.followers` | integer | Number of followers |
| `product.seller.video_count` | integer | Number of videos |
| `product.seller.product_count` | integer | Number of products the seller lists |
| `product.seller.sub_scores` | array | Service scores in percent |
| `product.seller.sub_scores[].type` | integer | Score type: `1` for replies within 24 hours, `2` for shipping within 48 hours, `3` for positive feedback |
| `product.seller.sub_scores[].score_pct` | integer | Score in percent, 0 to 100 |
| `product.seller.experience_scores` | array | Service scores as displayed on the store |
| `product.seller.experience_scores[].type` | integer | Numeric code of the score |
| `product.seller.experience_scores[].label` | string | Score name (e.g. `Positive feedback`, `Chat satisfaction`) |
| `product.seller.experience_scores[].score_text` | string | Score as displayed (e.g. `85%`, `Fair`) |
| `product.labels` | array | Labels displayed on the product (e.g. `Free shipping`, `Flash sale`) |
| `product.promotions` | array | Promotions that apply to the product |
| `product.promotions[].promotion_id` | string | Promotion ID |
| `product.promotions[].type` | string | Promotion type (e.g. `FLASH_SALE`, `BIG_SALE`, `PRODUCT_FREE_SHIPPING`) |
| `product.promotions[].type_code` | integer | Numeric code of the promotion type (e.g. `4` for `FLASH_SALE`) |
| `product.promotions[].text` | string | Promotion name as displayed (e.g. `Holiday Haul`) |
| `product.seller_disclosure` | object | Business details the seller publishes |
| `product.seller_disclosure.title` | string | Heading of the business details (e.g. `Seller information`) |
| `product.seller_disclosure.lines` | array | Business details, one per line (e.g. business name and business address) |
| `product.ai_summary` | string | TikTok Shop's AI-generated summary of the product |
| `product.ai_faq` | string | TikTok Shop's AI-generated questions and answers about the product, as one text |
| `product.status` | integer | Status code: `1` for a product that can be bought, `2` for a sold-out product |
| `product.price_text` | string | Price or price range as displayed (e.g. `RM21.00`) |
| `product.video` | object | The product's video |
| `product.video.video_id` | string | Video ID |
| `product.video.duration` | number | Duration in seconds |
| `product.video.cover_image_url` | string | Cover image URL |
| `product.video.video_url` | string | Video file URL |
| `product.video.width` | integer | Width in pixels |
| `product.video.height` | integer | Height in pixels |
| `product.video.size_bytes` | integer | File size in bytes |
| `product.video.format` | string | File format (e.g. `mp4`) |
| `product.video.expires_at` | string | Date and time the video file URL expires (UTC) |
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | string | Review ID |
| `reviews[].rating` | number | Star rating, 1 to 5 |
| `reviews[].review_text` | string | Review text |
| `reviews[].author_name` | string | Reviewer's display name |
| `reviews[].author_avatar` | string | Reviewer's profile photo URL |
| `reviews[].sku_id` | string | SKU ID of the variant the reviewer bought |
| `reviews[].review_datetime_utc` | string | Date and time the review was posted (UTC) |
| `reviews[].is_verified_purchase` | boolean | Whether the reviewer bought the product |
| `reviews[].is_incentivized` | boolean | Whether the review is marked as incentivized |
| `reviews[].review_photo` | string | URL of the photo attached to the review |
| `review_summary` | object | Rating summary of the product |
| `review_summary.review_count` | integer | Number of reviews |
| `review_summary.rating` | number | Average rating out of 5 |
| `review_summary.reviews_per_rating` | object | Number of reviews at each star level |
| `review_summary.reviews_per_rating.1` | integer | Number of 1-star reviews |
| `review_summary.reviews_per_rating.2` | integer | Number of 2-star reviews |
| `review_summary.reviews_per_rating.3` | integer | Number of 3-star reviews |
| `review_summary.reviews_per_rating.4` | integer | Number of 4-star reviews |
| `review_summary.reviews_per_rating.5` | integer | Number of 5-star reviews |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/product?url=1730071339155624540" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/product",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "1730071339155624540"}
)
print(response.json())
```

## Example Response

```json
{
  "product": {
    "product_id": "1730071339155624540",
    "title": "Intex 28200EH 10 Foot x 30 Inch 4 Person Outdoor Metal Frame Above Ground Round Swimming Pool with Easy Set-Up (Pump Not Included)",
    "url": "https://shop.tiktok.com/us/pdp/product/1730071339155624540",
    "price": 79.99,
    "original_price": null,
    "currency": "USD",
    "currency_symbol": "$",
    "discount_pct": null,
    "is_on_sale": false,
    "rating": 4.5,
    "review_count": 1492,
    "sold_count": 12601,
    "sold_count_note": "The number of items sold globally since this item was listed on TikTok Shop, excluding returned items.",
    "brand": null,
    "images": [
      "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/e3fa7313315a4552b8e3f04b82c6dce1~tplv-fhlh96nyum-crop-webp:800:800.webp?dr=12190&t=555f072d&ps=933b5bde&shp=c940a200&shcp=9b759fb9&idc=useast5&from=3376456192",
      "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/c2203b949e6a4848ae717bb2642e6512~tplv-fhlh96nyum-crop-webp:800:800.webp?dr=12190&t=555f072d&ps=933b5bde&shp=c940a200&shcp=9b759fb9&idc=useast5&from=3376456192",
      "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/668c37ce1cf54304add900745b99f84a~tplv-fhlh96nyum-crop-webp:800:800.webp?dr=12190&t=555f072d&ps=933b5bde&shp=c940a200&shcp=9b759fb9&idc=useast5&from=3376456192"
    ],
    "description": "Make a splash in your neighborhood by hosting a backyard pool party this summer with this Intex 10-Foot by 30-Inch Above Ground Swimming Pool.  Made with a sturdy metal frame, this above ground pool will make your summer fun and refreshing. This metal pool is an affordable and easy-to-set-up alternative to more complicated steel walled pools. They are also a more durable alternative than most inflatable pools on the market. Measuring 8-Feet by 30-Inches and able to hold up to 1,185 gallons of wa…",
    "description_images": [],
    "category_path": [
      {
        "category_id": "604968",
        "name": "Home Improvement",
        "level": 1,
        "is_leaf": false,
        "parent_category_id": "0"
      },
      {
        "category_id": "1856528",
        "name": "Frame Pools",
        "level": 5,
        "is_leaf": true,
        "parent_category_id": "1266704"
      }
    ],
    "specifications": [
      {
        "name": "Dangerous goods or hazardous materials",
        "value": "No"
      },
      {
        "name": "Contains batteries or cells?",
        "value": "None"
      }
    ],
    "options": [
      {
        "name": "Size",
        "values": [
          "8' x 20\"",
          "10' x 30\"",
          "12' x 30\""
        ]
      },
      {
        "name": "Style",
        "values": [
          "Original Packaging",
          "Updated Packaging"
        ]
      }
    ],
    "variants": [
      {
        "sku_id": "1732298560218174044",
        "title": "8' x 20\" / Updated Packaging",
        "stock": 4,
        "is_available": true,
        "options": [
          {
            "name": "Size",
            "value": "8' x 20\""
          },
          {
            "name": "Style",
            "value": "Updated Packaging"
          }
        ],
        "image_url": null,
        "is_pre_order": false,
        "price": 79.99,
        "original_price": null,
        "currency": "USD",
        "currency_symbol": "$",
        "discount_pct": null,
        "is_on_sale": false,
        "purchase_limit": 200,
        "status": 1,
        "unavailable_reason": null,
        "warehouse_id": "7283138526903863082"
      },
      {
        "sku_id": "1732309035337486940",
        "title": "10' x 30\" / Original Packaging",
        "stock": 17,
        "is_available": true,
        "options": [
          {
            "name": "Size",
            "value": "10' x 30\""
          },
          {
            "name": "Style",
            "value": "Original Packaging"
          }
        ],
        "image_url": null,
        "is_pre_order": false,
        "price": 117.19,
        "original_price": null,
        "currency": "USD",
        "currency_symbol": "$",
        "discount_pct": null,
        "is_on_sale": false,
        "purchase_limit": 200,
        "status": 0,
        "unavailable_reason": null,
        "warehouse_id": "7283130862455113515"
      }
    ],
    "variant_count": 5,
    "total_stock": 128,
    "is_available": true,
    "shipping": {
      "delivery_days_min": 6,
      "delivery_days_max": 9,
      "cost": 0,
      "currency": "USD",
      "service_name": "Standard shipping",
      "is_free": true,
      "original_cost": 0,
      "delivery_date_text": "Jan 4 - Jan 7",
      "delivery_type": "3pl",
      "ship_from": "local",
      "has_next_day_delivery": false,
      "service_id": "7129736060325594926"
    },
    "seller": {
      "seller_id": "7495297466480036444",
      "name": "Spreetail",
      "creator_name": "Spreetail",
      "description": "Shop Spreetail on TikTok Shop! 375.9K sold, 28.6K+ followers. 87+% positive feedback. 0+% Ships in 48h, 98+% replies in 24h. Join the trend!",
      "country": "US",
      "url": "https://shop.tiktok.com/us/store/spreetail/7495297466480036444",
      "logo": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/185f19914ae34c7f8fc82eb5f6c7d7da~tplv-fhlh96nyum-resize-webp:300:300.webp?dr=12185&t=555f072d&ps=933b5bde&shp=905da467&shcp=607f11de&idc=useast5&from=2422056039",
      "rating": 4.5,
      "best_rating": 5,
      "worst_rating": 0,
      "review_count": 38463,
      "sold_count": 375939,
      "followers": 28686,
      "video_count": 7985,
      "product_count": 8582,
      "sub_scores": [
        {
          "type": 1,
          "score_pct": 98
        },
        {
          "type": 3,
          "score_pct": 87
        }
      ],
      "experience_scores": [
        {
          "type": 4,
          "label": "Positive feedback",
          "score_text": "85%"
        },
        {
          "type": 6,
          "label": "Issue resolution",
          "score_text": "<1h"
        }
      ]
    },
    "labels": [
      "Free shipping"
    ],
    "promotions": [
      {
        "promotion_id": "8",
        "type": "PRODUCT_FREE_SHIPPING",
        "type_code": 8,
        "text": "Free shipping"
      }
    ],
    "seller_disclosure": {
      "title": "Seller information",
      "lines": [
        "Business name: Spreetail LLC",
        "Business address: Nebraska,The United States"
      ]
    },
    "ai_summary": null,
    "ai_faq": null,
    "status": 1,
    "price_text": "$79.99 - 164.99",
    "video": null
  },
  "reviews": [
    {
      "review_id": "7664325498893453070",
      "rating": 5,
      "review_text": "Such a pretty pool, my girls loved it, it was so easy to put on. It brings clear instructions on how to do it, it takes less than 30 minutes to get it done. 💘 so happy with the purchase💘",
      "author_name": "A**y Y**y",
      "author_avatar": "https://p19-common-sign.tiktokcdn-us.com/tos-useast5-avt-0068-tx/173aee975f2fbac5c9fb756a49d550ee~tplv-tiktokx-cropcenter:100:100.jpg?dr=9640&refresh_token=57e97a68&x-expires=1798765200&x-signature=NJqu1MEZY6G9vzluzG3DTDsbeiI%3D&t=4d5b0474&ps=13740610&shp=a5d48078&shcp=5f8d3399&idc=useast5",
      "sku_id": "1732318522567135836",
      "review_datetime_utc": "2026-07-19T19:37:26Z",
      "is_verified_purchase": true,
      "is_incentivized": false,
      "review_photo": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/5829a119d95e4ef49408cae88d66838f~tplv-fhlh96nyum-crop-webp:300:300.webp?dr=12190&t=555f072d&ps=933b5bde&shp=8dbd94bf&shcp=607f11de&idc=useast5&from=2378011839"
    }
  ],
  "review_summary": {
    "review_count": 1492,
    "rating": 4.5,
    "reviews_per_rating": {
      "1": 140,
      "2": 33,
      "3": 23,
      "4": 84,
      "5": 1212
    }
  }
}
```
