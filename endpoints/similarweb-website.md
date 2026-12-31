# Similarweb Website Traffic

Get Similarweb's traffic data for a website by domain or URL. Returns estimated visits, engagement, traffic sources, ranks, top countries, audience demographics and interests, competitors, keywords, referrals, social networks, display ads, technologies and company details.

## Endpoint

```
GET /v1/similarweb/website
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
| `domain` | Yes | Website domain or URL (e.g. `shopify.com`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `website` | object | The website |
| `website.domain` | string | Website domain |
| `website.url` | string | Similarweb page URL |
| `website.snapshot_date` | string | First day of the month the data covers |
| `website.description` | string | Website description |
| `website.category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `website.favicon` | string | Favicon URL |
| `website.desktop_screenshot_url` | string | URL of a desktop screenshot of the website |
| `website.mobile_screenshot_url` | string | URL of a mobile screenshot of the website |
| `website.has_google_analytics_data` | boolean | Whether the website shares its Google Analytics data with Similarweb |
| `website.is_google_analytics_discrepant` | boolean | Whether Similarweb's figures differ widely from the website's Google Analytics data |
| `website.has_invalid_traffic_data` | boolean | Whether Similarweb marks the website's traffic data as invalid |
| `website.traffic` | object | Visits and engagement |
| `website.traffic.visits` | integer | Estimated visits in the latest month |
| `website.traffic.visits_change` | number | Change in visits from the previous month, as a fraction (`0.5` is 50% more) |
| `website.traffic.bounce_rate` | number | Share of visits that view a single page, as a fraction |
| `website.traffic.pages_per_visit` | number | Average number of pages viewed per visit |
| `website.traffic.average_visit_duration_seconds` | integer | Average visit duration in seconds |
| `website.traffic.visits_scale` | string | Size bracket the visits fall in (e.g. `<100M`) |
| `website.traffic.monthly_visits` | array | Visits by month |
| `website.traffic.monthly_visits[].month` | string | Month (YYYY-MM) |
| `website.traffic.monthly_visits[].visits` | integer | Estimated visits in the month |
| `website.traffic.monthly_visits[].visits_change` | number | Change in visits from the previous month, as a fraction (`0.5` is 50% more) |
| `website.traffic.monthly_visits[].is_derived` | boolean | Whether the visits are worked out from the following month's visits and change |
| `website.traffic.compared_with` | array | Domains of the competitors the traffic is compared with |
| `website.traffic_sources` | array | Channels that bring visits to the website |
| `website.traffic_sources[].source` | string | `organic`, `direct`, `mail`, `paid`, `referrals`, `ads`, `social_paid`, `social_organic`, `gen_ai` or `affiliate` |
| `website.traffic_sources[].share` | number | Share of desktop visits from the channel, as a fraction |
| `website.traffic_sources[].rank` | integer | Rank of the channel among the website's top three |
| `website.traffic_sources[].is_most_underutilized` | boolean | Whether Similarweb names it the website's most underutilized channel |
| `website.ranks` | object | Global, country and category ranks |
| `website.ranks.global_rank` | integer | Rank among websites worldwide |
| `website.ranks.global_rank_previous` | integer | Global rank in the previous month |
| `website.ranks.global_rank_change` | integer | Places moved in the global rank since the previous month; positive is up |
| `website.ranks.country` | string | 2-letter code of the country the country rank is for |
| `website.ranks.country_rank` | integer | Rank among websites in `country` |
| `website.ranks.country_rank_previous` | integer | Country rank in the previous month |
| `website.ranks.country_rank_change` | integer | Places moved in the country rank since the previous month; positive is up |
| `website.ranks.category_rank` | integer | Rank among websites in the same category |
| `website.ranks.category_rank_previous` | integer | Category rank in the previous month |
| `website.ranks.category_rank_change` | integer | Places moved in the category rank since the previous month; positive is up |
| `website.ranks.global_rank_history` | array | Global rank by month |
| `website.ranks.global_rank_history[].month` | string | Month (YYYY-MM) |
| `website.ranks.global_rank_history[].rank` | integer | Global rank in the month |
| `website.ranks.country_rank_history` | array | Country rank by month |
| `website.ranks.country_rank_history[].month` | string | Month (YYYY-MM) |
| `website.ranks.country_rank_history[].rank` | integer | Country rank in the month |
| `website.ranks.category_rank_history` | array | Category rank by month |
| `website.ranks.category_rank_history[].month` | string | Month (YYYY-MM) |
| `website.ranks.category_rank_history[].rank` | integer | Category rank in the month |
| `website.ranks.global_rank_neighbours` | array | Websites around this one in the global ranking |
| `website.ranks.global_rank_neighbours[].rank` | integer | Global rank |
| `website.ranks.global_rank_neighbours[].domain` | string | Website domain |
| `website.ranks.country_rank_neighbours` | array | Websites around this one in the country ranking |
| `website.ranks.country_rank_neighbours[].rank` | integer | Country rank |
| `website.ranks.country_rank_neighbours[].domain` | string | Website domain |
| `website.ranks.category_rank_neighbours` | array | Websites around this one in the category ranking |
| `website.ranks.category_rank_neighbours[].rank` | integer | Category rank |
| `website.ranks.category_rank_neighbours[].domain` | string | Website domain |
| `website.geography` | object | Countries the visits come from |
| `website.geography.country_count` | integer | Number of countries the visits come from |
| `website.geography.top_countries` | array | Countries with the most visits |
| `website.geography.top_countries[].country` | string | 2-letter country code |
| `website.geography.top_countries[].share` | number | Share of visits from the country, as a fraction |
| `website.geography.top_countries[].share_change` | number | Change in visits from the country since the previous month, as a fraction (`0.5` is 50% more) |
| `website.demographics` | object | Age and gender of the visitors |
| `website.demographics.age` | array | Visitors by age group |
| `website.demographics.age[].age_min` | integer | Youngest age in the group |
| `website.demographics.age[].age_max` | integer | Oldest age in the group |
| `website.demographics.age[].share` | number | Share of visitors in the age group, as a fraction |
| `website.demographics.gender` | object | Visitors by gender |
| `website.demographics.gender.male` | number | Share of visitors who are male, as a fraction |
| `website.demographics.gender.female` | number | Share of visitors who are female, as a fraction |
| `website.interests` | object | Interests of the website's audience |
| `website.interests.website_count` | integer | Number of other websites in the audience's interests |
| `website.interests.top_websites` | array | Other websites the audience visits |
| `website.interests.top_websites[].domain` | string | Website domain |
| `website.interests.top_websites[].favicon` | string | Favicon URL |
| `website.interests.top_topics` | array | Topics the audience is interested in |
| `website.interests.top_categories` | array | IDs of the website categories the audience is interested in |
| `website.competitors` | array | Websites that compete with this one, closest match at the top |
| `website.competitors[].domain` | string | Website domain |
| `website.competitors[].affinity` | number | Similarity to the website, from 0 to 1; the closest competitor is 1 |
| `website.competitors[].category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `website.competitors[].category_rank` | integer | Rank among websites in the same category |
| `website.competitors[].has_google_analytics_data` | boolean | Whether the website shares its Google Analytics data with Similarweb |
| `website.competitors[].has_invalid_traffic_data` | boolean | Whether Similarweb marks the website's traffic data as invalid |
| `website.competitors[].favicon` | string | Favicon URL |
| `website.keywords` | object | Search traffic and keywords |
| `website.keywords.organic_share` | number | Share of search traffic that is organic, as a fraction |
| `website.keywords.paid_share` | number | Share of search traffic that is paid, as a fraction |
| `website.keywords.keyword_count` | integer | Number of search keywords that bring visits |
| `website.keywords.top_keywords` | array | Top search keywords |
| `website.keywords.top_keywords[].keyword` | string | Search keyword |
| `website.keywords.top_keywords[].cpc` | number | Cost per click of the keyword |
| `website.referrals` | object | Websites that send visits to this one and receive visits from it |
| `website.referrals.incoming_site_count` | integer | Number of websites that send visits |
| `website.referrals.top_incoming_sites` | array | Websites that send the most visits |
| `website.referrals.top_incoming_sites[].domain` | string | Website domain |
| `website.referrals.top_incoming_sites[].share` | number | Share of referral visits that come from the domain, as a fraction |
| `website.referrals.top_incoming_sites[].is_locked` | boolean | Whether Similarweb hides the domain |
| `website.referrals.top_incoming_sites[].favicon` | string | Favicon URL |
| `website.referrals.top_incoming_categories` | array | Website categories that send the most visits |
| `website.referrals.top_incoming_categories[].category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `website.referrals.top_incoming_categories[].share` | number | Share of referral visits that come from the category, as a fraction |
| `website.referrals.outgoing_site_count` | integer | Number of websites that receive visits |
| `website.referrals.top_outgoing_sites` | array | Websites that receive the most visits |
| `website.referrals.top_outgoing_sites[].domain` | string | Website domain |
| `website.referrals.top_outgoing_sites[].share` | number | Share of outgoing visits that go to the domain, as a fraction |
| `website.referrals.top_outgoing_sites[].is_locked` | boolean | Whether Similarweb hides the domain |
| `website.referrals.top_outgoing_sites[].favicon` | string | Favicon URL |
| `website.referrals.top_outgoing_categories` | array | Website categories that receive the most visits |
| `website.referrals.top_outgoing_categories[].category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `website.referrals.top_outgoing_categories[].share` | number | Share of outgoing visits that go to the category, as a fraction |
| `website.social` | object | Social networks that send visits |
| `website.social.network_count` | integer | Number of social networks that send visits |
| `website.social.top_networks` | array | Social networks that send the most visits |
| `website.social.top_networks[].name` | string | Social network name |
| `website.social.top_networks[].share` | number | Share of social visits that come from the network, as a fraction |
| `website.ads` | object | Display advertising for the website |
| `website.ads.ad_site_count` | integer | Number of websites that show its ads |
| `website.ads.ad_network_count` | integer | Number of ad networks that carry its ads |
| `website.ads.top_ad_sites` | array | Websites that show its ads and send the most visits |
| `website.ads.top_ad_sites[].domain` | string | Website domain |
| `website.ads.top_ad_sites[].share` | number | Share of display ad visits that come from the domain, as a fraction |
| `website.ads.top_ad_sites[].is_locked` | boolean | Whether Similarweb hides the domain |
| `website.ads.top_ad_sites[].favicon` | string | Favicon URL |
| `website.ads.has_more_ads` | boolean | Whether the website has more ads than the ones in `recent_ads` |
| `website.ads.recent_ads` | array | Recent display ads |
| `website.ads.recent_ads[].creative_id` | string | Ad creative ID |
| `website.ads.recent_ads[].image_url` | string | Ad image URL |
| `website.ads.recent_ads[].width` | integer | Ad width in pixels |
| `website.ads.recent_ads[].height` | integer | Ad height in pixels |
| `website.ads.recent_ads[].active_days` | integer | Number of days the ad was active |
| `website.technologies` | object | Technologies the website uses |
| `website.technologies.technology_count` | integer | Number of technologies the website uses |
| `website.technologies.category_count` | integer | Number of technology categories the website uses |
| `website.technologies.categories` | array | Technologies by category |
| `website.technologies.categories[].category_id` | string | Technology category ID (e.g. `advertising`) |
| `website.technologies.categories[].top_technology` | string | Main technology in the category (e.g. `Google Analytics`) |
| `website.technologies.categories[].top_technology_logo` | string | Logo URL of the main technology |
| `website.technologies.categories[].technology_count` | integer | Number of technologies the website uses in the category |
| `website.company` | object | The company behind the website |
| `website.company.name` | string | Company name |
| `website.company.year_founded` | integer | Year the company was founded |
| `website.company.headquarters_country` | string | 2-letter code of the headquarters country |
| `website.company.headquarters_state_code` | integer | Numeric code of the headquarters state (e.g. `8406` for California) |
| `website.company.headquarters_city` | string | Headquarters city |
| `website.company.employees_min` | integer | Lower end of the employee range |
| `website.company.employees_max` | integer | Upper end of the employee range |
| `website.company.revenue_min` | integer | Lower end of the annual revenue range |
| `website.company.revenue_max` | integer | Upper end of the annual revenue range |
| `website.company.revenue_currency` | string | Currency code of the revenue figures |
| `website.company.category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `website.company.parent_domain` | string | Domain of the parent company |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/website?domain=allbirds.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/website",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "allbirds.com"}
)
print(response.json())
```

## Example Response

```json
{
  "website": {
    "domain": "allbirds.com",
    "url": "https://www.similarweb.com/website/allbirds.com/",
    "snapshot_date": "2026-11-01",
    "description": "The world’s most comfortable shoes, made with natural materials like merino wool, eucalyptus tree fiber, and sugar cane, Allbirds has created the comfiest shoes on the planet.",
    "category_id": "lifestyle/fashion_and_apparel",
    "favicon": "https://site-images.similarcdn.com/image?url=allbirds.com&t=2&s=1&h=eb9bbb9c4dadb0cdcc2a412f288351e48299f630cbff6de2f471e0b4c4bd0e84",
    "desktop_screenshot_url": "https://site-images.similarcdn.com/image?url=allbirds.com&t=1&s=1&h=eb9bbb9c4dadb0cdcc2a412f288351e48299f630cbff6de2f471e0b4c4bd0e84",
    "mobile_screenshot_url": "https://site-images.similarcdn.com/image?url=allbirds.com&t=4&s=1&h=eb9bbb9c4dadb0cdcc2a412f288351e48299f630cbff6de2f471e0b4c4bd0e84",
    "has_google_analytics_data": false,
    "is_google_analytics_discrepant": false,
    "has_invalid_traffic_data": false,
    "traffic": {
      "visits": 1386434,
      "visits_change": 1.695827,
      "bounce_rate": 0.300883,
      "pages_per_visit": 5.706179,
      "average_visit_duration_seconds": 144,
      "visits_scale": "<100M",
      "monthly_visits": [
        {
          "month": "2026-10",
          "visits": 514289,
          "visits_change": 0.111921,
          "is_derived": true
        },
        {
          "month": "2026-09",
          "visits": 462523,
          "visits_change": -0.172668,
          "is_derived": true
        }
      ],
      "compared_with": [
        "kizik.com",
        "vessi.com",
        "on.com",
        "vivaia.com"
      ]
    },
    "traffic_sources": [
      {
        "source": "organic",
        "share": 0.292665,
        "rank": 1,
        "is_most_underutilized": false
      },
      {
        "source": "direct",
        "share": null,
        "rank": 2,
        "is_most_underutilized": false
      }
    ],
    "ranks": {
      "global_rank": 29727,
      "global_rank_previous": 78106,
      "global_rank_change": 48379,
      "country": "US",
      "country_rank": 6340,
      "country_rank_previous": 17147,
      "country_rank_change": 10807,
      "category_rank": 342,
      "category_rank_previous": 626,
      "category_rank_change": 284,
      "global_rank_history": [
        {
          "month": "2026-09",
          "rank": 86630
        },
        {
          "month": "2026-10",
          "rank": 78106
        }
      ],
      "country_rank_history": [
        {
          "month": "2026-09",
          "rank": 19984
        },
        {
          "month": "2026-10",
          "rank": 17147
        }
      ],
      "category_rank_history": [
        {
          "month": "2026-09",
          "rank": 709
        },
        {
          "month": "2026-10",
          "rank": 626
        }
      ],
      "global_rank_neighbours": [
        {
          "rank": 29725,
          "domain": "stevehoffman.tv"
        },
        {
          "rank": 29726,
          "domain": "bcp.gov.py"
        }
      ],
      "country_rank_neighbours": [
        {
          "rank": 6338,
          "domain": "stihlusa.com"
        },
        {
          "rank": 6339,
          "domain": "anipm.pk"
        }
      ],
      "category_rank_neighbours": [
        {
          "rank": 340,
          "domain": "bealls.com"
        },
        {
          "rank": 341,
          "domain": "suitsupply.com"
        }
      ]
    },
    "geography": {
      "country_count": 23,
      "top_countries": [
        {
          "country": "US",
          "share": 0.944107,
          "share_change": 1.566273
        },
        {
          "country": "IN",
          "share": 0.011845,
          "share_change": -0.103847
        }
      ]
    },
    "demographics": {
      "age": [
        {
          "age_min": 18,
          "age_max": 24,
          "share": 0.077236
        },
        {
          "age_min": 25,
          "age_max": 34,
          "share": 0.237708
        }
      ],
      "gender": {
        "male": 0.437248,
        "female": 0.562752
      }
    },
    "interests": {
      "website_count": 10,
      "top_websites": [
        {
          "domain": "allbirds.attn.tv",
          "favicon": "https://site-images.similarcdn.com/image?url=allbirds.attn.tv&t=2&s=1&h=728c4e62c8a352f6b2a8bdb29f1b9fd01f96851300945ca97eabbf49a10c3920"
        },
        {
          "domain": "rothys.com",
          "favicon": "https://site-images.similarcdn.com/image?url=rothys.com&t=2&s=1&h=f11e7dd803b41785f1d05df6fc0746e4905c29e8073321835bb3296cf90447ae"
        }
      ],
      "top_topics": [
        "shopping",
        "news",
        "clothing",
        "shop",
        "fashion"
      ],
      "top_categories": [
        "lifestyle/fashion_and_apparel",
        "news_and_media",
        "computers_electronics_and_technology/computers_electronics_and_technology"
      ]
    },
    "competitors": [
      {
        "domain": "kizik.com",
        "affinity": 1.0,
        "category_id": "news_and_media",
        "category_rank": 1302,
        "has_google_analytics_data": false,
        "has_invalid_traffic_data": false,
        "favicon": "https://site-images.similarcdn.com/image?url=kizik.com&t=2&s=1&h=d5ffb5c23fe263c95c13afc3a6ac68b25933e27725adeb01e520a37bf8a3bd78"
      },
      {
        "domain": "vessi.com",
        "affinity": 0.956522,
        "category_id": "food_and_drink/restaurants_and_delivery",
        "category_rank": 224,
        "has_google_analytics_data": false,
        "has_invalid_traffic_data": false,
        "favicon": "https://site-images.similarcdn.com/image?url=vessi.com&t=2&s=1&h=75386d6c55cfb1c9e6dcc7662b6d40e776e4a38869f75b1228d64af3624807d2"
      }
    ],
    "keywords": {
      "organic_share": 0.92189,
      "paid_share": 0.07811,
      "keyword_count": 708,
      "top_keywords": [
        {
          "keyword": "allbirds",
          "cpc": 0.93
        },
        {
          "keyword": "allbirds shoes",
          "cpc": 0.58
        }
      ]
    },
    "referrals": {
      "incoming_site_count": 26,
      "top_incoming_sites": [
        {
          "domain": "amazon.com",
          "share": 0.039645,
          "is_locked": false,
          "favicon": "https://site-images.similarcdn.com/image?url=amazon.com&t=2&s=1&h=43a07f575342a8fbb74cd3ca3ebf33760f2fbfbff603546fb4f7208244147dcc"
        },
        {
          "domain": "newbalance.com",
          "share": 0.039645,
          "is_locked": false,
          "favicon": "https://site-images.similarcdn.com/image?url=newbalance.com&t=2&s=1&h=d833c37f2178db0b43a805e00126b7f23df899747053b6b494780e7547603409"
        }
      ],
      "top_incoming_categories": [
        {
          "category_id": "sports/sports",
          "share": 0.080002
        },
        {
          "category_id": "lifestyle/fashion_and_apparel",
          "share": 0.04587
        }
      ],
      "outgoing_site_count": 12,
      "top_outgoing_sites": [
        {
          "domain": "bombas.com",
          "share": 0.012173,
          "is_locked": false,
          "favicon": "https://site-images.similarcdn.com/image?url=bombas.com&t=2&s=1&h=81642b59aa0b0319b1d22cbb5b9c5b8177058f8abb0aa23e4b8ec75cc3884383"
        },
        {
          "domain": "getredo.com",
          "share": 0.006884,
          "is_locked": false,
          "favicon": "https://site-images.similarcdn.com/image?url=getredo.com&t=2&s=1&h=9547d3ce2a8e9bf3ed859a1e83752e9337b2fd23eb3ad6c8f8ca9d23cce671b9"
        }
      ],
      "top_outgoing_categories": [
        {
          "category_id": "e-commerce_and_shopping",
          "share": 0.920159
        },
        {
          "category_id": "lifestyle/fashion_and_apparel",
          "share": 0.046344
        }
      ]
    },
    "social": {
      "network_count": 5,
      "top_networks": [
        {
          "name": "Facebook",
          "share": 0.459706
        },
        {
          "name": "Reddit",
          "share": 0.272347
        }
      ]
    },
    "ads": {
      "ad_site_count": 16,
      "ad_network_count": 3,
      "top_ad_sites": [
        {
          "domain": "moonsift.com",
          "share": 0.049891,
          "is_locked": false,
          "favicon": "https://site-images.similarcdn.com/image?url=moonsift.com&t=2&s=1&h=a93713311d41987e9450c5270e07d5d191186231434d3f299006aa587e5650be"
        },
        {
          "domain": "shomp.com",
          "share": 0.049891,
          "is_locked": false,
          "favicon": "https://site-images.similarcdn.com/image?url=shomp.com&t=2&s=1&h=9be7c1409015a61e506d6efa9a9aef00b88e091d55dd067e7dccebef543ce316"
        }
      ],
      "has_more_ads": false,
      "recent_ads": []
    },
    "technologies": {
      "technology_count": 140,
      "category_count": 22,
      "categories": [
        {
          "category_id": "advertising",
          "top_technology": "DoubleClick",
          "top_technology_logo": "https://s3.amazonaws.com/s3-static-us-east-1.similarweb.com/technographics/id=239",
          "technology_count": 44
        },
        {
          "category_id": "conversion_and_analytics",
          "top_technology": "Google Analytics",
          "top_technology_logo": "https://s3.amazonaws.com/s3-static-us-east-1.similarweb.com/technographics/id=1",
          "technology_count": 23
        }
      ]
    },
    "company": {
      "name": "AllBirds",
      "year_founded": 2015,
      "headquarters_country": "US",
      "headquarters_state_code": 8406,
      "headquarters_city": "San Francisco",
      "employees_min": 201,
      "employees_max": 500,
      "revenue_min": 200000000,
      "revenue_max": 500000000,
      "revenue_currency": "USD",
      "category_id": "lifestyle/fashion_and_apparel",
      "parent_domain": "allbirds.com"
    }
  }
}
```
