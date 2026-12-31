# Website Structured Data

Get the structured data on a web page by URL. Returns its JSON-LD objects and their types, tables, headings, prices, email addresses and phone numbers, and whether the page has microdata or RDFa.

## Endpoint

```
GET /v1/website/structured-data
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
| `url` | Yes | Page URL (e.g. `https://example.com/pricing`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `url` | string | Page URL after redirects |
| `jsonld` | object | JSON-LD structured data on the page |
| `jsonld.types` | array | Schema.org types in the JSON-LD (e.g. `Product`, `NewsArticle`) |
| `jsonld.objects` | array | The JSON-LD objects as they appear on the page |
| `has_microdata` | boolean | Whether the page contains microdata |
| `has_rdfa` | boolean | Whether the page contains RDFa |
| `tables` | array | Array of tables on the page |
| `tables[].headers` | array | Header cells of the table |
| `tables[].rows` | array | Table rows, each an array of cell values |
| `tables[].row_count` | integer | Number of rows in the table |
| `headings` | array | Array of headings on the page |
| `headings[].level` | integer | Heading level, 1 to 6 |
| `headings[].text` | string | Heading text |
| `emails` | array | Email addresses found on the page |
| `phone_numbers` | array | Phone numbers found on the page |
| `prices` | array | Array of prices found on the page |
| `prices[].text` | string | Price as written on the page |
| `prices[].currency` | string | Currency symbol of the price |
| `prices[].amount` | number | Price as a number |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/structured-data?url=https%3A%2F%2Fwww.allrecipes.com%2Frecipe%2F10813%2Fbest-chocolate-chip-cookies%2F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/structured-data",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.allrecipes.com/recipe/10813/best-chocolate-chip-cookies/"}
)
print(response.json())
```

## Example Response

```json
{
  "url": "https://www.allrecipes.com/recipe/10813/best-chocolate-chip-cookies/",
  "jsonld": {
    "types": [
      "AggregateRating",
      "BreadcrumbList",
      "HowToStep",
      "ImageObject",
      "ListItem",
      "NewsArticle",
      "NutritionInformation",
      "Organization",
      "Person",
      "Rating",
      "Recipe",
      "Review"
    ],
    "objects": [
      [
        {
          "@context": "http://schema.org",
          "@type": [
            "Recipe",
            "NewsArticle"
          ],
          "aggregateRating": {
            "@type": "AggregateRating",
            "ratingCount": "19366",
            "ratingValue": "4.6"
          },
          "author": [
            {
              "@type": "Person",
              "name": "Dora"
            }
          ],
          "cookTime": "PT10M",
          "dateModified": "2026-10-05T05:42:35-04:00",
          "datePublished": "1998-04-18T16:10:32-04:00",
          "description": "This classic chocolate chip cookie recipe makes deliciously buttery cookies with crisp edges, chewy middles, and gooey chocolate chips in every bite.",
          "headline": "Best Chocolate Chip Cookies",
          "image": {
            "@type": "ImageObject",
            "contentUrl": "https://www.allrecipes.com/thmb/8xwaWAHtl_QLij6D-G0Z4B1HDVA=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/10813-best-chocolate-chip-cookies-mfs-146-4x3-b108aceffa6043a1ac81c3c5a9b034c8.jpg",
            "creditText": "Dotdash Meredith Food Studio",
            "height": 1125,
            "url": "https://www.allrecipes.com/thmb/8xwaWAHtl_QLij6D-G0Z4B1HDVA=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/10813-best-chocolate-chip-cookies-mfs-146-4x3-b108aceffa6043a1ac81c3c5a9b034c8.jpg",
            "width": 1500
          },
          "keywords": "publisher-tested",
          "mainEntityOfPage": {
            "@id": "https://www.allrecipes.com/recipe/10813/best-chocolate-chip-cookies/",
            "@type": [
              "WebPage"
            ],
            "breadcrumb": {
              "@type": "BreadcrumbList",
              "itemListElement": [
                {
                  "@type": "ListItem",
                  "item": {
                    "@id": "https://www.allrecipes.com/recipes/",
                    "name": "Recipes"
                  },
                  "position": 1
                },
                {
                  "@type": "ListItem",
                  "item": {
                    "@id": "https://www.allrecipes.com/recipes/79/desserts/",
                    "name": "Desserts"
                  },
                  "position": 2
                }
              ]
            },
            "name": "Best Chocolate Chip Cookies",
            "reviewedBy": [
              {
                "@type": "Person",
                "name": "Allrecipes Test Kitchen",
                "url": "https://www.allrecipes.com/allrecipes-test-kitchen-7553892"
              }
            ]
          },
          "name": "Best Chocolate Chip Cookies",
          "nutrition": {
            "@type": "NutritionInformation",
            "calories": "146 kcal",
            "carbohydrateContent": "19 g",
            "cholesterolContent": "10 mg",
            "fatContent": "8 g",
            "fiberContent": "1 g",
            "proteinContent": "2 g",
            "saturatedFatContent": "4 g",
            "sodiumContent": "76 mg",
            "unsaturatedFatContent": "0 g"
          },
          "prepTime": "PT20M",
          "publisher": {
            "@type": "Organization",
            "brand": "Allrecipes",
            "logo": {
              "@type": "ImageObject",
              "contentUrl": "https://www.allrecipes.com/thmb/Z9lwz1y0B5aX-cemPiTgpn5YB0k=/112x112/filters:no_upscale():max_bytes(150000):strip_icc()/allrecipes_logo_schema-867c69d2999b439a9eba923a445ccfe3.png",
              "creditText": "Allrecipes",
              "height": 112,
              "width": 112
            },
            "name": "Allrecipes",
            "publishingPrinciples": "https://www.allrecipes.com/about-us-6648102#toc-editorial-guidelines",
            "sameAs": [
              "https://www.facebook.com/allrecipes",
              "https://www.instagram.com/allrecipes/",
              "https://www.pinterest.com/allrecipes/"
            ],
            "url": "https://www.allrecipes.com"
          },
          "recipeCategory": [
            "Dessert"
          ],
          "recipeCuisine": [
            "American"
          ],
          "recipeIngredient": [
            "1 cup butter, softened",
            "1 cup white sugar",
            "1 cup packed brown sugar"
          ],
          "recipeInstructions": [
            {
              "@type": "HowToStep",
              "image": [
                {
                  "@type": "ImageObject",
                  "contentUrl": "https://www.allrecipes.com/thmb/ikAh8YlzsTfWmVA6G6MRHlq7xtU=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/10813-best-chocolate-chip-cookies-ddmfs-3188-4x3-step-01-61fd6c03b33f40e0a8bd756cb56ecac1.jpg",
                  "creditText": "Dotdash Meredith Food Studios",
                  "url": "https://www.allrecipes.com/thmb/ikAh8YlzsTfWmVA6G6MRHlq7xtU=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/10813-best-chocolate-chip-cookies-ddmfs-3188-4x3-step-01-61fd6c03b33f40e0a8bd756cb56ecac1.jpg"
                }
              ],
              "text": "Gather your ingredients, making sure your butter is softened, and your eggs are room temperature."
            },
            {
              "@type": "HowToStep",
              "image": [
                {
                  "@type": "ImageObject",
                  "contentUrl": "https://www.allrecipes.com/thmb/HZVO7UCA4f6YjwRUxMm2bo5Wz2U=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/10813-best-chocolate-chip-cookies-mfs-step-2-1191-1b57f642a52849ce84a25c48363c4013.jpg",
                  "creditText": "Dotdash Meredith Food Studios",
                  "url": "https://www.allrecipes.com/thmb/HZVO7UCA4f6YjwRUxMm2bo5Wz2U=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/10813-best-chocolate-chip-cookies-mfs-step-2-1191-1b57f642a52849ce84a25c48363c4013.jpg"
                }
              ],
              "text": "Preheat the oven to 350 degrees F (175 degrees C). Beat butter, white sugar, and brown sugar together in a large bowl with an electric mixer until light and creamy, about 4 minutes."
            }
          ],
          "recipeYield": [
            "48",
            "4 dozen cookies"
          ],
          "review": [
            {
              "@type": "Review",
              "author": {
                "@type": "Person",
                "name": "Jen Gerbrandt"
              },
              "datePublished": "2005-11-17T15:41:13.467Z",
              "reviewBody": "I've tried a lot of different chocolate chip cookie recipes and this is the best one by far! The only change I've made is to the sugar amounts: 1/2 cup white sugar and 1 1/2 cups brown sugar-I think it makes them chewier. I omit the nuts and in my oven they take about 12 minutes to bake. So yummy!!",
              "reviewRating": {
                "@type": "Rating",
                "ratingValue": "5"
              }
            },
            {
              "@type": "Review",
              "author": {
                "@type": "Person",
                "name": "SPORTSNUT"
              },
              "datePublished": "2006-01-05T06:43:10.670Z",
              "reviewBody": "These chocolate chip cookies were very, very good. I have been trying chocolate chip cookie recipes forever to find the perfect cookie and this one is very close. They weren't too cake-like and they weren't thin and greasy, they were the perfect in-between cookie. That said, the dough is very thick once you mix all the ingredients together. A bit of advice - if you like a thinner cookie and not so cake-like, make a smaller ball of dough and when you place it on the cookie sheet be sure to flatte…",
              "reviewRating": {
                "@type": "Rating",
                "ratingValue": "5"
              }
            }
          ],
          "totalTime": "PT30M",
          "video": {
            "@type": "VideoObject",
            "contentUrl": "https://content.jwplatform.com/videos/qHQSNVCK-K3AjnAEN.mp4",
            "description": "When it comes to fresh and delicious cookies, nothing beats homemade. In this video, Nicole shows you how to make Allrecipes’s top rated recipe for chocolate chip cookies. Using a deliciously sweet cookie dough that’s beaten with brown sugar and vanilla, fold in mini chocolate chips. Once the dough has been chilled in the fridge, distribute it onto a baking sheet and bake for ten minutes in the oven. With a tender texture and a rich, buttery taste, they're the ultimate comfort snack!",
            "duration": "PT3M33S",
            "name": "How to Make the Best Chocolate Chip Cookies",
            "thumbnailUrl": "https://cdn.jwplayer.com/v2/media/qHQSNVCK/thumbnails/tibAvzY8.jpg?width=1280",
            "uploadDate": "2023-08-24T22:27:49-04:00"
          }
        }
      ]
    ]
  },
  "has_microdata": false,
  "has_rdfa": true,
  "tables": [
    {
      "headers": [
        "146",
        "Calories"
      ],
      "rows": [
        [
          "8g",
          "Fat"
        ],
        [
          "19g",
          "Carbs"
        ],
        [
          "2g",
          "Protein"
        ]
      ],
      "row_count": 3
    },
    {
      "headers": [
        "Nutrition Facts"
      ],
      "rows": [
        [
          "Servings Per Recipe 48"
        ],
        [
          "Calories 146"
        ],
        [
          "% Daily Value *"
        ]
      ],
      "row_count": 13
    }
  ],
  "headings": [
    {
      "level": 1,
      "text": "Best Chocolate Chip Cookies"
    },
    {
      "level": 2,
      "text": "Chocolate Chip Cookies Ingredients"
    }
  ],
  "emails": [],
  "phone_numbers": [],
  "prices": []
}
```
