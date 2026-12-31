# Zillow Property Details

Get a Zillow property by URL or property ID (zpid). Returns price, Zestimate and its history, price and tax history, schools, climate risk, walk and transit scores, listing agent, photos, description and home facts.

## Endpoint

```
GET /v1/zillow/property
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
| `url` | Yes | Zillow property URL or property ID (e.g. `29403239`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `property` | object | The property |
| `property.zpid` | string | Zillow property ID (zpid) |
| `property.url` | string | Property page URL |
| `property.status` | string | Listing status (e.g. `FOR_SALE`, `FOR_RENT`, `RECENTLY_SOLD`) |
| `property.home_type` | string | Home type (e.g. `SINGLE_FAMILY`, `CONDO`, `TOWNHOUSE`) |
| `property.price` | number | Price shown on Zillow in US dollars: the asking price, the monthly rent or, for a sold home, the sale price |
| `property.price_per_sqft` | number | Price per square foot in US dollars |
| `property.zestimate` | integer | Zestimate, Zillow's estimate of the home's market value, in US dollars |
| `property.zestimate_low_pct` | integer | How far the low end of the Zestimate range is below the Zestimate, in percent |
| `property.zestimate_high_pct` | integer | How far the high end of the Zestimate range is above the Zestimate, in percent |
| `property.zestimate_history` | array | Past Zestimates, oldest first |
| `property.zestimate_history[].date` | string | Date and time of the Zestimate (UTC) |
| `property.zestimate_history[].value` | integer | Zestimate on that date, in US dollars |
| `property.rent_zestimate` | integer | Rent Zestimate, Zillow's estimate of the monthly rent, in US dollars |
| `property.last_sold_price` | number | Price at the last sale, in US dollars |
| `property.price_change` | number | Latest change to the price in US dollars, negative for a cut |
| `property.price_change_date` | string | Date of the latest price change |
| `property.bedrooms` | integer | Number of bedrooms |
| `property.bathrooms` | number | Number of bathrooms |
| `property.sqft` | integer | Living area in square feet |
| `property.lot_sqft` | number | Lot size in square feet |
| `property.year_built` | integer | Year the home was built |
| `property.days_on_market` | integer | Number of days on Zillow, or days since the sale for a sold home |
| `property.property_tax_rate` | number | Property tax rate in percent |
| `property.hoa_fee_monthly` | number | HOA fee in US dollars a month |
| `property.street_address` | string | Street address |
| `property.city` | string | City |
| `property.state` | string | 2-letter state code |
| `property.zipcode` | string | ZIP code |
| `property.county` | string | County name |
| `property.neighborhood` | string | Neighborhood name |
| `property.latitude` | number | Latitude |
| `property.longitude` | number | Longitude |
| `property.description` | string | Listing description |
| `property.home_insights` | array | Highlights of the home (e.g. `High ceilings`) |
| `property.price_history` | array | Listing, price change and sale events, newest first |
| `property.price_history[].date` | string | Date of the event |
| `property.price_history[].price` | number | Price at the event in US dollars, or the monthly rent for a rental event |
| `property.price_history[].price_per_sqft` | number | Price per square foot at the event, in US dollars |
| `property.price_history[].event` | string | Event type (e.g. `Listed for sale`, `Price change`, `Sold`) |
| `property.price_history[].source` | string | MLS, brokerage or public record that reported the event (e.g. `Unlock MLS`) |
| `property.price_history[].price_change_rate` | number | Change from the previous price as a fraction (`-0.05` is a 5 percent cut) |
| `property.price_history[].is_rental` | boolean | Whether the event belongs to a rental listing |
| `property.tax_history` | array | Property tax records by year, newest first |
| `property.tax_history[].year` | integer | Tax year |
| `property.tax_history[].tax_paid` | number | Property tax paid in US dollars |
| `property.tax_history[].assessed_value` | integer | Tax assessed value in US dollars |
| `property.tax_history[].tax_increase_rate` | number | Change in tax paid from the year before, as a fraction |
| `property.tax_history[].value_increase_rate` | number | Change in assessed value from the year before, as a fraction |
| `property.schools` | array | Schools near the home |
| `property.schools[].name` | string | School name |
| `property.schools[].rating` | number | School rating, 1 to 10 |
| `property.schools[].level` | string | School level (e.g. `Elementary`, `Middle`, `High`) |
| `property.schools[].grades` | string | Grades taught (e.g. `K-6`) |
| `property.schools[].type` | string | School type (e.g. `Public`) |
| `property.schools[].distance_miles` | number | Distance from the home in miles |
| `property.schools[].url` | string | URL of the school's page |
| `property.schools[].district_name` | string | School district name |
| `property.schools[].enrollment` | integer | Number of students enrolled |
| `property.schools[].student_teacher_ratio` | number | Number of students per teacher |
| `property.images` | array | Photo URLs |
| `property.image_count` | integer | Number of photos |
| `property.listing_agent` | object | The agents and brokerages on the listing |
| `property.listing_agent.agent_name` | string | Name of the listing agent |
| `property.listing_agent.agent_phone_number` | string | Phone number of the listing agent |
| `property.listing_agent.agent_license_number` | string | License number of the listing agent |
| `property.listing_agent.broker_name` | string | Name of the listing brokerage |
| `property.listing_agent.broker_phone_number` | string | Phone number of the listing brokerage |
| `property.listing_agent.co_agent_name` | string | Name of the co-listing agent |
| `property.listing_agent.buyer_agent_name` | string | Name of the buyer's agent |
| `property.listing_agent.buyer_broker_name` | string | Name of the buyer's brokerage |
| `property.listing_agent.mls_id` | string | Listing ID in the MLS |
| `property.listing_agent.mls_name` | string | Name of the MLS (e.g. `Unlock MLS`) |
| `property.listing_agent.status` | string | Listing status in the MLS (e.g. `Active`) |
| `property.listing_agent.updated_at` | string | Date and time the listing was last updated (UTC) |
| `property.parcel_id` | string | Parcel ID of the property |
| `property.nearby_areas` | object | Areas near the home |
| `property.nearby_areas.cities` | array | Names of nearby cities |
| `property.nearby_areas.neighborhoods` | array | Names of nearby neighborhoods |
| `property.nearby_areas.zipcodes` | array | Nearby ZIP codes |
| `property.facts` | object | Facts and features of the home |
| `property.facts.garage_parking_capacity` | integer | Number of garage parking spaces |
| `property.facts.parking_capacity` | integer | Number of parking spaces |
| `property.facts.covered_parking_capacity` | integer | Number of covered parking spaces |
| `property.facts.has_garage` | boolean | Whether the home has a garage |
| `property.facts.property_sub_type` | array | Property subtypes (e.g. `Single Family Residence`, `Condominium`) |
| `property.facts.parking_features` | array | Parking features (e.g. `Attached`, `Driveway`) |
| `property.facts.stories` | integer | Number of stories |
| `property.facts.heating` | array | Heating types (e.g. `Central`, `Natural Gas`) |
| `property.facts.cooling` | array | Cooling types (e.g. `Central Air`) |
| `property.facts.flooring` | array | Flooring materials (e.g. `Tile`, `Wood`) |
| `property.facts.appliances` | array | Appliances included (e.g. `Dishwasher`) |
| `property.facts.roof_type` | string | Roof material (e.g. `Composition, Shingle`) |
| `property.facts.foundation_details` | array | Foundation types (e.g. `Slab`) |
| `property.facts.exterior_features` | array | Exterior features (e.g. `Private Yard`) |
| `property.facts.interior_features` | array | Interior features (e.g. `Kitchen Island`) |
| `property.facts.community_features` | array | Community features (e.g. `Pool`, `Sidewalks`) |
| `property.facts.has_cooling` | boolean | Whether the home has cooling |
| `property.facts.has_heating` | boolean | Whether the home has heating |
| `property.facts.fireplaces` | integer | Number of fireplaces |
| `property.facts.tax_annual_amount` | number | Annual property tax in US dollars |
| `property.facts.has_view` | boolean | Whether the home has a view |
| `property.facts.water_source` | array | Water sources (e.g. `Public`) |
| `property.facts.sewer` | array | Sewer types (e.g. `Public Sewer`, `Septic Tank`) |
| `property.facts.parcel_number` | string | Parcel number on the listing |
| `property.facts.levels` | string | Number of levels in words (e.g. `One`, `Two`) |
| `property.facts.stories_decimal` | number | Number of stories as a decimal |
| `property.facts.property_condition` | string | Condition of the property (e.g. `Resale`, `Updated/Remodeled`) |
| `property.facts.subdivision_name` | string | Subdivision name |
| `property.facts.lot_features` | array | Lot features (e.g. `Cul-De-Sac`, `Level`) |
| `property.facts.patio_and_porch_features` | array | Patio and porch features (e.g. `Deck`, `Covered`) |
| `property.facts.fencing` | string | Fence types, comma-separated (e.g. `Privacy, Wood`) |
| `property.facts.fireplace_features` | array | Fireplace locations and types (e.g. `Living Room`, `Wood Burning`) |
| `property.facts.main_level_bedrooms` | integer | Number of bedrooms on the main level |
| `property.facts.listing_terms` | string | Payment terms accepted, comma-separated (e.g. `Cash,Conventional,FHA`) |
| `property.facts.special_listing_conditions` | string | Special conditions of the sale (e.g. `Standard`) |
| `property.facts.tax_assessed_value` | integer | Tax assessed value in US dollars |
| `property.facts.on_market_date` | string | Date and time the home was put on the market (UTC) |
| `property.facts.high_school_district` | string | High school district name |
| `property.facts.elementary_school` | string | Elementary school name |
| `property.facts.middle_or_junior_school` | string | Middle or junior high school name |
| `property.facts.high_school` | string | High school name |
| `property.facts.architectural_style` | string | Architectural style (e.g. `Bungalow`) |
| `property.facts.construction_materials` | array | Construction materials (e.g. `Brick`) |
| `property.facts.basement` | string | Basement type (e.g. `Finished,Partial`) |
| `property.facts.has_fireplace` | boolean | Whether the home has a fireplace |
| `property.facts.building_area` | string | Building area in square feet |
| `property.facts.above_grade_finished_area` | string | Finished area above ground, in square feet |
| `property.facts.zoning` | string | Zoning code (e.g. `U-TU-C`) |
| `property.facts.structure_type` | string | Structure type (e.g. `House`) |
| `property.facts.security_features` | array | Security features (e.g. `Smoke Detector(s)`) |
| `property.facts.below_grade_finished_area` | integer | Finished area below ground, in square feet |
| `property.facts.main_level_bathrooms` | number | Number of bathrooms on the main level |
| `property.facts.ownership` | string | Ownership type (e.g. `Individual`) |
| `property.facts.virtual_tour` | string | Virtual tour URL |
| `property.facts.rooms` | array | Rooms in the home |
| `property.facts.rooms[].room_features` | array | Features of the room (e.g. `Ceiling Fan(s)`) |
| `property.facts.rooms[].room_level` | string | Level the room is on (e.g. `Main`, `Upper`) |
| `property.facts.rooms[].room_type` | string | Room type (e.g. `Kitchen`, `PrimaryBedroom`) |
| `property.facts.association_fee` | string | HOA fee and how often it is paid, as displayed |
| `property.facts.cumulative_days_on_market` | string | Total time on the market as displayed (e.g. `10 days`) |
| `property.facts.association_name` | string | Name of the homeowners association |
| `property.climate_risk` | object | Climate risk ratings for the home |
| `property.climate_risk.flood` | object | Flood risk |
| `property.climate_risk.flood.label` | string | Risk level: `MINIMAL`, `MINOR`, `MODERATE`, `MAJOR`, `SEVERE` or `EXTREME` |
| `property.climate_risk.flood.score` | integer | Risk score, from 1 to `score_max` |
| `property.climate_risk.flood.score_max` | integer | Highest possible risk score |
| `property.climate_risk.flood.insurance_recommendation` | string | Whether insurance for the risk is advised (`NOT_CRITICAL`, `RECOMMENDED` or `CRITICAL`) |
| `property.climate_risk.flood.insurance_separate_policy` | string | Whether a separate insurance policy is needed (e.g. `NOT_REQUIRED`, `LIKELY_OPTIONAL`, `LIKELY_REQUIRED`) |
| `property.climate_risk.flood.probability_by_year` | array | Probability of the risk over the next 30 years |
| `property.climate_risk.flood.probability_by_year[].years_ahead` | integer | Number of years from now |
| `property.climate_risk.flood.probability_by_year[].probability` | number | Probability by that year, as a fraction from 0 to 1 |
| `property.climate_risk.flood.report_url` | string | URL of the home's climate risk report |
| `property.climate_risk.flood.fema_zone` | string | FEMA flood zone (e.g. `X_UNSHADED`) |
| `property.climate_risk.flood.historic_events` | integer | Number of past floods on record |
| `property.climate_risk.fire` | object | Wildfire risk |
| `property.climate_risk.fire.label` | string | Risk level: `MINIMAL`, `MINOR`, `MODERATE`, `MAJOR`, `SEVERE` or `EXTREME` |
| `property.climate_risk.fire.score` | integer | Risk score, from 1 to `score_max` |
| `property.climate_risk.fire.score_max` | integer | Highest possible risk score |
| `property.climate_risk.fire.insurance_recommendation` | string | Whether insurance for the risk is advised (`NOT_CRITICAL`, `RECOMMENDED` or `CRITICAL`) |
| `property.climate_risk.fire.insurance_separate_policy` | string | Whether a separate insurance policy is needed (e.g. `NOT_REQUIRED`, `LIKELY_OPTIONAL`, `LIKELY_REQUIRED`) |
| `property.climate_risk.fire.probability_by_year` | array | Probability of the risk over the next 30 years |
| `property.climate_risk.fire.probability_by_year[].years_ahead` | integer | Number of years from now |
| `property.climate_risk.fire.probability_by_year[].probability` | number | Probability by that year, as a fraction from 0 to 1 |
| `property.climate_risk.fire.report_url` | string | URL of the home's climate risk report |
| `property.climate_risk.fire.historic_events` | integer | Number of past wildfires on record |
| `property.climate_risk.wind` | object | Wind risk |
| `property.climate_risk.wind.label` | string | Risk level: `MINIMAL`, `MINOR`, `MODERATE`, `MAJOR`, `SEVERE` or `EXTREME` |
| `property.climate_risk.wind.score` | integer | Risk score, from 1 to `score_max` |
| `property.climate_risk.wind.score_max` | integer | Highest possible risk score |
| `property.climate_risk.wind.insurance_recommendation` | string | Whether insurance for the risk is advised (`NOT_CRITICAL`, `RECOMMENDED` or `CRITICAL`) |
| `property.climate_risk.wind.insurance_separate_policy` | string | Whether a separate insurance policy is needed (e.g. `NOT_REQUIRED`, `LIKELY_OPTIONAL`, `LIKELY_REQUIRED`) |
| `property.climate_risk.wind.probability_by_year` | array | Probability of the risk over the next 30 years |
| `property.climate_risk.wind.probability_by_year[].years_ahead` | integer | Number of years from now |
| `property.climate_risk.wind.probability_by_year[].probability` | number | Probability by that year, as a fraction from 0 to 1 |
| `property.climate_risk.wind.report_url` | string | URL of the home's climate risk report |
| `property.climate_risk.wind.historic_events` | integer | Number of past wind events on record |
| `property.climate_risk.air` | object | Air quality risk |
| `property.climate_risk.air.label` | string | Risk level: `MINIMAL`, `MINOR`, `MODERATE`, `MAJOR`, `SEVERE` or `EXTREME` |
| `property.climate_risk.air.score` | integer | Risk score, from 1 to `score_max` |
| `property.climate_risk.air.score_max` | integer | Highest possible risk score |
| `property.climate_risk.air.report_url` | string | URL of the home's climate risk report |
| `property.climate_risk.air.bad_air_days` | array | Projected days of poor air quality over the next 30 years |
| `property.climate_risk.air.bad_air_days[].day_count` | integer | Projected number of days of poor air quality that year |
| `property.climate_risk.air.bad_air_days[].years_ahead` | integer | Number of years from now |
| `property.climate_risk.heat` | object | Extreme heat risk |
| `property.climate_risk.heat.label` | string | Risk level: `MINIMAL`, `MINOR`, `MODERATE`, `MAJOR`, `SEVERE` or `EXTREME` |
| `property.climate_risk.heat.score` | integer | Risk score, from 1 to `score_max` |
| `property.climate_risk.heat.score_max` | integer | Highest possible risk score |
| `property.climate_risk.heat.report_url` | string | URL of the home's climate risk report |
| `property.climate_risk.heat.hot_days` | array | Projected hot days over the next 30 years |
| `property.climate_risk.heat.hot_days[].day_count` | integer | Projected number of hot days that year |
| `property.climate_risk.heat.hot_days[].years_ahead` | integer | Number of years from now |
| `property.climate_risk.heat.temp_98th_percentile_f` | number | 98th percentile temperature at the home, in degrees Fahrenheit |
| `property.scores` | object | Walk, transit and bike scores |
| `property.scores.walk_score` | integer | Walk Score, 0 to 100 |
| `property.scores.walk_description` | string | Walk Score in words (e.g. `Very Walkable`) |
| `property.scores.transit_score` | integer | Transit Score, 0 to 100 |
| `property.scores.transit_description` | string | Transit Score in words (e.g. `Good Transit`) |
| `property.scores.bike_score` | integer | Bike Score, 0 to 100 |
| `property.scores.bike_description` | string | Bike Score in words (e.g. `Somewhat Bikeable`) |
| `property.price_unavailable_reason` | string | Reason code when a sold home has no price (e.g. `non_disclosure_state`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/property?url=https%3A%2F%2Fwww.zillow.com%2Fhomedetails%2F4205-Avenue-B-Austin-TX-78751%2F29403239_zpid%2F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/property",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.zillow.com/homedetails/4205-Avenue-B-Austin-TX-78751/29403239_zpid/"}
)
print(response.json())
```

## Example Response

```json
{
  "property": {
    "zpid": "29403239",
    "url": "https://www.zillow.com/homedetails/29403239_zpid/",
    "status": "FOR_SALE",
    "home_type": "SINGLE_FAMILY",
    "price": 465000,
    "price_per_sqft": 323.37,
    "zestimate": 455000,
    "zestimate_low_pct": null,
    "zestimate_high_pct": null,
    "zestimate_history": [
      {
        "date": "2016-12-31 08:00:00",
        "value": 462439
      },
      {
        "date": "2017-01-31 08:00:00",
        "value": 465248
      }
    ],
    "rent_zestimate": 3857,
    "last_sold_price": null,
    "price_change": null,
    "price_change_date": null,
    "bedrooms": 3,
    "bathrooms": 3,
    "sqft": 1438,
    "lot_sqft": 6490.44,
    "year_built": 1926,
    "days_on_market": 13,
    "property_tax_rate": 1.46,
    "hoa_fee_monthly": null,
    "street_address": "4205 Avenue B",
    "city": "Austin",
    "state": "TX",
    "zipcode": "78751",
    "county": "Travis County",
    "neighborhood": null,
    "latitude": 30.306969,
    "longitude": -97.73291,
    "description": "Priced to sell and one of the best deals in the heart of historic Hyde Park! Located at 4205 Avenue B, this property offers an incredible opportunity in one of Austin’s most desirable and walkable neighborhoods. The main house is currently configured as two separate residences, each featuring one bedroom and one bathroom, plus a detached garage apartment with convenient alley access. Endless potential for investors, builders, or buyers looking to create their own vision in a prime Central Austin…",
    "home_insights": [
      "A detached garage apartment",
      "Two separate residences",
      "One bathroom",
      "One bedroom",
      "Convenient alley access"
    ],
    "price_history": [
      {
        "date": "2026-08-05",
        "price": 1500,
        "price_per_sqft": 1,
        "event": "Listed for rent",
        "source": "Unlock MLS",
        "price_change_rate": 0.1320754716981132,
        "is_rental": true
      },
      {
        "date": "2020-05-26",
        "price": 1325,
        "price_per_sqft": 1,
        "event": "Listed for rent",
        "source": "JBGoodwin REALTORS WL",
        "price_change_rate": 0.15217391304347827,
        "is_rental": true
      }
    ],
    "tax_history": [
      {
        "year": 2025,
        "tax_paid": 11718.4,
        "assessed_value": 572611,
        "tax_increase_rate": -0.04849362,
        "value_increase_rate": -0.07856358
      },
      {
        "year": 2024,
        "tax_paid": 12315.63,
        "assessed_value": 621433,
        "tax_increase_rate": -0.03240779,
        "value_increase_rate": -0.11666032
      }
    ],
    "schools": [
      {
        "name": "Lee Elementary School",
        "rating": 9,
        "level": "Elementary",
        "grades": "K-6",
        "type": "Public",
        "distance_miles": 1.0,
        "url": "https://www.greatschools.org/texas/austin/555-Lee-Elementary-School/",
        "district_name": "Austin Independent School District",
        "enrollment": 428,
        "student_teacher_ratio": 12.99
      },
      {
        "name": "Kealing Middle School",
        "rating": 9,
        "level": "Middle",
        "grades": "6-8",
        "type": "Public",
        "distance_miles": 2.6,
        "url": "https://www.greatschools.org/texas/austin/605-Kealing-Middle-School/",
        "district_name": "Austin Independent School District",
        "enrollment": 1196,
        "student_teacher_ratio": 14.94
      }
    ],
    "images": [
      "https://photos.zillowstatic.com/fp/e2e1391c12727b9f537b1752f8c678f1-uncropped_scaled_within_1536_1152.jpg",
      "https://photos.zillowstatic.com/fp/13083d8495f482102b6a524725b9a56b-uncropped_scaled_within_1536_1152.jpg",
      "https://photos.zillowstatic.com/fp/ae63a3ae168af81df162deb1ff7aaebb-uncropped_scaled_within_1536_1152.jpg"
    ],
    "image_count": 11,
    "listing_agent": {
      "agent_name": "Sean Kantor",
      "agent_phone_number": "(512) 956-0929",
      "agent_license_number": null,
      "broker_name": "Wave Realty Group",
      "broker_phone_number": "(512) 956-0929",
      "co_agent_name": null,
      "buyer_agent_name": null,
      "buyer_broker_name": null,
      "mls_id": "4843457",
      "mls_name": "Unlock MLS",
      "status": "Active",
      "updated_at": "2026-12-17 02:00:14"
    },
    "parcel_id": "218045",
    "nearby_areas": null,
    "facts": {
      "garage_parking_capacity": 1,
      "parking_capacity": 1,
      "covered_parking_capacity": 1,
      "has_garage": true,
      "property_sub_type": [
        "Single Family Residence"
      ],
      "parking_features": [
        "Garage"
      ],
      "stories": 1,
      "heating": [
        "Space Heater"
      ],
      "cooling": [
        "Wall/Window Unit(s)"
      ],
      "flooring": [
        "Wood"
      ],
      "appliances": [
        "Gas Range"
      ],
      "roof_type": "Composition",
      "foundation_details": [
        "Pillar/Post/Pier"
      ],
      "exterior_features": [
        "Balcony"
      ],
      "interior_features": [
        "See Remarks"
      ],
      "community_features": [
        "None"
      ],
      "has_cooling": true,
      "has_heating": true,
      "fireplaces": 1,
      "tax_annual_amount": 12145,
      "has_view": false,
      "water_source": [
        "Public"
      ],
      "sewer": [
        "Public Sewer"
      ],
      "parcel_number": "02210510030000",
      "levels": "One",
      "stories_decimal": 1,
      "property_condition": "Resale",
      "subdivision_name": "Hyde Park Add 02",
      "lot_features": [
        "Alley Access"
      ],
      "patio_and_porch_features": [
        "Porch"
      ],
      "fencing": "Perimeter",
      "fireplace_features": [
        "Family Room"
      ],
      "main_level_bedrooms": 2,
      "listing_terms": "Cash",
      "special_listing_conditions": "Standard",
      "tax_assessed_value": 572611,
      "on_market_date": "2026-12-16 19:28:50",
      "high_school_district": "Austin ISD",
      "elementary_school": "Lee",
      "middle_or_junior_school": "Kealing",
      "high_school": "McCallum",
      "architectural_style": null,
      "construction_materials": null,
      "basement": null,
      "has_fireplace": null,
      "building_area": null,
      "above_grade_finished_area": null,
      "zoning": null,
      "structure_type": null,
      "security_features": null,
      "below_grade_finished_area": null,
      "main_level_bathrooms": null,
      "ownership": null,
      "virtual_tour": null,
      "rooms": [],
      "association_fee": null,
      "cumulative_days_on_market": null,
      "association_name": null
    },
    "climate_risk": {
      "flood": {
        "label": "MINIMAL",
        "score": 1,
        "score_max": 10,
        "insurance_recommendation": "NOT_CRITICAL",
        "insurance_separate_policy": "NOT_REQUIRED",
        "probability_by_year": [
          {
            "years_ahead": 5,
            "probability": 0.0
          },
          {
            "years_ahead": 10,
            "probability": 0.0
          }
        ],
        "report_url": "https://firststreet.org/property/4205-avenue-b-austin-tx-78751/4811975078_fsid",
        "fema_zone": "X_UNSHADED",
        "historic_events": 0
      },
      "fire": {
        "label": "MINIMAL",
        "score": 1,
        "score_max": 10,
        "insurance_recommendation": "NOT_CRITICAL",
        "insurance_separate_policy": "LIKELY_OPTIONAL",
        "probability_by_year": [
          {
            "years_ahead": 5,
            "probability": null
          },
          {
            "years_ahead": 10,
            "probability": null
          }
        ],
        "report_url": "https://firststreet.org/property/4205-avenue-b-austin-tx-78751/4811975078_fsid",
        "historic_events": 4
      },
      "wind": {
        "label": "SEVERE",
        "score": 8,
        "score_max": 10,
        "insurance_recommendation": "CRITICAL",
        "insurance_separate_policy": "LIKELY_REQUIRED",
        "probability_by_year": [
          {
            "years_ahead": 5,
            "probability": 0.25999999046325684
          },
          {
            "years_ahead": 10,
            "probability": 0.4300000071525574
          }
        ],
        "report_url": "https://firststreet.org/property/4205-avenue-b-austin-tx-78751/4811975078_fsid",
        "historic_events": 27
      },
      "air": {
        "label": "MINOR",
        "score": 2,
        "score_max": 10,
        "report_url": "https://firststreet.org/property/4205-avenue-b-austin-tx-78751/4811975078_fsid",
        "bad_air_days": [
          {
            "day_count": 1,
            "years_ahead": 5
          },
          {
            "day_count": 1,
            "years_ahead": 10
          }
        ]
      },
      "heat": {
        "label": "SEVERE",
        "score": 8,
        "score_max": 10,
        "report_url": "https://firststreet.org/property/4205-avenue-b-austin-tx-78751/4811975078_fsid",
        "hot_days": [
          {
            "day_count": 8,
            "years_ahead": 5
          },
          {
            "day_count": 10,
            "years_ahead": 10
          }
        ],
        "temp_98th_percentile_f": 108.0
      }
    },
    "scores": {
      "walk_score": 82,
      "walk_description": "Very Walkable",
      "transit_score": 58,
      "transit_description": "Good Transit",
      "bike_score": 99,
      "bike_description": "Biker's Paradise"
    },
    "price_unavailable_reason": null
  }
}
```
