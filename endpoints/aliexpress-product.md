# AliExpress Product Details

Get an AliExpress product by URL or product ID. Returns price, discount, rating, number sold, stock, options, variants with their own price and stock, specifications, images, store, coupons and shipping to the destination you choose.

## Endpoint

```
GET /v1/aliexpress/product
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
| `url` | Yes | AliExpress product URL or product ID (e.g. `3256806780004905`) |
| `country` | No | Destination country, as a 2-letter code (default: us) |
| `currency` | No | Currency of the prices, as a 3-letter code (default: USD) |
| `language` | No | Language of the returned text, as a 2-letter code (default: en) |
| `state` | No | Destination state or province (e.g. `Texas`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `product` | object | The product |
| `product.product_id` | string | AliExpress product ID |
| `product.title` | string | Product title |
| `product.url` | string | Product page URL |
| `product.category_id` | string | ID of the product's category |
| `product.parent_category_id` | string | ID of the parent category |
| `product.currency` | string | Currency code of the prices |
| `product.price_min` | number | Lowest price among the product's variants |
| `product.price_max` | number | Highest price among the product's variants |
| `product.price` | number | Price of the variant selected by default |
| `product.original_price` | number | Price before the discount |
| `product.discount_pct` | integer | Discount against the original price, in percent |
| `product.rating` | number | Average rating out of 5 |
| `product.review_count` | integer | Number of reviews |
| `product.sold_count` | integer | Total number sold |
| `product.sold_text` | string | Sales figures as displayed on the product page |
| `product.total_stock` | integer | Units in stock across all variants |
| `product.options` | array | The choices a buyer makes, such as color or size |
| `product.options[].name` | string | Option name (e.g. `Color`) |
| `product.options[].values` | array | Names of the option's values |
| `product.options[].value_details` | array | Details of each value of the option |
| `product.options[].value_details[].value_id` | string | Value ID |
| `product.options[].value_details[].name` | string | Value name (e.g. `Black MIC`) |
| `product.options[].value_details[].image_url` | string | Image URL of the value |
| `product.options[].value_details[].thumbnail` | string | Thumbnail URL of the value |
| `product.options[].value_details[].color_hex` | string | Hex color code AliExpress assigns to the value (e.g. `#FF0000`) |
| `product.options[].value_details[].ship_from_country_code` | string | 2-letter code of the country the value ships from (e.g. `US`) |
| `product.options[].has_images` | boolean | Whether the option's values have images |
| `product.variants` | array | Variants of the product |
| `product.variants[].sku_id` | string | SKU ID of the variant |
| `product.variants[].options` | object | Option values that make up the variant, keyed by option name |
| `product.variants[].price` | number | Variant price |
| `product.variants[].original_price` | number | Price before the discount |
| `product.variants[].currency` | string | Currency code of the prices |
| `product.variants[].stock` | integer | Units of the variant in stock |
| `product.variants[].is_available` | boolean | Whether the variant can be bought now |
| `product.variants[].image_url` | string | Variant image URL |
| `product.variants[].thumbnail` | string | Variant thumbnail URL |
| `product.variant_count` | integer | Number of variants |
| `product.specifications` | array | Specifications as name and value pairs |
| `product.specifications[].name` | string | Specification name (e.g. `Material`) |
| `product.specifications[].value` | string | Specification value |
| `product.images` | array | Image URLs of the product |
| `product.store` | object | The store that sells the product |
| `product.store.store_id` | string | Store ID, the number in the store URL |
| `product.store.shop_id` | string | AliExpress shop number of the store |
| `product.store.name` | string | Store name |
| `product.store.url` | string | Store page URL |
| `product.store.mobile_url` | string | Store page URL on the mobile site |
| `product.store.seller_id` | string | ID of the store's seller account |
| `product.store.country` | string | Country the store is based in (e.g. `China`) |
| `product.store.opened_at` | string | Date the store opened |
| `product.store.positive_percentage` | number | Store's positive feedback percentage, from 0 to 100 |
| `product.store.score` | integer | Store's feedback score |
| `product.store.feedback_count` | integer | Number of feedback ratings left for the store |
| `product.store.level` | string | Seller level code (e.g. `12-s`) |
| `product.store.is_top_rated` | boolean | Whether AliExpress marks the seller as top rated |
| `product.store.wishlist_count` | integer | Number of times the store was added to a wishlist |
| `product.shipping` | object | Shipping details for the destination |
| `product.shipping.cost` | number | Shipping cost, in the requested currency |
| `product.shipping.is_free` | boolean | Whether shipping is free |
| `product.shipping.original_cost` | number | Shipping cost before any discount, in the requested currency |
| `product.shipping.free_shipping_threshold` | number | Order value from which shipping is free, in the requested currency |
| `product.shipping.cost_below_threshold` | number | Shipping cost for an order below `free_shipping_threshold` |
| `product.shipping.delivery_days_text` | string | Delivery time as displayed (e.g. `6-13 days`) |
| `product.shipping.delivery_date_text` | string | Earliest delivery date as displayed (e.g. `Dec. 30`) |
| `product.shipping.delivery_days_min` | integer | Shortest delivery time, in days |
| `product.shipping.delivery_days_max` | integer | Longest delivery time, in days |
| `product.shipping.guaranteed_delivery_days` | integer | Number of days within which delivery is guaranteed |
| `product.shipping.ship_from` | string | Country the product ships from (e.g. `China`) |
| `product.shipping.option_count` | integer | Number of shipping options |
| `product.shipping.labels` | array | Labels shown with the shipping option (e.g. `Tracking available`) |
| `product.shipping.selected_option_code` | string | Code of the shipping option selected by default (e.g. `CAINIAO_FULFILLMENT_STD`) |
| `product.is_choice` | boolean | Whether the product is an AliExpress Choice item |
| `product.is_local_plus` | boolean | Whether the product is an AliExpress Local+ item |
| `product.scene_type` | string | AliExpress listing type code (e.g. `ONLY_CHOICE`, `LOCAL_PLUS`) |
| `product.wishlist_count` | integer | Number of times the product was added to a wishlist |
| `product.weight` | number | Item weight, in the unit given by `weight_unit` |
| `product.weight_unit` | string | Unit of the weight (e.g. `g`) |
| `product.weight_text` | string | Weight as written by the seller (e.g. `46`) |
| `product.coupons` | array | Coupons offered on the product |
| `product.coupons[].text` | string | Coupon offer as displayed |
| `product.coupons[].promotion_id` | string | Promotion ID of the coupon |
| `product.coupons[].type` | string | Coupon type code (e.g. `shopCoupon_atm`) |
| `product.coupons[].icon_url` | string | Coupon icon URL |
| `product.selling_point` | object | Promotional highlight shown on the product page |
| `product.selling_point.text` | string | Highlight text, such as a bulk price |
| `product.selling_point.icon_url` | string | Highlight icon URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/aliexpress/product?url=3256806780004905" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/aliexpress/product",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "3256806780004905"}
)
print(response.json())
```

## Example Response

```json
{
  "product": {
    "product_id": "3256806780004905",
    "title": "KZ EDX PRO In Ear Earphones Dynamic Earphones HIFI Music Sport Earbuds Sport Noise Cancelling Headset KZ EDX PRO DQ6 ZS10PRO MT1",
    "url": "https://www.aliexpress.com/item/3256806780004905.html",
    "category_id": "63705",
    "parent_category_id": "100000306",
    "currency": "USD",
    "price_min": 4.79,
    "price_max": 7.19,
    "price": 4.79,
    "original_price": 9.59,
    "discount_pct": 50,
    "rating": 4.9,
    "review_count": 6566,
    "sold_count": 50000,
    "sold_text": "This seller: 5,000+ sales | Total sales: 50,000+",
    "total_stock": 1099,
    "options": [
      {
        "name": "Color",
        "values": [
          "Black NO MIC",
          "Black MIC",
          "Clear NO MIC",
          "Clear MIC",
          "Cyan NO MIC",
          "Cyan MIC"
        ],
        "value_details": [
          {
            "value_id": "10",
            "name": "Black NO MIC",
            "image_url": "https://ae-pic-a1.aliexpress-media.com/kf/Hc9e0848920434bc290330fb3b91c810fK.jpg",
            "thumbnail": "https://ae-pic-a1.aliexpress-media.com/kf/Hc9e0848920434bc290330fb3b91c810fK.jpg_120x120.jpg_.webp",
            "color_hex": "#FF0000",
            "ship_from_country_code": null
          },
          {
            "value_id": "29",
            "name": "Black MIC",
            "image_url": "https://ae-pic-a1.aliexpress-media.com/kf/Hf7ca4a8809a04e7f8bf4596ace80618fH.jpg",
            "thumbnail": "https://ae-pic-a1.aliexpress-media.com/kf/Hf7ca4a8809a04e7f8bf4596ace80618fH.jpg_120x120.jpg_.webp",
            "color_hex": "#FFFFFF",
            "ship_from_country_code": null
          }
        ],
        "has_images": true
      }
    ],
    "variants": [
      {
        "sku_id": "12000038883354424",
        "options": {
          "Color": "Black MIC"
        },
        "price": 4.79,
        "original_price": 9.59,
        "currency": "USD",
        "stock": 159,
        "is_available": true,
        "image_url": "https://ae-pic-a1.aliexpress-media.com/kf/Hf7ca4a8809a04e7f8bf4596ace80618fH.jpg",
        "thumbnail": "https://ae-pic-a1.aliexpress-media.com/kf/Hf7ca4a8809a04e7f8bf4596ace80618fH.jpg_120x120.jpg_.webp"
      },
      {
        "sku_id": "12000038883354420",
        "options": {
          "Color": "Cyan MIC"
        },
        "price": 4.79,
        "original_price": 9.59,
        "currency": "USD",
        "stock": 7,
        "is_available": true,
        "image_url": "https://ae-pic-a1.aliexpress-media.com/kf/H8d167ef236564c2aabc0db310c58337cS.jpg",
        "thumbnail": "https://ae-pic-a1.aliexpress-media.com/kf/H8d167ef236564c2aabc0db310c58337cS.jpg_120x120.jpg_.webp"
      }
    ],
    "variant_count": 6,
    "specifications": [
      {
        "name": "Department",
        "value": "Unisex-adult"
      },
      {
        "name": "High-concerned chemical",
        "value": "None"
      }
    ],
    "images": [
      "https://ae-pic-a1.aliexpress-media.com/kf/H05566ec964ed4a4798d9e5e2a4ed2093t.jpg_960x960.jpg",
      "https://ae-pic-a1.aliexpress-media.com/kf/H8569fb2abcf848d08a1a907a9f4d59e9d.jpg_960x960.jpg",
      "https://ae-pic-a1.aliexpress-media.com/kf/H4f70674cc93140929811eed222e41605J.jpg_960x960.jpg"
    ],
    "store": {
      "store_id": "1103748635",
      "shop_id": null,
      "name": "KZ Choice Store",
      "url": "https://www.aliexpress.com/store/1103748635",
      "mobile_url": null,
      "seller_id": null,
      "country": null,
      "opened_at": null,
      "positive_percentage": null,
      "score": null,
      "feedback_count": null,
      "level": null,
      "is_top_rated": null,
      "wishlist_count": 34154
    },
    "shipping": {
      "cost": 1.99,
      "is_free": false,
      "original_cost": 1.99,
      "free_shipping_threshold": 10.0,
      "cost_below_threshold": 1.99,
      "delivery_days_text": "8-11 days",
      "delivery_date_text": "Jan. 07",
      "delivery_days_min": 8,
      "delivery_days_max": 11,
      "guaranteed_delivery_days": 60,
      "ship_from": "China",
      "option_count": 1,
      "labels": [
        "Tracking available"
      ],
      "selected_option_code": "CAINIAO_FULFILLMENT_STD"
    },
    "is_choice": true,
    "is_local_plus": false,
    "scene_type": "ONLY_CHOICE",
    "wishlist_count": 11872,
    "weight": null,
    "weight_unit": null,
    "weight_text": null,
    "coupons": [
      {
        "text": "$2.00 off on $15.00",
        "promotion_id": "5000000223702965",
        "type": "coupon_big_sale_atm",
        "icon_url": "https://ae-pic-a1.aliexpress-media.com/kf/Sa6dfa4ec1ae34f9aad15fc579d3c8bf2T.png"
      }
    ],
    "selling_point": null
  }
}
```
