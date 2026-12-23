# G2 Product Pricing

Get a G2 product's pricing by slug or URL. Returns every plan with price, unit, description and included features, plus pricing notes, the deal, pricing FAQs, an AI value summary and reviews that discuss pricing.

## Endpoint

```
GET /v1/g2/product/pricing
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
| `product` | Yes | Product slug (e.g. `slack`) or G2 product URL |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `product` | object | The product |
| `product.slug` | string | Product slug |
| `product.name` | string | Product name |
| `product.url` | string | URL of the product's pricing page |
| `plans` | array | Array of pricing plans |
| `plans[].name` | string | Plan name |
| `plans[].price` | string | Price as displayed |
| `plans[].price_amount` | number | Price as a number |
| `plans[].currency_symbol` | string | Currency symbol of the price |
| `plans[].unit` | string | Pricing unit (e.g. `Flat Rate Per Month`) |
| `plans[].description` | string | Plan description |
| `plans[].features` | array | Features included in the plan |
| `pricing_notes` | array | Additional pricing text from the pricing page |
| `plans_summary` | array | Each plan's name and price as displayed, one line per plan |
| `rating_line` | string | Rating as displayed (e.g. `Rated 4.5 / 5`) |
| `segment_price_comparison` | array | Price comparison with similar products, by market segment |
| `ai_value_summary` | string | AI summary of what reviewers say about pricing and value |
| `deal` | string | Text of the product's G2 Deal offer |
| `faq` | array | Frequently asked questions with answers |
| `faq[].question` | string | Question |
| `faq[].answer` | string | Answer |
| `pricing_review_count` | integer | Number of reviews in `pricing_reviews` |
| `pricing_reviews` | array | Reviews shown on the pricing page |
| `pricing_reviews[].review_id` | integer | G2 review ID |
| `pricing_reviews[].review_link` | string | Review URL |
| `pricing_reviews[].title` | string | Review title |
| `pricing_reviews[].review_text` | string | Full review text, all answers combined |
| `pricing_reviews[].rating` | number | Star rating given, out of 5 |
| `pricing_reviews[].review_date` | string | Date of the review (YYYY-MM-DD) |
| `pricing_reviews[].published_date` | string | Date published (YYYY-MM-DD) |
| `pricing_reviews[].updated_date` | string | Date last updated, for an updated review (YYYY-MM-DD) |
| `pricing_reviews[].submitted_date` | string | Date first submitted, for an updated review (YYYY-MM-DD) |
| `pricing_reviews[].submitted_datetime_utc` | string | Date and time submitted (UTC) |
| `pricing_reviews[].modified_datetime_utc` | string | Date and time last modified (UTC) |
| `pricing_reviews[].answers` | array | Each question the reviewer answered, with the answer |
| `pricing_reviews[].answers[].answer` | string | Reviewer's answer |
| `pricing_reviews[].answers[].question` | string | Question asked |
| `pricing_reviews[].likes` | string | Answer to what the reviewer likes best |
| `pricing_reviews[].dislikes` | string | Answer to what the reviewer dislikes |
| `pricing_reviews[].problems_solved` | string | Answer to what problems the product solves for the reviewer |
| `pricing_reviews[].ai_summary` | string | AI summary of the review |
| `pricing_reviews[].author_name` | string | Author's display name |
| `pricing_reviews[].author_id` | integer | Reviewer's G2 user ID |
| `pricing_reviews[].author_link` | string | Reviewer's profile URL |
| `pricing_reviews[].author_avatar` | string | Reviewer's photo URL |
| `pricing_reviews[].author_job_title` | string | Reviewer's job title |
| `pricing_reviews[].author_industry` | string | Reviewer's industry |
| `pricing_reviews[].author_company_size` | string | Reviewer's company size (e.g. `Mid-Market (51-1000 emp.)`) |
| `pricing_reviews[].author_details` | array | Reviewer details as listed (job title, industry, company size) |
| `pricing_reviews[].is_anonymous` | boolean | Whether the reviewer is anonymous |
| `pricing_reviews[].is_verified` | boolean | Whether G2 validated the reviewer |
| `pricing_reviews[].is_incentivized` | boolean | Whether the reviewer received an incentive for the review |
| `pricing_reviews[].is_video_review` | boolean | Whether it is a video review |
| `pricing_reviews[].is_full_text_public` | boolean | Whether the full review text is public |
| `pricing_reviews[].is_excluded_from_score` | boolean | Whether the review is excluded from the product's G2 score |
| `pricing_reviews[].is_current_user` | boolean | Whether the reviewer is a current user of the product |
| `pricing_reviews[].review_source` | string | How the review was collected |
| `pricing_reviews[].badges` | array | Badges shown on the review |
| `pricing_reviews[].product_id` | integer | G2 product ID |
| `pricing_reviews[].product_uuid` | string | Product UUID |
| `pricing_reviews[].product_name` | string | Name of the reviewed product |
| `pricing_reviews[].seller_id` | integer | G2 seller ID |
| `pricing_reviews[].rating_scale` | integer | Top of the rating scale |
| `pricing_reviews[].rating_printed` | string | Rating as displayed (e.g. `4.5/5`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/product/pricing?product=slack" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/product/pricing",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"product": "slack"}
)
print(response.json())
```

## Example Response

```json
{
  "product": {
    "slug": "slack",
    "name": "Slack",
    "url": "https://www.g2.com/products/slack/pricing"
  },
  "plans": [
    {
      "name": "Standard",
      "price": "$6.67 per active user, per month (billed annually)",
      "price_amount": 6.67,
      "currency_symbol": "$",
      "unit": null,
      "description": "Standard includes everything in Free, and:",
      "features": [
        "Unlimited searchable message archives",
        "Unlimited apps and service integrations",
        "Custom retention policies for messages and files"
      ]
    },
    {
      "name": "Plus",
      "price": "$12.50 per active user, per month (billed annually)",
      "price_amount": 12.5,
      "currency_symbol": "$",
      "unit": null,
      "description": "Plus includes everything in Standard, and:",
      "features": [
        "SAML-based single sign-on (SSO)",
        "Compliance Exports of all messages",
        "Support for external archiving services"
      ]
    }
  ],
  "pricing_notes": [
    "Enterprise Grid\nContact Vendor for Pricing\nSlack Enterprise Grid powers the design, usage, and administration of multiple interconnected Slack workspaces across your entire company.\nPeace of mind with enterprise-grade security and compliance, such as HIPAA support and the Enterpris\nBuilt-in employee directory\nLarge scale collaboration and alignment with support for up to 500,000 users\nStreamlined administration with centralized controls and customizable policies",
    "Slack is available across three premium tiers with pricing based per user per month, outlined below:\nPro Plan: $7.25/user/month (billed annually) or $8.75/user/month (billed monthly)\nBusiness Plus Plan: $12.50/user/month (billed annually) or $15.00/user/month (billed monthly)\nEnterprise Grid: contact Slack for custom pricing details"
  ],
  "plans_summary": [
    "Free — $0 / Flat Rate Per Month",
    "Standard — Add your own price",
    "Plus — Add your own price"
  ],
  "rating_line": "Rated 4.5 / 5",
  "segment_price_comparison": [],
  "ai_value_summary": "Based on recent G2 reviews that discuss pricing and value, many reviewers say Slack is worth the cost because it centralizes communication and reduces time spent switching between tools. Reviewers frequently mention integrations and searchable history as reasons the cost feels justified, with some users reporting productivity gains from summaries and faster coordination.\nMany reviewers say Slack offers good value for active teams that rely on it daily, while some users report it feels less cost-…",
  "deal": "Exclusive savings on Slack through G2 Deals\nSlack goes beyond chat and video—it empowers teams to work more efficiently by automating everyday tasks, putting your most important conversations at the center, and connecting everyone instantly (right where they're already working).\nLimited time offer for companies with 200 or fewer users.\nHow to claim this offer\nClaim offer by clicking “Get 25% OFF” CTA and completing the checkout flow!",
  "faq": [
    {
      "question": "Is Slack free, or does it offer a free trial?",
      "answer": "Yes. According to G2 data, Slack offers a free plan with limited features. Users can upgrade to paid plans for additional capabilities. Visit the seller's official pricing page to compare plan options and features."
    },
    {
      "question": "Who is Slack pricing best suited for?",
      "answer": "Based on G2 reviewer demographics and sentiment, Slack's pricing structure suits a broad range of users but maps most clearly to specific segments. The free tier is well-suited for small startups and early-stage teams needing basic communication without budget commitment. Slack's Standard plan at $6.67 per user per month is most praised by small to mid-market businesses in technology, marketing, and consulting, where integrations and message history are critical. G2 reviews of Slack's higher tie…"
    }
  ],
  "pricing_review_count": 5,
  "pricing_reviews": [
    {
      "review_id": 9053253,
      "review_link": "https://www.g2.com/products/slack/reviews/slack-review-9053253",
      "title": "Communication Bridge For the teams",
      "review_text": "Private and public channels are very useful for the teams, and direct messages can be used instead of WhatsApp. The interface is clean and intuitive: channels, threads and search are easy to navigate, and the desktop and mobile apps feel consistent, so new people pick it up without any training. Threads keep conversations organized across our teams in different time zones, and huddles let us jump on a quick call without scheduling a meeting. Performance has been reliable for us; messages sync in…",
      "rating": 4.5,
      "review_date": "2026-12-21",
      "published_date": "2026-12-21",
      "updated_date": "2026-12-21",
      "submitted_date": "2023-12-22",
      "submitted_datetime_utc": null,
      "modified_datetime_utc": null,
      "answers": [
        {
          "answer": "Private and public channels are very useful for the teams, and direct messages can be used instead of WhatsApp. The interface is clean and intuitive: channels, threads and search are easy to navigate, and the desktop and mobile apps feel consistent, so new people pick it up without any training. Threads keep conversations organized across our teams in different time zones, and huddles let us jump on a quick call without scheduling a meeting. Performance has been reliable for us; messages sync in…",
          "question": "What do you like best about Slack?"
        }
      ],
      "likes": "Private and public channels are very useful for the teams, and direct messages can be used instead of WhatsApp. The interface is clean and intuitive: channels, threads and search are easy to navigate, and the desktop and mobile apps feel consistent, so new people pick it up without any training. Threads keep conversations organized across our teams in different time zones, and huddles let us jump on a quick call without scheduling a meeting. Performance has been reliable for us; messages sync in…",
      "dislikes": "Actually, there is no real dislike for Slack and their experience. If I had to pick something, the paid plans add up as the team grows, but given how much of our daily work runs through Slack, the value clearly justifies the cost. With many active channels, notifications also need a bit of tuning at the start, though the per-channel settings make that easy to manage.",
      "problems_solved": "Business communication and voice and video calls for the teams. With offices in different countries, we needed one place where everyone could talk, share files and follow decisions without long email chains. Slack replaced most of our internal email and messaging apps, so decisions are faster and easier to trace later. Onboarding is simple: new hires join the right channels on day one and catch up on context by reading the history, and the help center covers almost every question we have had. Si…",
      "ai_summary": null,
      "author_name": "Erdem .",
      "author_id": 4471924,
      "author_link": "https://www.g2.com/users/5f0f6990-a5f4-4267-a8bb-ac59530d05a2",
      "author_avatar": "https://lh3.googleusercontent.com/a/AAcHTtcH6O1_445qNEYvAzM_HMqhB-StMR1nJMBLREE1w4zgTA=s96-c",
      "author_job_title": "COO & CTO",
      "author_industry": null,
      "author_company_size": "Mid-Market (51-1000 emp.)",
      "author_details": [
        "COO & CTO",
        "Mid-Market (51-1000 emp.)"
      ],
      "is_anonymous": false,
      "is_verified": false,
      "is_incentivized": false,
      "is_video_review": false,
      "is_full_text_public": true,
      "is_excluded_from_score": false,
      "is_current_user": false,
      "review_source": null,
      "badges": [],
      "product_id": 3437,
      "product_uuid": "bdac866e-7e0a-490c-b679-c43570cce3ce",
      "product_name": "Slack",
      "seller_id": 469,
      "rating_scale": 5,
      "rating_printed": "4.5/5"
    }
  ]
}
```
