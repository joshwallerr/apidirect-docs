# Walmart Product Details

Get a Walmart product by URL or item ID. Returns price, original price, seller, rating, descriptions, specifications, images, options and variants, return policy, warranty and fulfillment.

## Endpoint

```
GET /v1/walmart/product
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
| `url` | Yes | Walmart product URL or item ID (e.g. `985675140`) |
| `country` | No | Walmart site: us (default), mx, ca |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `product` | object | The product |
| `product.item_id` | string | Walmart item ID |
| `product.title` | string | Product title |
| `product.brand` | string | Brand name |
| `product.model` | string | Model number |
| `product.manufacturer` | string | Manufacturer name |
| `product.product_type` | string | Product type |
| `product.url` | string | Product page URL |
| `product.price` | number | Current price |
| `product.original_price` | number | Price before the discount |
| `product.currency` | string | Currency code of the prices |
| `product.availability` | string | Stock status (e.g. `IN_STOCK`, `OUT_OF_STOCK`) |
| `product.seller_name` | string | Name of the seller |
| `product.rating` | number | Average rating out of 5 |
| `product.review_count` | integer | Number of ratings |
| `product.short_description` | string | Short description |
| `product.long_description` | string | Full description, as HTML |
| `product.specifications` | array | Specifications as name and value pairs |
| `product.specifications[].name` | string | Specification name |
| `product.specifications[].value` | string | Specification value |
| `product.highlights` | array | Key specifications shown at the top of the page |
| `product.highlights[].name` | string | Highlight name |
| `product.highlights[].value` | string | Highlight value |
| `product.variant_ids` | array | IDs of the product's variants |
| `product.images` | array | Image URLs |
| `product.upc` | string | Universal Product Code |
| `product.mpn` | string | Manufacturer part number |
| `product.seller_id` | string | Seller ID |
| `product.seller_rating` | number | Seller's average rating out of 5 |
| `product.seller_review_count` | integer | Number of seller reviews |
| `product.condition` | string | Item condition (e.g. `New`) |
| `product.is_preowned` | boolean | Whether the item is pre-owned |
| `product.purchase_limit` | integer | Most units one order can contain |
| `product.brand_url` | string | URL of the brand's search page |
| `product.category_path` | array | Categories from the top level down |
| `product.category_path[].name` | string | Category name |
| `product.category_path[].url` | string | Category page URL |
| `product.product_type_id` | string | ID of the product type |
| `product.return_policy` | object | Return terms |
| `product.return_policy.is_returnable` | boolean | Whether the product can be returned |
| `product.return_policy.has_free_returns` | boolean | Whether returns are free |
| `product.return_policy.window_days` | integer | Number of days a return is accepted |
| `product.return_policy.text` | string | Return terms as displayed |
| `product.fulfillment` | object | How the product reaches the buyer |
| `product.fulfillment.message` | string | Fulfillment summary as displayed |
| `product.fulfillment.shipping_text` | string | Fulfillment method as displayed |
| `product.fulfillment.delivery_date_text` | string | Arrival date as displayed |
| `product.fulfillment.location` | string | Store the product is picked up from |
| `product.fulfillment.method` | string | Fulfillment method (e.g. `PICKUP`, `DELIVERY`) |
| `product.fulfillment.delivery_date` | string | Date and time the product arrives (UTC) |
| `product.trust_badges` | array | Trust badges on the page (e.g. `FREE_RETURN`) |
| `product.warnings` | array | Product warnings |
| `product.warnings[].name` | string | Warning title |
| `product.warnings[].value` | string | Warning text |
| `product.warranty` | object | Warranty terms |
| `product.warranty.text` | string | Warranty as displayed |
| `product.warranty.url` | string | URL of the warranty document |
| `product.image_count` | integer | Number of images |
| `product.variants` | array | Variants of the product that can be bought |
| `product.variants[].variant_id` | string | Variant ID |
| `product.variants[].item_id` | string | Walmart item ID of the variant |
| `product.variants[].options` | array | The option values that make up the variant |
| `product.variants[].options[].name` | string | Option name (e.g. `Color`) |
| `product.variants[].options[].value` | string | Option value (e.g. `Vivid White`) |
| `product.variants[].price` | number | Variant price |
| `product.variants[].availability` | string | Variant stock status |
| `product.variants[].url` | string | Variant page URL |
| `product.variants[].image_url` | string | Variant image URL |
| `product.options` | array | The choices a buyer makes, such as color or size |
| `product.options[].option_id` | string | Option ID |
| `product.options[].name` | string | Option name (e.g. `Color`) |
| `product.options[].type` | string | How the option is displayed (e.g. `SWATCH`) |
| `product.options[].value_details` | array | The values of the option |
| `product.options[].value_details[].value_id` | string | Value ID |
| `product.options[].value_details[].name` | string | Value name (e.g. `Beach Khaki`) |
| `product.options[].value_details[].is_selected` | boolean | Whether the value is the one selected on the page |
| `product.options[].value_details[].is_available` | boolean | Whether the value can be bought now |
| `product.options[].value_details[].variant_ids` | array | IDs of the variants that have the value |
| `product.options[].value_details[].image_url` | string | Swatch image URL |
| `product.ingredients` | object | Ingredients |
| `product.ingredients.text` | string | Ingredient list as displayed |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/walmart/product?url=985675140" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/walmart/product",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "985675140"}
)
print(response.json())
```

## Example Response

```json
{
  "product": {
    "item_id": "985675140",
    "title": "BLACK+DECKER Programmable 12-Cup Drip Coffee Maker",
    "brand": "BLACK+DECKER",
    "model": "CM1070B-1",
    "manufacturer": null,
    "product_type": "Drip Coffee Makers",
    "url": "https://www.walmart.com/ip/985675140",
    "price": 31.97,
    "original_price": null,
    "currency": "USD",
    "availability": "IN_STOCK",
    "seller_name": "Walmart.com",
    "rating": 4.5,
    "review_count": 8218,
    "short_description": "Start your day right with the BLACK+DECKER 12-Cup Programmable Coffeemaker, designed for convenience and consistent flavor. With QuickTouch™ controls and a 24-hour auto-brew timer, you can wake up every morning to the delicious smell of fresh coffee. The VORTEX showerhead technology ensures grounds are evenly saturated for a rich, balanced taste in every pot. Choose your strength with the brew selector, or grab a quick cup mid-brew with Sneak-A-Cup™. That, plus the large glass carafe, easy-to-cl…",
    "long_description": "<ul>  <li>BLACK+DECKER VORTEX showerhead saturates grounds thoroughly for rich, balanced coffee.​</li>  <li>12-cup glass carafe: Brew a full pot for family, guests, or just extra cups throughout the morning.​</li>  <li>Coffee maker features programmable brewing: Set the 24-hour auto brew so coffee is ready when you wake up.​</li>  <li>Strength selector: Choose between regular or strong brew to match your flavour preference.​</li>  <li>Sneak-A-Cup™: Pause the cycle to pour your first cup without…",
    "specifications": [
      {
        "name": "Brand",
        "value": "BLACK+DECKER"
      },
      {
        "name": "Number of cups",
        "value": "12"
      }
    ],
    "highlights": [
      {
        "name": "Brand",
        "value": "BLACK+DECKER"
      },
      {
        "name": "Number of cups",
        "value": "12"
      }
    ],
    "variant_ids": [],
    "images": [
      "https://i5.walmartimages.com/seo/BLACK-DECKER-Programmable-12-Cup-Drip-Coffee-Maker_95ef678d-ac2a-4baf-84c9-0c18d1c2e8ea.16b1e0a0ec4c66b128db9f14522095be.jpeg",
      "https://i5.walmartimages.com/asr/734be31c-ae5b-4122-916c-f3edaf9224f2.f330bc50c770993404b2d378382680cc.jpeg",
      "https://i5.walmartimages.com/asr/c394eb7e-1892-4c0c-8cf7-b7db23f06cb8.37b9d0f260b295b6f73fbe8b81cd9b30.jpeg"
    ],
    "upc": "050875804784",
    "mpn": "CM1070B-1",
    "seller_id": "F55CDC31AB754BB68FE0B39041159D63",
    "seller_rating": null,
    "seller_review_count": null,
    "condition": "New",
    "is_preowned": false,
    "purchase_limit": 99,
    "brand_url": "https://www.walmart.com/search?q=BLACK+DECKER&facet=brand:BLACK+DECKER",
    "category_path": [
      {
        "name": "Home",
        "url": "https://www.walmart.com/cp/home/4044"
      },
      {
        "name": "Appliances",
        "url": "https://www.walmart.com/cp/appliances/90548"
      }
    ],
    "product_type_id": "1582",
    "return_policy": {
      "is_returnable": true,
      "has_free_returns": true,
      "window_days": 90,
      "text": "Free 90-day returns"
    },
    "fulfillment": {
      "message": "Pickup, today at Gilbert S Market St Supercenter",
      "shipping_text": "Pickup",
      "delivery_date_text": "today",
      "location": "Gilbert S Market St Supercenter",
      "method": "PICKUP",
      "delivery_date": "2026-12-30 22:59:00"
    },
    "trust_badges": [
      "FREE_RETURN"
    ],
    "warnings": [
      {
        "name": "WARNING - California Proposition 65",
        "value": "WARNING:&nbsp;This product can expose you to chemicals including Styrene, which is known to the State of California to cause cancer, and Bisphenol-A, which is known to the State of California to cause birth defects or other reproductive harm. For more information go to&nbsp;www.P65Warnings.ca.gov."
      },
      {
        "name": "State Chemical Disclosure",
        "value": "This product can expose you to chemicals including Styrene, which is known to the State of California to cause cancer and/or reproductive harm. For more information, go to www.P65Warnings.ca.gov."
      }
    ],
    "warranty": {
      "text": "2 Year Limited",
      "url": "https://www.blackanddeckerappliances.com/About-Us/Consumer-Services.aspx"
    },
    "image_count": 13,
    "variants": [],
    "options": [],
    "ingredients": null
  }
}
```
