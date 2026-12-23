# Crunchbase Company Details

Get a company's full Crunchbase profile by permalink, UUID, URL or name. Returns the description, contacts, social links, CB rank, growth and heat scores with history, funding and investment counts, founders, website traffic, technologies and the first items of every list on the profile.

## Endpoint

```
GET /v1/crunchbase/company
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
| `company` | Yes | Company permalink (e.g. airbnb), UUID, Crunchbase URL or name |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `facet_ids` | array | Data sets held on the record (e.g. `ai_insight`, `builtwith`) |
| `type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `name` | string | Company name |
| `permalink` | string | Crunchbase permalink |
| `uuid` | string | Crunchbase UUID |
| `url` | string | Crunchbase page URL |
| `image_url` | string | Image URL |
| `ipo_status` | string | `public`, `private` or `delisted` |
| `category_groups` | array | Industry groups |
| `category_groups[].type` | string | `category_group` |
| `category_groups[].name` | string | Industry group name |
| `category_groups[].permalink` | string | Crunchbase permalink |
| `category_groups[].uuid` | string | Crunchbase UUID |
| `growth_score` | integer | Growth score |
| `short_description` | string | Short description |
| `rank_principal_investor` | integer | Rank among investors (1 is top) |
| `operating_status` | string | `active` or `closed` |
| `rank_org` | integer | Rank among all organizations (1 is top) |
| `num_employees_enum` | string | Headcount band (e.g. `11-50`, `1001-5000`, `10001+`) |
| `legal_name` | string | Legal name |
| `locations` | array | Location, from city to continent |
| `locations[].type` | string | `location` |
| `locations[].name` | string | Place name |
| `locations[].permalink` | string | Crunchbase permalink |
| `locations[].uuid` | string | Crunchbase UUID |
| `locations[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `website_url` | string | Website URL |
| `rank_org_company` | integer | CB rank among companies (1 is top) |
| `company_type` | string | `for_profit` or `non_profit` |
| `aliases` | array | Other names |
| `categories` | array | Industries |
| `categories[].type` | string | `category` |
| `categories[].name` | string | Industry name |
| `categories[].permalink` | string | Crunchbase permalink |
| `categories[].uuid` | string | Crunchbase UUID |
| `categories[].image_url` | string | Image URL |
| `rank_delta_d90` | number | Trend score over the last 90 days (movement in rank) |
| `title` | string | Title of the profile page |
| `heat_score` | integer | Heat score |
| `num_contacts` | integer | Number of contacts listed |
| `num_investors` | integer | Number of investors |
| `num_current_positions` | integer | Number of current team members listed |
| `aberdeen_site_it_spend` | object | Estimated IT spend |
| `aberdeen_site_it_spend.value` | integer | Amount in the original currency |
| `aberdeen_site_it_spend.currency` | string | Currency code (e.g. `USD`) |
| `aberdeen_site_it_spend.value_usd` | integer | Amount in US dollars |
| `siftery_num_products` | integer | Number of software products it uses |
| `builtwith_num_technologies_used` | integer | Number of technologies used on its website |
| `num_sub_organizations` | integer | Number of sub-organizations, such as subsidiaries |
| `heat_score_history` | object | Heat score over time |
| `heat_score_history.periods` | object | Series from 3 months to 10 years, keyed by the days between values |
| `heat_score_history.periods.i1` | object | Last 3 months, one value a day |
| `heat_score_history.periods.i1.values` | array | Values, newest first |
| `heat_score_history.periods.i1.interval` | integer | Days between values |
| `heat_score_history.periods.i2` | object | Last 6 months, one value every 2 days |
| `heat_score_history.periods.i2.values` | array | Values, newest first |
| `heat_score_history.periods.i2.interval` | integer | Days between values |
| `heat_score_history.periods.i4` | object | Last year, one value every 4 days |
| `heat_score_history.periods.i4.values` | array | Values, newest first |
| `heat_score_history.periods.i4.interval` | integer | Days between values |
| `heat_score_history.periods.i7` | object | Last 2 years, one value a week |
| `heat_score_history.periods.i7.values` | array | Values, newest first |
| `heat_score_history.periods.i7.interval` | integer | Days between values |
| `heat_score_history.periods.i18` | object | Last 5 years, one value every 18 days |
| `heat_score_history.periods.i18.values` | array | Values, newest first |
| `heat_score_history.periods.i18.interval` | integer | Days between values |
| `heat_score_history.periods.i36` | object | Last 10 years, one value every 36 days |
| `heat_score_history.periods.i36.values` | array | Values, newest first |
| `heat_score_history.periods.i36.interval` | integer | Days between values |
| `growth_score_delta_d90` | integer | Change in growth score over the last 90 days |
| `growth_score_history` | object | Growth score over time |
| `growth_score_history.periods` | object | Series from 3 months to 10 years, keyed by the days between values |
| `growth_score_history.periods.i1` | object | Last 3 months, one value a day |
| `growth_score_history.periods.i1.values` | array | Values, newest first |
| `growth_score_history.periods.i1.interval` | integer | Days between values |
| `growth_score_history.periods.i2` | object | Last 6 months, one value every 2 days |
| `growth_score_history.periods.i2.values` | array | Values, newest first |
| `growth_score_history.periods.i2.interval` | integer | Days between values |
| `growth_score_history.periods.i4` | object | Last year, one value every 4 days |
| `growth_score_history.periods.i4.values` | array | Values, newest first |
| `growth_score_history.periods.i4.interval` | integer | Days between values |
| `growth_score_history.periods.i7` | object | Last 2 years, one value a week |
| `growth_score_history.periods.i7.values` | array | Values, newest first |
| `growth_score_history.periods.i7.interval` | integer | Days between values |
| `growth_score_history.periods.i18` | object | Last 5 years, one value every 18 days |
| `growth_score_history.periods.i18.values` | array | Values, newest first |
| `growth_score_history.periods.i18.interval` | integer | Days between values |
| `growth_score_history.periods.i36` | object | Last 10 years, one value every 36 days |
| `growth_score_history.periods.i36.values` | array | Values, newest first |
| `growth_score_history.periods.i36.interval` | integer | Days between values |
| `growth_trend_365` | object | Change in growth score over the previous year, over time |
| `growth_trend_365.periods` | object | Series from 3 months to 10 years, keyed by the days between values |
| `growth_trend_365.periods.i1` | object | Last 3 months, one value a day |
| `growth_trend_365.periods.i1.values` | array | Values, newest first |
| `growth_trend_365.periods.i1.interval` | integer | Days between values |
| `growth_trend_365.periods.i2` | object | Last 6 months, one value every 2 days |
| `growth_trend_365.periods.i2.values` | array | Values, newest first |
| `growth_trend_365.periods.i2.interval` | integer | Days between values |
| `growth_trend_365.periods.i4` | object | Last year, one value every 4 days |
| `growth_trend_365.periods.i4.values` | array | Values, newest first |
| `growth_trend_365.periods.i4.interval` | integer | Days between values |
| `growth_trend_365.periods.i7` | object | Last 2 years, one value a week |
| `growth_trend_365.periods.i7.values` | array | Values, newest first |
| `growth_trend_365.periods.i7.interval` | integer | Days between values |
| `growth_trend_365.periods.i18` | object | Last 5 years, one value every 18 days |
| `growth_trend_365.periods.i18.values` | array | Values, newest first |
| `growth_trend_365.periods.i18.interval` | integer | Days between values |
| `growth_trend_365.periods.i36` | object | Last 10 years, one value every 36 days |
| `growth_trend_365.periods.i36.values` | array | Values, newest first |
| `growth_trend_365.periods.i36.interval` | integer | Days between values |
| `heat_trend_365` | object | Change in heat score over the previous year, over time |
| `heat_trend_365.periods` | object | Series from 3 months to 10 years, keyed by the days between values |
| `heat_trend_365.periods.i1` | object | Last 3 months, one value a day |
| `heat_trend_365.periods.i1.values` | array | Values, newest first |
| `heat_trend_365.periods.i1.interval` | integer | Days between values |
| `heat_trend_365.periods.i2` | object | Last 6 months, one value every 2 days |
| `heat_trend_365.periods.i2.values` | array | Values, newest first |
| `heat_trend_365.periods.i2.interval` | integer | Days between values |
| `heat_trend_365.periods.i4` | object | Last year, one value every 4 days |
| `heat_trend_365.periods.i4.values` | array | Values, newest first |
| `heat_trend_365.periods.i4.interval` | integer | Days between values |
| `heat_trend_365.periods.i7` | object | Last 2 years, one value a week |
| `heat_trend_365.periods.i7.values` | array | Values, newest first |
| `heat_trend_365.periods.i7.interval` | integer | Days between values |
| `heat_trend_365.periods.i18` | object | Last 5 years, one value every 18 days |
| `heat_trend_365.periods.i18.values` | array | Values, newest first |
| `heat_trend_365.periods.i18.interval` | integer | Days between values |
| `heat_trend_365.periods.i36` | object | Last 10 years, one value every 36 days |
| `heat_trend_365.periods.i36.values` | array | Values, newest first |
| `heat_trend_365.periods.i36.interval` | integer | Days between values |
| `heat_score_delta_d90` | integer | Change in heat score over the last 90 days |
| `semrush_visits_latest_month` | integer | Website visits in the latest month |
| `semrush_visits_mom_pct` | number | Month-over-month change in website visits, as a fraction (0.05 is 5%) |
| `num_funding_rounds` | integer | Number of funding rounds raised |
| `last_funding_type` | string | Type of the last funding round (e.g. `seed`, `series_b`, `post_ipo_debt`) |
| `facebook` | string | Facebook page URL |
| `linkedin` | string | LinkedIn page URL |
| `twitter` | string | X (Twitter) profile URL |
| `num_investments` | integer | Number of investments made |
| `num_lead_investments` | integer | Number of investments led |
| `num_portfolio_organizations` | integer | Number of portfolio companies |
| `contact_email` | string | Contact email address |
| `phone_number` | string | Contact phone number |
| `description` | string | Full description |
| `website` | string | Website URL |
| `stock_link` | object | Stock quote link |
| `stock_link.label` | string | Exchange and stock symbol (e.g. `NASDAQ:ABNB`) |
| `stock_link.url` | string | Stock quote page URL |
| `ipqwery_popular_patent_category` | string | Most common patent class (e.g. `g06`) |
| `ipqwery_popular_trademark_class` | string | Most common trademark class (e.g. `c43`) |
| `ipqwery_num_trademark_registered` | integer | Number of registered trademarks |
| `ipqwery_num_patent_granted` | integer | Number of granted patents |
| `hubs` | array | Hubs the company is in |
| `hubs[].type` | string | `hub` |
| `hubs[].name` | string | Hub name |
| `hubs[].permalink` | string | Crunchbase permalink |
| `hubs[].uuid` | string | Crunchbase UUID |
| `hubs[].url` | string | Crunchbase page URL |
| `hubs[].image_url` | string | Image URL |
| `hub_tags` | array | Hub tags (e.g. `unicorn`, `exited_unicorn`) |
| `location_groups` | array | Regions it belongs to (e.g. `San Francisco Bay Area`) |
| `location_groups[].type` | string | `location` |
| `location_groups[].name` | string | Region name |
| `location_groups[].permalink` | string | Crunchbase permalink |
| `location_groups[].uuid` | string | Crunchbase UUID |
| `location_groups[].location_type` | string | Level of the place: `city`, `region`, `country`, `continent` or `group` |
| `founders` | array | Founders |
| `founders[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `founders[].name` | string | Founder's name |
| `founders[].permalink` | string | Crunchbase permalink |
| `founders[].uuid` | string | Crunchbase UUID |
| `founders[].url` | string | Crunchbase page URL |
| `founders[].image_url` | string | Image URL |
| `bombora_last_updated` | string | Date the intent topics were updated (YYYY-MM-DD) |
| `listed_stock_symbol` | string | Exchange and stock symbol (e.g. `NASDAQ:ABNB`) |
| `num_articles` | integer | Number of news articles |
| `semrush_last_updated` | string | Date the website visit figures were updated (YYYY-MM-DD) |
| `num_current_advisor_positions` | integer | Number of current board members and advisors listed |
| `num_lead_investors` | integer | Number of investors that led a round |
| `num_diversity_spotlight_investments` | integer | Number of investments in diversity spotlight companies |
| `apptopia_total_downloads` | integer | Monthly downloads across its mobile apps |
| `apptopia_total_downloads_mom_pct` | number | Month-over-month change in app downloads, as a fraction (0.05 is 5%) |
| `num_acquisitions` | integer | Number of acquisitions made |
| `num_contact_emails` | integer | Number of contact email addresses listed |
| `num_contact_phones` | integer | Number of contact phone numbers listed |
| `apptopia_total_apps` | integer | Number of mobile apps |
| `category_ranks` | object | Rank in each of the company's industries, keyed by the industry's UUID |
| `lists` | object | First items of each list on the profile |
| `lists.current_employees_preview` | array | Preview of current team members |
| `lists.current_employees_preview[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.current_employees_preview[].name` | string | Job name (person, title and company) |
| `lists.current_employees_preview[].permalink` | string | Crunchbase permalink |
| `lists.current_employees_preview[].uuid` | string | Crunchbase UUID |
| `lists.current_employees_preview[].person` | object | The person |
| `lists.current_employees_preview[].person.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.current_employees_preview[].person.name` | string | Person's name |
| `lists.current_employees_preview[].person.permalink` | string | Crunchbase permalink |
| `lists.current_employees_preview[].person.uuid` | string | Crunchbase UUID |
| `lists.current_employees_preview[].person.url` | string | Crunchbase page URL |
| `lists.current_employees_preview[].person.image_url` | string | Image URL |
| `lists.current_employees_preview[].title` | string | Job title |
| `lists.overview_key_people` | array | Key people |
| `lists.overview_key_people[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.overview_key_people[].name` | string | Job name (person, title and company) |
| `lists.overview_key_people[].permalink` | string | Crunchbase permalink |
| `lists.overview_key_people[].uuid` | string | Crunchbase UUID |
| `lists.overview_key_people[].person` | object | The person |
| `lists.overview_key_people[].person.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.overview_key_people[].person.name` | string | Person's name |
| `lists.overview_key_people[].person.permalink` | string | Crunchbase permalink |
| `lists.overview_key_people[].person.uuid` | string | Crunchbase UUID |
| `lists.overview_key_people[].person.url` | string | Crunchbase page URL |
| `lists.overview_key_people[].person.image_url` | string | Image URL |
| `lists.overview_key_people[].title` | string | Job title |
| `lists.overview_funding_rounds` | array | Funding rounds shown in the profile overview |
| `lists.overview_funding_rounds[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.overview_funding_rounds[].name` | string | Round name |
| `lists.overview_funding_rounds[].permalink` | string | Crunchbase permalink |
| `lists.overview_funding_rounds[].uuid` | string | Crunchbase UUID |
| `lists.overview_funding_rounds[].url` | string | Crunchbase page URL |
| `lists.overview_funding_rounds[].image_url` | string | Image URL |
| `lists.overview_funding_rounds[].investment_type` | string | Round type (e.g. `seed`, `series_a`, `post_ipo_debt`) |
| `lists.overview_funding_rounds[].lead_investors` | array | Lead investors |
| `lists.overview_funding_rounds[].lead_investors[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.overview_funding_rounds[].lead_investors[].name` | string | Lead investor's name |
| `lists.overview_funding_rounds[].lead_investors[].permalink` | string | Crunchbase permalink |
| `lists.overview_funding_rounds[].lead_investors[].uuid` | string | Crunchbase UUID |
| `lists.overview_funding_rounds[].lead_investors[].url` | string | Crunchbase page URL |
| `lists.overview_funding_rounds[].lead_investors[].image_url` | string | Image URL |
| `lists.investments` | array | Investments made |
| `lists.investments[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investments[].name` | string | Investment name (investor and round) |
| `lists.investments[].permalink` | string | Crunchbase permalink |
| `lists.investments[].uuid` | string | Crunchbase UUID |
| `lists.investments[].organization` | object | The organization |
| `lists.investments[].organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investments[].organization.name` | string | Organization name |
| `lists.investments[].organization.permalink` | string | Crunchbase permalink |
| `lists.investments[].organization.uuid` | string | Crunchbase UUID |
| `lists.investments[].organization.url` | string | Crunchbase page URL |
| `lists.investments[].organization.image_url` | string | Image URL |
| `lists.investments[].funding_round` | object | The funding round |
| `lists.investments[].funding_round.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investments[].funding_round.name` | string | Round name |
| `lists.investments[].funding_round.permalink` | string | Crunchbase permalink |
| `lists.investments[].funding_round.uuid` | string | Crunchbase UUID |
| `lists.investments[].funding_round.url` | string | Crunchbase page URL |
| `lists.investments[].funding_round.image_url` | string | Image URL |
| `lists.investments[].is_lead_investor` | boolean | Whether the investor led the round |
| `lists.products` | array | Products |
| `lists.products[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.products[].name` | string | Product name |
| `lists.products[].uuid` | string | Crunchbase UUID |
| `lists.products[].description` | string | Product description |
| `lists.current_advisors_preview` | array | Preview of current board members and advisors |
| `lists.current_advisors_preview[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.current_advisors_preview[].name` | string | Role name (person, title and company) |
| `lists.current_advisors_preview[].permalink` | string | Crunchbase permalink |
| `lists.current_advisors_preview[].uuid` | string | Crunchbase UUID |
| `lists.current_advisors_preview[].person` | object | The person |
| `lists.current_advisors_preview[].person.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.current_advisors_preview[].person.name` | string | Person's name |
| `lists.current_advisors_preview[].person.permalink` | string | Crunchbase permalink |
| `lists.current_advisors_preview[].person.uuid` | string | Crunchbase UUID |
| `lists.current_advisors_preview[].person.url` | string | Crunchbase page URL |
| `lists.current_advisors_preview[].person.image_url` | string | Image URL |
| `lists.current_advisors_preview[].job_type` | string | Role type (e.g. `board_member`) |
| `lists.similar_companies` | array | Similar companies |
| `lists.similar_companies[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.similar_companies[].name` | string | Company name |
| `lists.similar_companies[].permalink` | string | Crunchbase permalink |
| `lists.similar_companies[].uuid` | string | Crunchbase UUID |
| `lists.similar_companies[].url` | string | Crunchbase page URL |
| `lists.similar_companies[].image_url` | string | Image URL |
| `lists.technology_siftery_product` | array | Preview of software products it uses |
| `lists.technology_siftery_product[].uuid` | string | Crunchbase UUID |
| `lists.technology_siftery_product[].product` | object | The product |
| `lists.technology_siftery_product[].product.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.technology_siftery_product[].product.name` | string | Product name |
| `lists.technology_siftery_product[].product.uuid` | string | Crunchbase UUID |
| `lists.technology_siftery_product[].product.image_url` | string | Image URL |
| `lists.news_preview` | array | Latest news articles |
| `lists.news_preview[].posted_on` | string | Date published (YYYY-MM-DD) |
| `lists.news_preview[].publisher` | string | Publisher |
| `lists.news_preview[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_preview[].name` | string | Article headline |
| `lists.news_preview[].uuid` | string | Crunchbase UUID |
| `lists.subsidiaries` | array | Subsidiaries and other owned organizations |
| `lists.subsidiaries[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.subsidiaries[].name` | string | Ownership name (e.g. `Airbnb owns Vacaleo`) |
| `lists.subsidiaries[].permalink` | string | Crunchbase permalink |
| `lists.subsidiaries[].uuid` | string | Crunchbase UUID |
| `lists.subsidiaries[].ownee` | object | The owned organization |
| `lists.subsidiaries[].ownee.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.subsidiaries[].ownee.name` | string | Name of the owned organization |
| `lists.subsidiaries[].ownee.permalink` | string | Crunchbase permalink |
| `lists.subsidiaries[].ownee.uuid` | string | Crunchbase UUID |
| `lists.subsidiaries[].ownee.url` | string | Crunchbase page URL |
| `lists.subsidiaries[].ownee.image_url` | string | Image URL |
| `lists.subsidiaries[].ownership_type` | string | Ownership type (e.g. `subsidiary`) |
| `lists.technology_builtwith_tech_used` | array | Preview of technologies used on its website |
| `lists.technology_builtwith_tech_used[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.technology_builtwith_tech_used[].name` | string | Technology name |
| `lists.technology_builtwith_tech_used[].uuid` | string | Crunchbase UUID |
| `lists.technology_bombora_surge` | array | Preview of intent topics |
| `lists.technology_bombora_surge[].uuid` | string | Crunchbase UUID |
| `lists.technology_bombora_surge[].topic` | object | The intent topic |
| `lists.technology_bombora_surge[].topic.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.technology_bombora_surge[].topic.name` | string | Topic name |
| `lists.technology_bombora_surge[].topic.uuid` | string | Crunchbase UUID |
| `lists.technology_bombora_surge[].surge_score` | integer | Intent surge score for the topic |
| `lists.investors` | array | Investments in the company, one per investor per round |
| `lists.investors[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investors[].name` | string | Investment name (investor and round) |
| `lists.investors[].permalink` | string | Crunchbase permalink |
| `lists.investors[].uuid` | string | Crunchbase UUID |
| `lists.investors[].funding_round` | object | The funding round |
| `lists.investors[].funding_round.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investors[].funding_round.name` | string | Round name |
| `lists.investors[].funding_round.permalink` | string | Crunchbase permalink |
| `lists.investors[].funding_round.uuid` | string | Crunchbase UUID |
| `lists.investors[].funding_round.url` | string | Crunchbase page URL |
| `lists.investors[].funding_round.image_url` | string | Image URL |
| `lists.investors[].investor` | object | The investor, a firm or a person |
| `lists.investors[].investor.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investors[].investor.name` | string | Investor's name |
| `lists.investors[].investor.permalink` | string | Crunchbase permalink |
| `lists.investors[].investor.uuid` | string | Crunchbase UUID |
| `lists.investors[].investor.url` | string | Crunchbase page URL |
| `lists.investors[].investor.image_url` | string | Image URL |
| `lists.investors[].is_lead_investor` | boolean | Whether the investor led the round |
| `lists.investors[].partners` | array | Partners at the investor who worked on the investment |
| `lists.investors[].partners[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.investors[].partners[].name` | string | Partner's name |
| `lists.investors[].partners[].permalink` | string | Crunchbase permalink |
| `lists.investors[].partners[].uuid` | string | Crunchbase UUID |
| `lists.investors[].partners[].url` | string | Crunchbase page URL |
| `lists.investors[].partners[].image_url` | string | Image URL |
| `lists.key_employee_changes` | array | Key hires and departures |
| `lists.key_employee_changes[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.key_employee_changes[].uuid` | string | Crunchbase UUID |
| `lists.key_employee_changes[].image_url` | string | Image URL |
| `lists.key_employee_changes[].key_event_date` | string | Date of the event (YYYY-MM-DD) |
| `lists.key_employee_changes[].description` | string | Summary of the change |
| `lists.key_employee_changes[].press_references` | array | News articles about it |
| `lists.key_employee_changes[].press_references[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.key_employee_changes[].press_references[].name` | string | Article headline |
| `lists.key_employee_changes[].press_references[].uuid` | string | Crunchbase UUID |
| `lists.key_employee_changes[].press_references[].posted_on` | string | Date published (YYYY-MM-DD) |
| `lists.key_employee_changes[].press_references[].publisher` | string | Publisher |
| `lists.key_employee_changes[].press_references[].source_url` | string | Article URL |
| `lists.funding_rounds` | array | Funding rounds raised |
| `lists.funding_rounds[].type` | string | `funding_round` |
| `lists.funding_rounds[].name` | string | Round name (e.g. `Series A - Resy`) |
| `lists.funding_rounds[].permalink` | string | Crunchbase permalink |
| `lists.funding_rounds[].uuid` | string | Crunchbase UUID |
| `lists.funding_rounds[].url` | string | Crunchbase page URL |
| `lists.funding_rounds[].image_url` | string | Image URL |
| `lists.funding_rounds[].investment_type` | string | Round type (e.g. `seed`, `series_a`, `post_ipo_debt`) |
| `lists.funding_rounds[].num_investors` | integer | Number of investors |
| `lists.funding_rounds[].lead_investors` | array | Lead investors |
| `lists.funding_rounds[].lead_investors[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.funding_rounds[].lead_investors[].name` | string | Lead investor's name |
| `lists.funding_rounds[].lead_investors[].permalink` | string | Crunchbase permalink |
| `lists.funding_rounds[].lead_investors[].uuid` | string | Crunchbase UUID |
| `lists.funding_rounds[].lead_investors[].url` | string | Crunchbase page URL |
| `lists.funding_rounds[].lead_investors[].image_url` | string | Image URL |
| `lists.advisors` | array | Board members and advisors |
| `lists.advisors[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.advisors[].name` | string | Role name (person, title and company) |
| `lists.advisors[].permalink` | string | Crunchbase permalink |
| `lists.advisors[].uuid` | string | Crunchbase UUID |
| `lists.advisors[].person` | object | The person |
| `lists.advisors[].person.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.advisors[].person.name` | string | Person's name |
| `lists.advisors[].person.permalink` | string | Crunchbase permalink |
| `lists.advisors[].person.uuid` | string | Crunchbase UUID |
| `lists.advisors[].person.url` | string | Crunchbase page URL |
| `lists.advisors[].person.image_url` | string | Image URL |
| `lists.advisors[].job_type` | string | Role type (e.g. `board_member`) |
| `lists.advisors[].started_on` | object | Start date |
| `lists.advisors[].started_on.value` | string | Date (YYYY-MM-DD) |
| `lists.advisors[].started_on.precision` | string | How precise the date is (e.g. `year`, `month`) |
| `lists.partnerships` | array | Partnership announcements |
| `lists.partnerships[].press_references` | array | News articles about it |
| `lists.partnerships[].press_references[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.partnerships[].press_references[].name` | string | Article headline |
| `lists.partnerships[].press_references[].uuid` | string | Crunchbase UUID |
| `lists.partnerships[].press_references[].posted_on` | string | Date published (YYYY-MM-DD) |
| `lists.partnerships[].press_references[].publisher` | string | Publisher |
| `lists.partnerships[].press_references[].source_url` | string | Article URL |
| `lists.partnerships[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.partnerships[].uuid` | string | Crunchbase UUID |
| `lists.partnerships[].image_url` | string | Image URL |
| `lists.partnerships[].created_at` | string | Date and time added (UTC) |
| `lists.partnerships[].updated_at` | string | Date and time last updated (UTC) |
| `lists.partnerships[].description` | string | Summary of the partnership |
| `lists.partnerships[].key_event_date` | string | Date of the event (YYYY-MM-DD) |
| `lists.intent_topics` | array | Intent topics, with surge scores |
| `lists.intent_topics[].uuid` | string | Crunchbase UUID |
| `lists.intent_topics[].surge_score` | integer | Intent surge score for the topic |
| `lists.intent_topics[].surge_wow_growth` | number | Week-over-week change in surge score, as a fraction |
| `lists.intent_topics[].category` | string | Topic category (e.g. `technology`, `sales`) |
| `lists.intent_topics[].topic` | object | The intent topic |
| `lists.intent_topics[].topic.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.intent_topics[].topic.name` | string | Topic name |
| `lists.intent_topics[].topic.uuid` | string | Crunchbase UUID |
| `lists.intent_topics[].weeks_surging` | integer | Number of weeks the topic has been surging |
| `lists.diversity_investments` | array | Investments in diversity spotlight companies |
| `lists.diversity_investments[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.diversity_investments[].name` | string | Investment name (investor and round) |
| `lists.diversity_investments[].permalink` | string | Crunchbase permalink |
| `lists.diversity_investments[].uuid` | string | Crunchbase UUID |
| `lists.diversity_investments[].organization` | object | The organization |
| `lists.diversity_investments[].organization.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.diversity_investments[].organization.name` | string | Organization name |
| `lists.diversity_investments[].organization.permalink` | string | Crunchbase permalink |
| `lists.diversity_investments[].organization.uuid` | string | Crunchbase UUID |
| `lists.diversity_investments[].organization.url` | string | Crunchbase page URL |
| `lists.diversity_investments[].organization.image_url` | string | Image URL |
| `lists.diversity_investments[].funding_round` | object | The funding round |
| `lists.diversity_investments[].funding_round.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.diversity_investments[].funding_round.name` | string | Round name |
| `lists.diversity_investments[].funding_round.permalink` | string | Crunchbase permalink |
| `lists.diversity_investments[].funding_round.uuid` | string | Crunchbase UUID |
| `lists.diversity_investments[].funding_round.url` | string | Crunchbase page URL |
| `lists.diversity_investments[].funding_round.image_url` | string | Image URL |
| `lists.diversity_investments[].organization_diversity_spotlights` | array | Diversity spotlights of the company invested in |
| `lists.diversity_investments[].organization_diversity_spotlights[].type` | string | `diversity_spotlight` |
| `lists.diversity_investments[].organization_diversity_spotlights[].name` | string | Spotlight name (e.g. `Women Founded`) |
| `lists.diversity_investments[].organization_diversity_spotlights[].permalink` | string | Crunchbase permalink |
| `lists.diversity_investments[].organization_diversity_spotlights[].uuid` | string | Crunchbase UUID |
| `lists.profit_margin_news_events` | array | Profit margin news |
| `lists.profit_margin_news_events[].press_references` | array | News articles about it |
| `lists.profit_margin_news_events[].press_references[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.profit_margin_news_events[].press_references[].name` | string | Article headline |
| `lists.profit_margin_news_events[].press_references[].uuid` | string | Crunchbase UUID |
| `lists.profit_margin_news_events[].press_references[].posted_on` | string | Date published (YYYY-MM-DD) |
| `lists.profit_margin_news_events[].press_references[].publisher` | string | Publisher |
| `lists.profit_margin_news_events[].press_references[].source_url` | string | Article URL |
| `lists.profit_margin_news_events[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.profit_margin_news_events[].name` | string | Name of the news event |
| `lists.profit_margin_news_events[].uuid` | string | Crunchbase UUID |
| `lists.profit_margin_news_events[].key_event_date` | string | Date of the event (YYYY-MM-DD) |
| `lists.profit_margin_news_events[].current_profit_margin_value` | integer | Profit margin reported |
| `lists.profit_margin_news_events[].change_type` | string | Direction of the change (e.g. `increase`) |
| `lists.technologies` | array | Technologies used on its website |
| `lists.technologies[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.technologies[].name` | string | Technology name |
| `lists.technologies[].uuid` | string | Crunchbase UUID |
| `lists.technologies[].technology_category` | array | Technology categories (e.g. `cdn`, `payment`) |
| `lists.technologies[].num_companies_using` | integer | Number of companies using the technology |
| `lists.acquisitions` | array | Companies it acquired |
| `lists.acquisitions[].acquiree` | object | Acquired company |
| `lists.acquisitions[].acquiree.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.acquisitions[].acquiree.name` | string | Acquired company's name |
| `lists.acquisitions[].acquiree.permalink` | string | Crunchbase permalink |
| `lists.acquisitions[].acquiree.uuid` | string | Crunchbase UUID |
| `lists.acquisitions[].acquiree.url` | string | Crunchbase page URL |
| `lists.acquisitions[].acquiree.image_url` | string | Image URL |
| `lists.acquisitions[].acquiree.role` | string | `acquiree` |
| `lists.acquisitions[].type` | string | `acquisition` |
| `lists.acquisitions[].name` | string | Deal name (e.g. `GamePlanner.AI acquired by Airbnb`) |
| `lists.acquisitions[].permalink` | string | Crunchbase permalink |
| `lists.acquisitions[].uuid` | string | Crunchbase UUID |
| `lists.acquisitions[].url` | string | Crunchbase page URL |
| `lists.acquisitions[].image_url` | string | Image URL |
| `lists.revenue_change_news_events` | array | Revenue change news |
| `lists.revenue_change_news_events[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.revenue_change_news_events[].name` | string | Name of the news event |
| `lists.revenue_change_news_events[].uuid` | string | Crunchbase UUID |
| `lists.revenue_change_news_events[].key_event_date` | string | Date of the event (YYYY-MM-DD) |
| `lists.revenue_change_news_events[].change_type` | string | Direction of the change (e.g. `increase`) |
| `lists.revenue_change_news_events[].current_revenue` | object | Revenue reported |
| `lists.revenue_change_news_events[].current_revenue.value` | integer | Amount in the original currency |
| `lists.revenue_change_news_events[].current_revenue.currency` | string | Currency code (e.g. `USD`) |
| `lists.revenue_change_news_events[].current_revenue.value_usd` | integer | Amount in US dollars |
| `lists.acquisition_prediction` | array | Acquisition prediction |
| `lists.acquisition_prediction[].generated_on` | string | Date the prediction was made (YYYY-MM-DD) |
| `lists.acquisition_prediction[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.acquisition_prediction[].name` | string | Prediction name, with its date |
| `lists.acquisition_prediction[].uuid` | string | Crunchbase UUID |
| `lists.acquisition_prediction[].image_url` | string | Image URL |
| `lists.acquisition_prediction[].created_at` | string | Date and time added (UTC) |
| `lists.acquisition_prediction[].updated_at` | string | Date and time last updated (UTC) |
| `lists.layoffs` | array | Layoffs |
| `lists.layoffs[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.layoffs[].uuid` | string | Crunchbase UUID |
| `lists.layoffs[].image_url` | string | Image URL |
| `lists.layoffs[].key_event_date` | string | Date of the event (YYYY-MM-DD) |
| `lists.layoffs[].press_references` | array | News articles about it |
| `lists.layoffs[].press_references[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.layoffs[].press_references[].name` | string | Article headline |
| `lists.layoffs[].press_references[].uuid` | string | Crunchbase UUID |
| `lists.layoffs[].press_references[].posted_on` | string | Date published (YYYY-MM-DD) |
| `lists.layoffs[].press_references[].publisher` | string | Publisher |
| `lists.layoffs[].press_references[].source_url` | string | Article URL |
| `lists.layoffs[].press_references[].thumbnail` | string | Thumbnail image URL |
| `lists.product_launches` | array | Product launches |
| `lists.product_launches[].press_references` | array | News articles about it |
| `lists.product_launches[].press_references[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.product_launches[].press_references[].name` | string | Article headline |
| `lists.product_launches[].press_references[].uuid` | string | Crunchbase UUID |
| `lists.product_launches[].press_references[].posted_on` | string | Date published (YYYY-MM-DD) |
| `lists.product_launches[].press_references[].publisher` | string | Publisher |
| `lists.product_launches[].press_references[].source_url` | string | Article URL |
| `lists.product_launches[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.product_launches[].uuid` | string | Crunchbase UUID |
| `lists.product_launches[].image_url` | string | Image URL |
| `lists.product_launches[].created_at` | string | Date and time added (UTC) |
| `lists.product_launches[].updated_at` | string | Date and time last updated (UTC) |
| `lists.product_launches[].description` | string | Summary of the launch |
| `lists.product_launches[].key_event_date` | string | Date of the event (YYYY-MM-DD) |
| `lists.awards` | array | Awards |
| `lists.awards[].press_references` | array | News articles about it |
| `lists.awards[].press_references[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.awards[].press_references[].name` | string | Article headline |
| `lists.awards[].press_references[].uuid` | string | Crunchbase UUID |
| `lists.awards[].press_references[].posted_on` | string | Date published (YYYY-MM-DD) |
| `lists.awards[].press_references[].publisher` | string | Publisher |
| `lists.awards[].press_references[].source_url` | string | Article URL |
| `lists.awards[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.awards[].name` | string | Award name |
| `lists.awards[].uuid` | string | Crunchbase UUID |
| `lists.awards[].image_url` | string | Image URL |
| `lists.awards[].created_at` | string | Date and time added (UTC) |
| `lists.awards[].updated_at` | string | Date and time last updated (UTC) |
| `lists.awards[].description` | string | Summary of the award |
| `lists.awards[].key_event_date` | string | Date of the event (YYYY-MM-DD) |
| `lists.products_used` | array | Software products it uses |
| `lists.products_used[].product` | object | The product |
| `lists.products_used[].product.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.products_used[].product.name` | string | Product name |
| `lists.products_used[].product.uuid` | string | Crunchbase UUID |
| `lists.products_used[].product.image_url` | string | Image URL |
| `lists.products_used[].uuid` | string | Crunchbase UUID |
| `lists.products_used[].product_num_customers` | integer | Number of companies using the product |
| `lists.products_used[].status` | string | Usage status (e.g. `using`) |
| `lists.apps` | array | Mobile apps |
| `lists.apps[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.apps[].name` | string | App name |
| `lists.apps[].uuid` | string | Crunchbase UUID |
| `lists.apps[].image_url` | string | Image URL |
| `lists.apps[].stores` | array | App stores the app is in (e.g. `google_play`) |
| `lists.apps[].monthly_downloads` | integer | Monthly downloads |
| `lists.employees` | array | Current team members |
| `lists.employees[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.employees[].name` | string | Job name (person, title and company) |
| `lists.employees[].permalink` | string | Crunchbase permalink |
| `lists.employees[].uuid` | string | Crunchbase UUID |
| `lists.employees[].person` | object | The person |
| `lists.employees[].person.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.employees[].person.name` | string | Person's name |
| `lists.employees[].person.permalink` | string | Crunchbase permalink |
| `lists.employees[].person.uuid` | string | Crunchbase UUID |
| `lists.employees[].person.url` | string | Crunchbase page URL |
| `lists.employees[].person.image_url` | string | Image URL |
| `lists.employees[].title` | string | Job title |
| `lists.apptopia_app_summary` | array | Summary of mobile apps |
| `lists.apptopia_app_summary[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.apptopia_app_summary[].name` | string | App name |
| `lists.apptopia_app_summary[].uuid` | string | Crunchbase UUID |
| `lists.apptopia_app_summary[].image_url` | string | Image URL |
| `lists.exits` | array | Portfolio exits |
| `lists.exits[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.exits[].name` | string | Company name |
| `lists.exits[].permalink` | string | Crunchbase permalink |
| `lists.exits[].uuid` | string | Crunchbase UUID |
| `lists.exits[].url` | string | Crunchbase page URL |
| `lists.exits[].image_url` | string | Image URL |
| `lists.exits[].short_description` | string | Short description |
| `lists.earnings_change_news_events` | array | Earnings change news |
| `lists.earnings_change_news_events[].press_references` | array | News articles about it |
| `lists.earnings_change_news_events[].press_references[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.earnings_change_news_events[].press_references[].name` | string | Article headline |
| `lists.earnings_change_news_events[].press_references[].uuid` | string | Crunchbase UUID |
| `lists.earnings_change_news_events[].press_references[].posted_on` | string | Date published (YYYY-MM-DD) |
| `lists.earnings_change_news_events[].press_references[].publisher` | string | Publisher |
| `lists.earnings_change_news_events[].press_references[].source_url` | string | Article URL |
| `lists.earnings_change_news_events[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.earnings_change_news_events[].name` | string | Name of the news event |
| `lists.earnings_change_news_events[].uuid` | string | Crunchbase UUID |
| `lists.earnings_change_news_events[].change_type` | string | Direction of the change (e.g. `increase`) |
| `lists.earnings_change_news_events[].current_earnings` | object | Earnings reported |
| `lists.earnings_change_news_events[].current_earnings.value` | integer | Amount in the original currency |
| `lists.earnings_change_news_events[].current_earnings.currency` | string | Currency code (e.g. `USD`) |
| `lists.earnings_change_news_events[].current_earnings.value_usd` | integer | Amount in US dollars |
| `lists.earnings_change_news_events[].key_event_date` | string | Date of the event (YYYY-MM-DD) |
| `lists.legal_proceedings` | array | Lawsuits and legal proceedings |
| `lists.legal_proceedings[].press_references` | array | News articles about it |
| `lists.legal_proceedings[].press_references[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.legal_proceedings[].press_references[].name` | string | Article headline |
| `lists.legal_proceedings[].press_references[].uuid` | string | Crunchbase UUID |
| `lists.legal_proceedings[].press_references[].posted_on` | string | Date published (YYYY-MM-DD) |
| `lists.legal_proceedings[].press_references[].publisher` | string | Publisher |
| `lists.legal_proceedings[].press_references[].source_url` | string | Article URL |
| `lists.legal_proceedings[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.legal_proceedings[].name` | string | Proceeding name, with its date |
| `lists.legal_proceedings[].uuid` | string | Crunchbase UUID |
| `lists.legal_proceedings[].image_url` | string | Image URL |
| `lists.legal_proceedings[].created_at` | string | Date and time added (UTC) |
| `lists.legal_proceedings[].updated_at` | string | Date and time last updated (UTC) |
| `lists.legal_proceedings[].description` | string | Summary of the proceeding |
| `lists.legal_proceedings[].key_event_date` | string | Date of the event (YYYY-MM-DD) |
| `lists.offices` | array | Office openings |
| `lists.offices[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.offices[].uuid` | string | Crunchbase UUID |
| `lists.offices[].opening_press_reference` | object | News article about the opening |
| `lists.offices[].opening_press_reference.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.offices[].opening_press_reference.name` | string | Article headline |
| `lists.offices[].opening_press_reference.uuid` | string | Crunchbase UUID |
| `lists.offices[].opening_press_reference.posted_on` | string | Date published (YYYY-MM-DD) |
| `lists.offices[].opening_press_reference.publisher` | string | Publisher |
| `lists.offices[].opening_press_reference.source_url` | string | Article URL |
| `lists.offices[].opening_date` | string | Date opened (YYYY-MM-DD) |
| `lists.offices[].created_at` | string | Date and time added (UTC) |
| `lists.offices[].opening_description` | string | Summary of the opening |
| `lists.offices[].updated_at` | string | Date and time last updated (UTC) |
| `lists.news_and_activity` | object | News and activity |
| `lists.news_and_activity.count` | integer | Total number of news and activity items |
| `lists.news_and_activity.items` | array | Latest news and activity items |
| `lists.news_and_activity.items[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_and_activity.items[].name` | string | Headline of the article, or name of the record |
| `lists.news_and_activity.items[].uuid` | string | Crunchbase UUID |
| `lists.news_and_activity.items[].activity_entities` | array | Records the item is about |
| `lists.news_and_activity.items[].activity_entities[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.news_and_activity.items[].activity_entities[].name` | string | Name of the linked record |
| `lists.news_and_activity.items[].activity_entities[].permalink` | string | Crunchbase permalink |
| `lists.news_and_activity.items[].activity_entities[].uuid` | string | Crunchbase UUID |
| `lists.news_and_activity.items[].activity_entities[].url` | string | Crunchbase page URL |
| `lists.news_and_activity.items[].activity_entities[].image_url` | string | Image URL |
| `lists.news_and_activity.items[].activity_properties` | object | Details of the item |
| `lists.news_and_activity.items[].activity_properties.author_name` | string | Author's name |
| `lists.news_and_activity.items[].activity_properties.url` | string | Article URL |
| `lists.news_and_activity.items[].activity_properties.title` | string | Article headline |
| `lists.news_and_activity.items[].activity_properties.publisher` | string | Publisher |
| `lists.news_and_activity.items[].activity_date` | string | Date of the item (YYYY-MM-DD) |
| `cb_rank` | integer | CB rank among companies (1 is top), same as `rank_org_company` |
| `lists.funding_prediction` | array | Funding prediction |
| `lists.funding_prediction[].generated_on` | string | Date the prediction was made (YYYY-MM-DD) |
| `lists.funding_prediction[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.funding_prediction[].name` | string | Prediction name, with its date |
| `lists.funding_prediction[].uuid` | string | Crunchbase UUID |
| `lists.funding_prediction[].image_url` | string | Image URL |
| `lists.funding_prediction[].created_at` | string | Date and time added (UTC) |
| `lists.funding_prediction[].updated_at` | string | Date and time last updated (UTC) |
| `lists.news_preview[].thumbnail` | string | Thumbnail image URL |
| `lists.growth_prediction` | array | Growth prediction |
| `lists.growth_prediction[].generated_on` | string | Date the prediction was made (YYYY-MM-DD) |
| `lists.growth_prediction[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.growth_prediction[].name` | string | Prediction name, with its date |
| `lists.growth_prediction[].uuid` | string | Crunchbase UUID |
| `lists.growth_prediction[].image_url` | string | Image URL |
| `lists.growth_prediction[].product_launches` | array | Linked product launches |
| `lists.growth_prediction[].product_launches[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.growth_prediction[].product_launches[].uuid` | string | Crunchbase UUID |
| `lists.growth_prediction[].product_launches[].image_url` | string | Image URL |
| `lists.growth_prediction[].created_at` | string | Date and time added (UTC) |
| `lists.growth_prediction[].updated_at` | string | Date and time last updated (UTC) |
| `lists.growth_prediction[].growth_insight` | object | Linked growth insight |
| `lists.growth_prediction[].growth_insight.type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.growth_prediction[].growth_insight.name` | string | Insight name, with its date |
| `lists.growth_prediction[].growth_insight.uuid` | string | Crunchbase UUID |
| `lists.growth_prediction[].growth_insight.image_url` | string | Image URL |
| `lists.growth_prediction[].partnership_announcements` | array | Linked partnership announcements |
| `lists.growth_prediction[].partnership_announcements[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.growth_prediction[].partnership_announcements[].uuid` | string | Crunchbase UUID |
| `lists.growth_prediction[].partnership_announcements[].image_url` | string | Image URL |
| `lists.key_employee_changes[].press_references[].thumbnail` | string | Thumbnail image URL |
| `lists.ipo_prediction` | array | IPO prediction |
| `lists.ipo_prediction[].generated_on` | string | Date the prediction was made (YYYY-MM-DD) |
| `lists.ipo_prediction[].type` | string | Record type (e.g. `organization`, `person`, `funding_round`) |
| `lists.ipo_prediction[].name` | string | Prediction name, with its date |
| `lists.ipo_prediction[].uuid` | string | Crunchbase UUID |
| `lists.ipo_prediction[].image_url` | string | Image URL |
| `lists.ipo_prediction[].created_at` | string | Date and time added (UTC) |
| `lists.ipo_prediction[].updated_at` | string | Date and time last updated (UTC) |
| `lists.offices[].name` | string | Office name |
| `lists.news_and_activity.items[].activity_properties.thumbnail` | string | Thumbnail image URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/company?company=stripe" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/company",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "stripe"}
)
print(response.json())
```

## Example Response

```json
{
  "facet_ids": [
    "aberdeen",
    "ai_insight",
    "apptopia"
  ],
  "type": "organization",
  "name": "Stripe",
  "permalink": "stripe",
  "uuid": "6f83ddd7-d637-61f8-06b2-438a0037605f",
  "url": "https://www.crunchbase.com/organization/stripe",
  "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/82700c1a09d149ef87c707c065d73317",
  "ipo_status": "private",
  "category_groups": [
    {
      "type": "category_group",
      "name": "Financial Services",
      "permalink": "financial-services-d7b6",
      "uuid": "d7b67d9f-9b01-3864-1400-64fe3d4bebc3"
    }
  ],
  "growth_score": 93,
  "short_description": "Stripe provides financial infrastructure that supports online and in-person payments, billing, money movement, and financial services.",
  "rank_principal_investor": 70,
  "operating_status": "active",
  "rank_org": 101,
  "num_employees_enum": "5001-10000",
  "legal_name": "Stripe, LLC",
  "locations": [
    {
      "type": "location",
      "name": "South San Francisco",
      "permalink": "south-san-francisco-california",
      "uuid": "e3409735-6075-d2fd-fec4-669b4f9c9979",
      "location_type": "city"
    }
  ],
  "website_url": "https://stripe.com",
  "rank_org_company": 69,
  "company_type": "for_profit",
  "aliases": null,
  "categories": [
    {
      "type": "category",
      "name": "Billing",
      "permalink": "billing",
      "uuid": "dd456d82-95d9-4e89-3e19-12a629a598ad",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/31cb6b71104144f2a44c2baafdc9bebc"
    }
  ],
  "rank_delta_d90": -0.7,
  "title": "Stripe",
  "heat_score": 69,
  "num_contacts": 4732,
  "num_investors": 77,
  "num_current_positions": 306,
  "aberdeen_site_it_spend": {
    "value": 393505356,
    "currency": "USD",
    "value_usd": 393505356
  },
  "siftery_num_products": 66,
  "builtwith_num_technologies_used": 71,
  "num_sub_organizations": 8,
  "heat_score_history": {
    "periods": {
      "i1": {
        "values": [
          69,
          69,
          69
        ],
        "interval": 1
      },
      "i2": {
        "values": [
          69,
          69,
          69
        ],
        "interval": 2
      },
      "i4": {
        "values": [
          69,
          69,
          71
        ],
        "interval": 4
      },
      "i7": {
        "values": [
          69,
          71,
          72
        ],
        "interval": 7
      },
      "i18": {
        "values": [
          69,
          70,
          75
        ],
        "interval": 18
      },
      "i36": {
        "values": [
          69,
          74,
          81
        ],
        "interval": 36
      }
    }
  },
  "growth_score_delta_d90": -4,
  "growth_score_history": {
    "periods": {
      "i1": {
        "values": [
          93,
          93,
          93
        ],
        "interval": 1
      },
      "i2": {
        "values": [
          93,
          93,
          93
        ],
        "interval": 2
      },
      "i4": {
        "values": [
          93,
          93,
          93
        ],
        "interval": 4
      },
      "i7": {
        "values": [
          93,
          93,
          94
        ],
        "interval": 7
      },
      "i18": {
        "values": [
          93,
          94,
          95
        ],
        "interval": 18
      },
      "i36": {
        "values": [
          93,
          95,
          97
        ],
        "interval": 36
      }
    }
  },
  "growth_trend_365": {
    "periods": {
      "i1": {
        "values": [
          26,
          27,
          27
        ],
        "interval": 1
      },
      "i2": {
        "values": [
          26,
          28,
          28
        ],
        "interval": 2
      },
      "i4": {
        "values": [
          26,
          29,
          31
        ],
        "interval": 4
      },
      "i7": {
        "values": [
          26,
          31,
          34
        ],
        "interval": 7
      },
      "i18": {
        "values": [
          26,
          39,
          44
        ],
        "interval": 18
      },
      "i36": {
        "values": [
          26,
          46,
          67
        ],
        "interval": 36
      }
    }
  },
  "heat_trend_365": {
    "periods": {
      "i1": {
        "values": [
          -10,
          -9,
          -10
        ],
        "interval": 1
      },
      "i2": {
        "values": [
          -10,
          -10,
          -11
        ],
        "interval": 2
      },
      "i4": {
        "values": [
          -10,
          -11,
          -11
        ],
        "interval": 4
      },
      "i7": {
        "values": [
          -10,
          -10,
          -9
        ],
        "interval": 7
      },
      "i18": {
        "values": [
          -10,
          -8,
          -7
        ],
        "interval": 18
      },
      "i36": {
        "values": [
          -10,
          -6,
          -3
        ],
        "interval": 36
      }
    }
  },
  "heat_score_delta_d90": -9,
  "semrush_visits_latest_month": 124726443,
  "semrush_visits_mom_pct": -0.0263481011829673,
  "num_funding_rounds": 22,
  "last_funding_type": "secondary_market",
  "facebook": "https://www.facebook.com/StripeHQ",
  "linkedin": "https://www.linkedin.com/company/stripe",
  "twitter": "https://x.com/stripe",
  "num_investments": 99,
  "num_lead_investments": 36,
  "num_portfolio_organizations": 64,
  "contact_email": "dpo@stripe.com",
  "phone_number": "+1 888 926 2289",
  "description": "Stripe provides financial infrastructure and software that supports online and in-person payments, billing, money movement, and financial services. Its products include Payments, Checkout, Billing, Invoicing, Connect, Issuing, Treasury, Tax, Radar, and Stripe Terminal, serving businesses with different payment and revenue models. The company also provides tools for subscriptions, fraud prevention, identity verification, financial reporting, embedded finance, and cryptocurrency transactions. Stri…",
  "website": "https://stripe.com",
  "stock_link": null,
  "ipqwery_popular_patent_category": "g06",
  "ipqwery_popular_trademark_class": "c42",
  "ipqwery_num_trademark_registered": 107,
  "ipqwery_num_patent_granted": 406,
  "hubs": [
    {
      "type": "hub",
      "name": "Stripe Alumni Founded Companies",
      "permalink": "stripe-alumni-founded-companies",
      "uuid": "d15cdbe9-8146-4a49-919a-47807b814738",
      "url": "https://www.crunchbase.com/hub/stripe-alumni-founded-companies",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/82700c1a09d149ef87c707c065d73317"
    }
  ],
  "hub_tags": [
    "unicorn"
  ],
  "location_groups": [
    {
      "type": "location",
      "name": "San Francisco Bay Area",
      "permalink": "san-francisco-bay-area-california",
      "uuid": "f79bcf34-5d9e-4a01-837e-f6012edd056c",
      "location_type": "group"
    }
  ],
  "founders": [
    {
      "type": "person",
      "name": "John Collison",
      "permalink": "john-collison",
      "uuid": "3c294ebb-b42a-9f8e-5052-b32fc9041f4e",
      "url": "https://www.crunchbase.com/person/john-collison",
      "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/a87f83359c974cecbcf5076584a73ebe"
    }
  ],
  "bombora_last_updated": "2026-12-20",
  "listed_stock_symbol": null,
  "num_articles": 6703,
  "semrush_last_updated": "2026-12-11",
  "num_current_advisor_positions": 10,
  "num_lead_investors": 18,
  "num_diversity_spotlight_investments": 16,
  "apptopia_total_downloads": 214757,
  "apptopia_total_downloads_mom_pct": -0.00274902599965637,
  "num_acquisitions": 25,
  "num_contact_emails": 6233,
  "num_contact_phones": 1024,
  "apptopia_total_apps": 5,
  "category_ranks": {
    "90b4194f-1d4f-ff5c-d7a6-6b6f32ae4892": {
      "count": 498650,
      "pv_rank": 2,
      "rank": 50
    },
    "ae5718dc-8602-c733-e62b-28e6167091ad": {
      "count": 163253,
      "pv_rank": 2,
      "rank": 41
    },
    "c08b5441-a05b-9777-b7a6-012728caddd9": {
      "count": 817681,
      "pv_rank": 4,
      "rank": 16
    },
    "dd456d82-95d9-4e89-3e19-12a629a598ad": {
      "count": 19978,
      "pv_rank": 1,
      "rank": 1
    },
    "e06799a9-f789-76e7-49a7-71ee980a70ec": {
      "count": 83300,
      "pv_rank": 3,
      "rank": 12
    },
    "f6195c47-1e3b-4cce-5409-6ed62f94d43c": {
      "count": 60582,
      "pv_rank": 2,
      "rank": 3
    }
  },
  "lists": {
    "current_employees_preview": [
      {
        "type": "job",
        "name": "Steffan Tomlinson Chief Financial Officer @ Stripe",
        "permalink": "steffan-tomlinson-executive-stripe--8d0607ac",
        "uuid": "8d0607ac-8c29-4db1-af79-92a4e19bac2e",
        "person": {
          "type": "person",
          "name": "Steffan Tomlinson",
          "permalink": "steffan-tomlinson",
          "uuid": "32f387a1-0542-a49d-e985-2f210d83a965",
          "url": "https://www.crunchbase.com/person/steffan-tomlinson",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/0ac7b79c99c04ec0a4035d26896200cd"
        },
        "title": "Chief Financial Officer"
      }
    ],
    "overview_key_people": [
      {
        "type": "job",
        "name": "Steffan Tomlinson Chief Financial Officer @ Stripe",
        "permalink": "steffan-tomlinson-executive-stripe--8d0607ac",
        "uuid": "8d0607ac-8c29-4db1-af79-92a4e19bac2e",
        "person": {
          "type": "person",
          "name": "Steffan Tomlinson",
          "permalink": "steffan-tomlinson",
          "uuid": "32f387a1-0542-a49d-e985-2f210d83a965",
          "url": "https://www.crunchbase.com/person/steffan-tomlinson",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/0ac7b79c99c04ec0a4035d26896200cd"
        },
        "title": "Chief Financial Officer"
      }
    ],
    "overview_funding_rounds": [
      {
        "type": "funding_round",
        "name": "Secondary Market - Stripe",
        "permalink": "stripe-secondary-market--9d7e5ac9",
        "uuid": "9d7e5ac9-9700-4f5a-b01a-4b007c7d0707",
        "url": "https://www.crunchbase.com/funding_round/stripe-secondary-market--9d7e5ac9",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/82700c1a09d149ef87c707c065d73317",
        "investment_type": "secondary_market",
        "lead_investors": [
          {
            "type": "organization",
            "name": "Robinhood Ventures",
            "permalink": "robinhood-ventures",
            "uuid": "044cff00-d410-4551-8832-faa4d961359a",
            "url": "https://www.crunchbase.com/organization/robinhood-ventures",
            "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/180df7a11d614bdebe31b332f685135c"
          }
        ]
      }
    ],
    "investments": [
      {
        "type": "investment",
        "name": "Stripe investment in Non Equity Assistance - Vox EPower",
        "permalink": "stripe-invested-in-vox-epower-non-equity-assistance--e1fde74e--c1a5eee7",
        "uuid": "c1a5eee7-b521-467d-87c5-c928c3634caf",
        "organization": {
          "type": "organization",
          "name": "Vox EPower",
          "permalink": "vox-epower",
          "uuid": "f76a352c-360a-4267-a2b6-bce600ec0224",
          "url": "https://www.crunchbase.com/organization/vox-epower",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/945e8d66487a4efc9f452419582fb5da"
        },
        "funding_round": {
          "type": "funding_round",
          "name": "Non Equity Assistance - Vox EPower",
          "permalink": "vox-epower-non-equity-assistance--e1fde74e",
          "uuid": "e1fde74e-c988-4614-9933-194a06ab51a4",
          "url": "https://www.crunchbase.com/funding_round/vox-epower-non-equity-assistance--e1fde74e",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/945e8d66487a4efc9f452419582fb5da"
        },
        "is_lead_investor": true
      }
    ],
    "products": [
      {
        "type": "product",
        "name": "Stripe Payments",
        "uuid": "2d2101bf-be02-478f-bf85-5622fd4ddd61",
        "description": "A payment-processing platform for accepting and managing online and in-person payments across multiple currencies and payment methods."
      }
    ],
    "current_advisors_preview": [
      {
        "type": "job",
        "name": "John Collison Board Member @ Stripe",
        "permalink": "john-collison-board-member-stripe--7c93a9fc",
        "uuid": "7c93a9fc-67f2-43e8-a52a-122e2d81a00a",
        "person": {
          "type": "person",
          "name": "John Collison",
          "permalink": "john-collison",
          "uuid": "3c294ebb-b42a-9f8e-5052-b32fc9041f4e",
          "url": "https://www.crunchbase.com/person/john-collison",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/a87f83359c974cecbcf5076584a73ebe"
        },
        "job_type": "board_member"
      }
    ],
    "similar_companies": [
      {
        "type": "organization",
        "name": "Checkout.com",
        "permalink": "checkout-com",
        "uuid": "cb3fd543-f231-6909-7bcc-af87bee7ba3b",
        "url": "https://www.crunchbase.com/organization/checkout-com",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/wam8pfmhebyvp8tnnwvj"
      }
    ],
    "technology_siftery_product": [
      {
        "uuid": "51b3d72d-8283-473c-89bb-6da7f7fece62",
        "product": {
          "type": "siftery_product",
          "name": "HTML5",
          "uuid": "44fbb3b4-e7da-4a08-b981-83f46b8b2f01",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/siftery/siftery_logo_prNc7nA_qm8_k5"
        }
      }
    ],
    "news_preview": [
      {
        "posted_on": "2026-12-21",
        "publisher": "Crunchbase News",
        "type": "press_reference",
        "name": "Crunchbase Data: Buyers Are Writing Much Bigger Checks For Startups, Especially In AI",
        "uuid": "513eb4ab-a8e6-46d4-83e8-86bbe6ecaf70",
        "thumbnail": "https://news.crunchbase.com/wp-content/uploads/mergers_and_acquisitions.jpg"
      }
    ],
    "subsidiaries": [
      {
        "type": "ownership",
        "name": "Stripe owns TaxJar",
        "permalink": "stripe-owns-taxjar--8b354e20",
        "uuid": "8b354e20-5e16-4353-8671-5a41857cd042",
        "ownee": {
          "type": "organization",
          "name": "TaxJar",
          "permalink": "taxjar",
          "uuid": "13fd9135-f408-0a2e-e113-401c4251f3f8",
          "url": "https://www.crunchbase.com/organization/taxjar",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/oxcmztuoqx8fxif16x7d"
        },
        "ownership_type": "subsidiary"
      }
    ],
    "technology_builtwith_tech_used": [
      {
        "type": "builtwith_technology",
        "name": "Google Font API",
        "uuid": "35207635-a977-41c8-ad7e-e1a761e27ee9"
      }
    ],
    "technology_bombora_surge": [
      {
        "uuid": "014551a0-f42e-41a7-ac87-fd27d49c7efc",
        "topic": {
          "type": "bombora_topic",
          "name": "Program Management",
          "uuid": "fc35edae-d328-46dc-b7b4-f6950d5c1f39"
        },
        "surge_score": 100
      }
    ],
    "investors": [
      {
        "type": "investment",
        "name": "Andreessen Horowitz investment in Secondary Market - Stripe",
        "permalink": "andreessen-horowitz-invested-in-stripe-secondary-market--7590d61e--a390d837",
        "uuid": "a390d837-5203-4d88-bb79-b02e104e99f9",
        "funding_round": {
          "type": "funding_round",
          "name": "Secondary Market - Stripe",
          "permalink": "stripe-secondary-market--7590d61e",
          "uuid": "7590d61e-8f75-41fe-8a6b-301031c44d7f",
          "url": "https://www.crunchbase.com/funding_round/stripe-secondary-market--7590d61e",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/82700c1a09d149ef87c707c065d73317"
        },
        "investor": {
          "type": "organization",
          "name": "Andreessen Horowitz",
          "permalink": "andreessen-horowitz",
          "uuid": "ce91bad7-b6d8-e56e-0f45-4763c6c5ca29",
          "url": "https://www.crunchbase.com/organization/andreessen-horowitz",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/a6eb3a1422d244bb940a52ea0fea7f36"
        },
        "is_lead_investor": null,
        "partners": [
          {
            "type": "person",
            "name": "Alex Immerman",
            "permalink": "alex-immerman",
            "uuid": "0aeb8ab7-7885-4fe6-a84a-fb5d872f7526",
            "url": "https://www.crunchbase.com/person/alex-immerman",
            "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/e924867f1ead4f9184756cce87258f1e"
          }
        ]
      }
    ],
    "key_employee_changes": [
      {
        "type": "key_employee_change",
        "uuid": "15085fb1-b0ce-4596-a8fe-4ff825540886",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/86080d8baf344ed9a3abe26c2ab3aee4",
        "key_event_date": "2026-01-16",
        "description": "Lucas Dickey joined Stripe as a product builder focused on Stripe Atlas.",
        "press_references": [
          {
            "type": "press_reference",
            "name": "Tech Moves: Microsoft CVP jumps to Google; Seattle engineers launch new startup; GitHub names VP",
            "uuid": "cfd78d9b-512a-4956-9e1a-010520019fde",
            "posted_on": "2026-01-16",
            "publisher": "GeekWire",
            "source_url": "https://www.geekwire.com/2026/tech-moves-microsoft-cvp-jumps-to-google-seattle-engineers-launch-new-startup-github-names-vp/",
            "thumbnail": "https://cdn.geekwire.com/wp-content/uploads/2026/01/image-10-1.jpeg"
          }
        ]
      }
    ],
    "funding_rounds": [
      {
        "type": "funding_round",
        "name": "Series I - Stripe",
        "permalink": "stripe-series-i--485aaa1e",
        "uuid": "485aaa1e-2940-47d3-83ca-9dac04c867be",
        "url": "https://www.crunchbase.com/funding_round/stripe-series-i--485aaa1e",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/82700c1a09d149ef87c707c065d73317",
        "investment_type": "series_i",
        "num_investors": 15,
        "lead_investors": [
          {
            "type": "organization",
            "name": "Andreessen Horowitz",
            "permalink": "andreessen-horowitz",
            "uuid": "ce91bad7-b6d8-e56e-0f45-4763c6c5ca29",
            "url": "https://www.crunchbase.com/organization/andreessen-horowitz",
            "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/a6eb3a1422d244bb940a52ea0fea7f36"
          }
        ]
      }
    ],
    "advisors": [
      {
        "type": "job",
        "name": "Diane Greene Member of the Board of Director @ Stripe",
        "permalink": "diane-greene-board-member-stripe--529b5bd7",
        "uuid": "529b5bd7-9098-4567-9571-637d12807c6a",
        "person": {
          "type": "person",
          "name": "Diane Greene",
          "permalink": "diane-greene",
          "uuid": "5a3c2be1-c48c-739c-e914-e0bbef874ce9",
          "url": "https://www.crunchbase.com/person/diane-greene",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1477025061/khjz8qplqf5ihosuqtlp.png"
        },
        "job_type": "board_member",
        "started_on": {
          "value": "2018-01-01",
          "precision": "year"
        }
      }
    ],
    "partnerships": [
      {
        "press_references": [
          {
            "type": "press_reference",
            "name": "Ryder Cup adds Barings as latest worldwide partner for 2027 and 2029 editions",
            "uuid": "48b0a4e3-9e7b-4d82-bf0a-89b380d4f5f9",
            "posted_on": "2026-12-09",
            "publisher": "Sportcal",
            "source_url": "https://www.sportcal.com/news/ryder-cup-adds-barings-as-latest-worldwide-partner-for-2027-and-2029-editions/"
          }
        ],
        "type": "partnership_announcement",
        "uuid": "c1ba7e6b-a4f5-421a-b2b1-a6c4d5a0da72",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/3e3a46101c874f3c8dd18185906a2c24",
        "created_at": "2026-12-09 22:09:02",
        "updated_at": "2026-12-09 22:09:02",
        "description": "Stripe is the official payment solutions partner for the 2027 and 2029 Ryder Cup editions.",
        "key_event_date": "2026-12-09"
      }
    ],
    "intent_topics": [
      {
        "uuid": "28c5e2fc-8171-4b2d-87c8-8e52a3169e8c",
        "surge_score": 100,
        "surge_wow_growth": 0.149425287356322,
        "category": "technology",
        "topic": {
          "type": "bombora_topic",
          "name": "Precisely",
          "uuid": "44be7316-003c-4baf-bfb5-2c872163fb8e"
        },
        "weeks_surging": 2
      }
    ],
    "diversity_investments": [
      {
        "type": "investment",
        "name": "Stripe investment in Venture Round - Hype",
        "permalink": "stripe-invested-in-hypekit-series-unknown--896496a4--5464a5e0",
        "uuid": "5464a5e0-3e0d-4e22-bdba-b6e0c9f69890",
        "organization": {
          "type": "organization",
          "name": "Hype",
          "permalink": "hypekit",
          "uuid": "9ae8565f-486b-a85d-8d49-0c98f1d3f800",
          "url": "https://www.crunchbase.com/organization/hypekit",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/qqq36nz7cimagklt097e"
        },
        "funding_round": {
          "type": "funding_round",
          "name": "Venture Round - Hype",
          "permalink": "hypekit-series-unknown--896496a4",
          "uuid": "896496a4-6ef5-47cf-bfd6-7a6f4742683b",
          "url": "https://www.crunchbase.com/funding_round/hypekit-series-unknown--896496a4",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/qqq36nz7cimagklt097e"
        },
        "organization_diversity_spotlights": [
          {
            "type": "diversity_spotlight",
            "name": "East Asian Founded",
            "permalink": "east-asian-founded",
            "uuid": "1534e6ed-ea35-4f42-be8e-373abdc422c0"
          }
        ]
      }
    ],
    "profit_margin_news_events": [],
    "technologies": [
      {
        "type": "builtwith_technology",
        "name": "Google Font API",
        "uuid": "35207635-a977-41c8-ad7e-e1a761e27ee9",
        "technology_category": [
          "widgets"
        ],
        "num_companies_using": 990172
      }
    ],
    "acquisitions": [
      {
        "acquiree": {
          "type": "organization",
          "name": "ArchAstro",
          "permalink": "archastro",
          "uuid": "b6f3157b-7daf-4349-92b5-8e2b23b6486f",
          "url": "https://www.crunchbase.com/organization/archastro",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/7a2b56a76e784109b61335c1c23ff0e9",
          "role": "acquiree"
        },
        "type": "acquisition",
        "name": "ArchAstro acquired by Stripe",
        "permalink": "stripe-acquires-archastro--e0fd1bb0",
        "uuid": "e0fd1bb0-590d-42b7-8323-487204c109dd",
        "url": "https://www.crunchbase.com/acquisition/stripe-acquires-archastro--e0fd1bb0",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/7a2b56a76e784109b61335c1c23ff0e9"
      }
    ],
    "revenue_change_news_events": [
      {
        "type": "revenue_change_news_event",
        "name": "Stripe Revenue Change News Event 2026-08-01",
        "uuid": "c6061227-8f10-4e6b-afa2-31f0f0353935",
        "key_event_date": "2026-08-01",
        "change_type": "increase",
        "current_revenue": {
          "value": 1000000000,
          "currency": "USD",
          "value_usd": 1000000000
        }
      }
    ],
    "acquisition_prediction": [
      {
        "generated_on": "2026-10-03",
        "type": "acquisition_prediction",
        "name": "Acquisition Prediction 2026-10-03",
        "uuid": "1b22f655-f08e-470c-a8f9-ad5ce7ad8bd9",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/1551eaae55124641842191f8f074a98a",
        "created_at": "2026-10-07 05:25:01",
        "updated_at": "2026-10-07 05:25:01"
      }
    ],
    "layoffs": [
      {
        "type": "layoff",
        "uuid": "90964499-ff0f-436b-ac3c-db24f4686c03",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/5da17abd92c24b0c92d38c82eb36dca1",
        "key_event_date": "2025-06-14",
        "press_references": [
          {
            "type": "press_reference",
            "name": "Are Ireland’s tech layoffs down to an AI rout?",
            "uuid": "046978ba-16c7-4555-b444-67b34be22efb",
            "posted_on": "2025-06-14",
            "publisher": "Irish Times",
            "source_url": "https://www.irishtimes.com/business/2025/06/14/are-irelands-tech-layoffs-down-to-an-ai-rout/",
            "thumbnail": "https://www.irishtimes.com/business/2025/06/14/are-irelands-tech-layoffs-down-to-an-ai-rout/"
          }
        ]
      }
    ],
    "product_launches": [
      {
        "press_references": [
          {
            "type": "press_reference",
            "name": "Stripe Powers Branded Stablecoin Cards for Businesses",
            "uuid": "077c7e5b-7d54-49e1-a63c-2282469ddf9b",
            "posted_on": "2026-12-03",
            "publisher": "PYMNTS.com",
            "source_url": "https://www.pymnts.com/cryptocurrency/2026/stripe-powers-branded-stablecoin-cards-for-businesses/"
          }
        ],
        "type": "product_launch",
        "uuid": "75f870f8-eb3f-492c-972b-c09ea041c36b",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/3e3a46101c874f3c8dd18185906a2c24",
        "created_at": "2026-12-04 03:12:55",
        "updated_at": "2026-12-04 03:12:55",
        "description": "Stripe introduced a managed card program that lets businesses offer branded virtual cards linked to customers’ stablecoin balances. Stripe manages card processing, while businesses control the customer experience and earn eligible interchange revenue.",
        "key_event_date": "2026-12-02"
      }
    ],
    "awards": [
      {
        "press_references": [
          {
            "type": "press_reference",
            "name": "The Top Tax Compliance Software Vendors According to the FeaturedCustomers Summer 2026 Customer Success Report Rankings",
            "uuid": "6b8e483f-0d1f-4a3e-9b0d-6cddec8d9be3",
            "posted_on": "2026-06-30",
            "publisher": "EIN Presswire",
            "source_url": "https://www.einpresswire.com/article/923095089/the-top-tax-compliance-software-vendors-according-to-the-featuredcustomers-summer-2026-customer-success-report-rankings"
          }
        ],
        "type": "award",
        "name": "Summer 2026 Tax Compliance Software Market Leader",
        "uuid": "94489d8c-3e62-484f-9603-d6b92cf93876",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/e1c219cc324143a191779e0dc6efc73d",
        "created_at": "2026-06-30 19:22:15",
        "updated_at": "2026-06-30 19:22:15",
        "description": "Stripe earned the Market Leader designation in FeaturedCustomers' Summer 2026 Tax Compliance Software Customer Success Report based on strong customer references and market share.",
        "key_event_date": "2026-06-30"
      }
    ],
    "products_used": [
      {
        "product": {
          "type": "siftery_product",
          "name": "HTML5",
          "uuid": "44fbb3b4-e7da-4a08-b981-83f46b8b2f01",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/siftery/siftery_logo_prNc7nA_qm8_k5"
        },
        "uuid": "51b3d72d-8283-473c-89bb-6da7f7fece62",
        "product_num_customers": 439507,
        "status": "using"
      }
    ],
    "apps": [
      {
        "type": "apptopia_app",
        "name": "Stripe Dashboard",
        "uuid": "a3a2b70d-cb4f-499f-8887-b58004382add",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/apptopia/app/fdd30cff-2076-4ddd-9fb1-cb97ab25458e",
        "stores": [
          "itunes_connect"
        ],
        "monthly_downloads": 130170
      }
    ],
    "employees": [
      {
        "type": "job",
        "name": "Steffan Tomlinson Chief Financial Officer @ Stripe",
        "permalink": "steffan-tomlinson-executive-stripe--8d0607ac",
        "uuid": "8d0607ac-8c29-4db1-af79-92a4e19bac2e",
        "person": {
          "type": "person",
          "name": "Steffan Tomlinson",
          "permalink": "steffan-tomlinson",
          "uuid": "32f387a1-0542-a49d-e985-2f210d83a965",
          "url": "https://www.crunchbase.com/person/steffan-tomlinson",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/0ac7b79c99c04ec0a4035d26896200cd"
        },
        "title": "Chief Financial Officer"
      }
    ],
    "apptopia_app_summary": [
      {
        "type": "apptopia_app",
        "name": "Stripe Dashboard",
        "uuid": "a3a2b70d-cb4f-499f-8887-b58004382add",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/apptopia/app/fdd30cff-2076-4ddd-9fb1-cb97ab25458e"
      }
    ],
    "exits": [
      {
        "type": "organization",
        "name": "Paystack",
        "permalink": "paystack",
        "uuid": "2f99323e-72cf-b5d9-d06c-700590ec039f",
        "url": "https://www.crunchbase.com/organization/paystack",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/v1482999816/uph74pwwijksr7hybwzj.png",
        "short_description": "Paystack fintech company that facilitates online and offline payments for businesses across Africa."
      }
    ],
    "earnings_change_news_events": [],
    "legal_proceedings": [
      {
        "press_references": [
          {
            "type": "press_reference",
            "name": "FTC Warns Visa, Mastercard, Paypal, Stripe as Debanking Concerns Shake US Financial Access",
            "uuid": "2b98d4fb-cbbd-4960-81d9-0de9fd470fdd",
            "posted_on": "2026-03-26",
            "publisher": "Bitcoin News",
            "source_url": "https://news.bitcoin.com/ftc-warns-visa-mastercard-paypal-stripe-as-debanking-concerns-shake-us-financial-access/"
          }
        ],
        "type": "legal_proceeding",
        "name": "Legal Proceeding (regulatory) 2026-03-26",
        "uuid": "f15738e7-a21b-4fd2-9573-cf9450dfbc3e",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/6649d0113dac4c03b79ae6f5feb37039",
        "created_at": "2026-03-27 14:02:58",
        "updated_at": "2026-03-27 14:02:58",
        "description": "The FTC warned Stripe that restricting customers or facilitating third-party removal of users in ways that conflict with disclosed policies or reasonable expectations could be deemed unfair or deceptive, exposing the company to regulatory enforcement.",
        "key_event_date": "2026-03-26"
      }
    ],
    "offices": [
      {
        "type": "address",
        "uuid": "d0637353-0053-4165-a717-6d03387daabb",
        "opening_press_reference": {
          "type": "press_reference",
          "name": "Payments processor Stripe to open Atlanta office, seeks state banking charter",
          "uuid": "6c6dc6c5-7962-425b-81f9-af631674a5bb",
          "posted_on": "2025-04-22",
          "publisher": "Seattle TechFlash",
          "source_url": "https://www.bizjournals.com/atlanta/news/2025/04/22/stripe-office-charter.html"
        },
        "opening_date": "2025-09-01",
        "created_at": "2025-04-23 01:33:30",
        "opening_description": "Stripe plans to open a new office in Atlanta's Old Fourth Ward in September 2025, accommodating about 55 employees as part of its expansion strategy.",
        "updated_at": "2025-04-23 01:33:30",
        "name": "Fourth Ward building"
      }
    ],
    "news_and_activity": {
      "count": 6849,
      "items": [
        {
          "type": "press_reference",
          "name": "Crunchbase Data: Buyers Are Writing Much Bigger Checks For Startups, Especially In AI",
          "uuid": "513eb4ab-a8e6-46d4-83e8-86bbe6ecaf70",
          "activity_entities": [
            {
              "type": "organization",
              "name": "Stripe",
              "permalink": "stripe",
              "uuid": "6f83ddd7-d637-61f8-06b2-438a0037605f",
              "url": "https://www.crunchbase.com/organization/stripe",
              "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/82700c1a09d149ef87c707c065d73317"
            }
          ],
          "activity_properties": {
            "author_name": "Marlize van Romburgh",
            "url": "https://news.crunchbase.com/ma/ai-startup-acquisitions-size-deal-volume-data-2026/",
            "title": "Crunchbase Data: Buyers Are Writing Much Bigger Checks For Startups, Especially In AI",
            "publisher": "Crunchbase News",
            "thumbnail": "https://news.crunchbase.com/wp-content/uploads/mergers_and_acquisitions.jpg"
          },
          "activity_date": "2026-12-21"
        }
      ]
    },
    "funding_prediction": [
      {
        "generated_on": "2026-09-12",
        "type": "funding_prediction",
        "name": "Funding Prediction 2026-09-12",
        "uuid": "0afd4cfb-4154-40d2-bc11-4cdda67a60f4",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/00a393ecace24de8af7d7cf47e3043f7",
        "created_at": "2026-09-02 23:12:04",
        "updated_at": "2026-09-14 00:01:42"
      }
    ],
    "growth_prediction": [
      {
        "generated_on": "2026-12-19",
        "type": "growth_prediction",
        "name": "Growth Prediction 2026-12-19",
        "uuid": "188c9f1a-313e-485f-9d06-71de3eec73b7",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/31c928404b48432aa93b744faa2ce678",
        "product_launches": [
          {
            "type": "product_launch",
            "uuid": "75f870f8-eb3f-492c-972b-c09ea041c36b",
            "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/3e3a46101c874f3c8dd18185906a2c24"
          }
        ],
        "created_at": "2026-10-07 18:01:41",
        "updated_at": "2026-12-20 06:55:24",
        "growth_insight": {
          "type": "growth_insight",
          "name": "Growth Insight 2026-12-05",
          "uuid": "4ed5ee3e-a832-4d4d-baba-e1eda146403a",
          "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/480c27108b6141fe8b1994b5e9e5159d"
        },
        "partnership_announcements": [
          {
            "type": "partnership_announcement",
            "uuid": "c1ba7e6b-a4f5-421a-b2b1-a6c4d5a0da72",
            "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/3e3a46101c874f3c8dd18185906a2c24"
          }
        ]
      }
    ],
    "ipo_prediction": [
      {
        "generated_on": "2026-12-19",
        "type": "ipo_prediction",
        "name": "IPO Prediction 2026-12-19",
        "uuid": "86241eca-7dea-4359-856a-f4a487c2dbc1",
        "image_url": "https://images.crunchbase.com/image/upload/c_pad,f_auto,q_auto:eco,dpr_1/6649d0113dac4c03b79ae6f5feb37039",
        "created_at": "2026-10-07 13:22:32",
        "updated_at": "2026-12-20 04:36:07"
      }
    ]
  },
  "cb_rank": 69
}
```
