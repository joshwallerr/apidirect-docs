# Zillow Bulk Property Details

Get up to 25 Zillow properties in one request by property ID (zpid) or URL. Returns each property's price, Zestimate and its history, price and tax history, schools, climate risk, walk and transit scores, listing agent, photos and home facts.

## Endpoint

```
GET /v1/zillow/properties/bulk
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
| `zpids` | Yes | Up to 25 property IDs (zpids) or property URLs, comma-separated (e.g. `29506918,29403239`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `properties` | array | Array of properties |
| `properties[].zpid` | string | Zillow property ID (zpid) |
| `properties[].url` | string | Property page URL |
| `properties[].status` | string | Listing status (e.g. `FOR_SALE`, `FOR_RENT`, `RECENTLY_SOLD`) |
| `properties[].home_type` | string | Home type (e.g. `SINGLE_FAMILY`, `CONDO`, `TOWNHOUSE`) |
| `properties[].price` | number | Price shown on Zillow in US dollars: the asking price, the monthly rent or, for a sold home, the sale price |
| `properties[].price_per_sqft` | number | Price per square foot in US dollars |
| `properties[].zestimate` | integer | Zestimate, Zillow's estimate of the home's market value, in US dollars |
| `properties[].zestimate_low_pct` | integer | How far the low end of the Zestimate range is below the Zestimate, in percent |
| `properties[].zestimate_high_pct` | integer | How far the high end of the Zestimate range is above the Zestimate, in percent |
| `properties[].zestimate_history` | array | Past Zestimates, oldest first |
| `properties[].zestimate_history[].date` | string | Date and time of the Zestimate (UTC) |
| `properties[].zestimate_history[].value` | integer | Zestimate on that date, in US dollars |
| `properties[].rent_zestimate` | integer | Rent Zestimate, Zillow's estimate of the monthly rent, in US dollars |
| `properties[].last_sold_price` | number | Price at the last sale, in US dollars |
| `properties[].price_change` | number | Latest change to the price in US dollars, negative for a cut |
| `properties[].price_change_date` | string | Date of the latest price change |
| `properties[].bedrooms` | integer | Number of bedrooms |
| `properties[].bathrooms` | number | Number of bathrooms |
| `properties[].sqft` | integer | Living area in square feet |
| `properties[].lot_sqft` | number | Lot size in square feet |
| `properties[].year_built` | integer | Year the home was built |
| `properties[].days_on_market` | integer | Number of days on Zillow, or days since the sale for a sold home |
| `properties[].property_tax_rate` | number | Property tax rate in percent |
| `properties[].hoa_fee_monthly` | number | HOA fee in US dollars a month |
| `properties[].street_address` | string | Street address |
| `properties[].city` | string | City |
| `properties[].state` | string | 2-letter state code |
| `properties[].zipcode` | string | ZIP code |
| `properties[].county` | string | County name |
| `properties[].neighborhood` | string | Neighborhood name |
| `properties[].latitude` | number | Latitude |
| `properties[].longitude` | number | Longitude |
| `properties[].description` | string | Listing description |
| `properties[].home_insights` | array | Highlights of the home (e.g. `High ceilings`) |
| `properties[].price_history` | array | Listing, price change and sale events, newest first |
| `properties[].price_history[].date` | string | Date of the event |
| `properties[].price_history[].price` | number | Price at the event in US dollars, or the monthly rent for a rental event |
| `properties[].price_history[].price_per_sqft` | number | Price per square foot at the event, in US dollars |
| `properties[].price_history[].event` | string | Event type (e.g. `Listed for sale`, `Price change`, `Sold`) |
| `properties[].price_history[].source` | string | MLS, brokerage or public record that reported the event (e.g. `Unlock MLS`) |
| `properties[].price_history[].price_change_rate` | number | Change from the previous price as a fraction (`-0.05` is a 5 percent cut) |
| `properties[].price_history[].is_rental` | boolean | Whether the event belongs to a rental listing |
| `properties[].tax_history` | array | Property tax records by year, newest first |
| `properties[].tax_history[].year` | integer | Tax year |
| `properties[].tax_history[].tax_paid` | number | Property tax paid in US dollars |
| `properties[].tax_history[].assessed_value` | integer | Tax assessed value in US dollars |
| `properties[].tax_history[].tax_increase_rate` | number | Change in tax paid from the year before, as a fraction |
| `properties[].tax_history[].value_increase_rate` | number | Change in assessed value from the year before, as a fraction |
| `properties[].schools` | array | Schools near the home |
| `properties[].schools[].name` | string | School name |
| `properties[].schools[].rating` | number | School rating, 1 to 10 |
| `properties[].schools[].level` | string | School level (e.g. `Elementary`, `Middle`, `High`) |
| `properties[].schools[].grades` | string | Grades taught (e.g. `K-6`) |
| `properties[].schools[].type` | string | School type (e.g. `Public`) |
| `properties[].schools[].distance_miles` | number | Distance from the home in miles |
| `properties[].schools[].url` | string | URL of the school's page |
| `properties[].schools[].district_name` | string | School district name |
| `properties[].schools[].enrollment` | integer | Number of students enrolled |
| `properties[].schools[].student_teacher_ratio` | number | Number of students per teacher |
| `properties[].images` | array | Photo URLs |
| `properties[].image_count` | integer | Number of photos |
| `properties[].listing_agent` | object | The agents and brokerages on the listing |
| `properties[].listing_agent.agent_name` | string | Name of the listing agent |
| `properties[].listing_agent.agent_phone_number` | string | Phone number of the listing agent |
| `properties[].listing_agent.agent_license_number` | string | License number of the listing agent |
| `properties[].listing_agent.broker_name` | string | Name of the listing brokerage |
| `properties[].listing_agent.broker_phone_number` | string | Phone number of the listing brokerage |
| `properties[].listing_agent.co_agent_name` | string | Name of the co-listing agent |
| `properties[].listing_agent.buyer_agent_name` | string | Name of the buyer's agent |
| `properties[].listing_agent.buyer_broker_name` | string | Name of the buyer's brokerage |
| `properties[].listing_agent.mls_id` | string | Listing ID in the MLS |
| `properties[].listing_agent.mls_name` | string | Name of the MLS (e.g. `Unlock MLS`) |
| `properties[].listing_agent.status` | string | Listing status in the MLS (e.g. `Active`) |
| `properties[].listing_agent.updated_at` | string | Date and time the listing was last updated (UTC) |
| `properties[].parcel_id` | string | Parcel ID of the property |
| `properties[].nearby_areas` | object | Areas near the home |
| `properties[].nearby_areas.cities` | array | Names of nearby cities |
| `properties[].nearby_areas.neighborhoods` | array | Names of nearby neighborhoods |
| `properties[].nearby_areas.zipcodes` | array | Nearby ZIP codes |
| `properties[].facts` | object | Facts and features of the home |
| `properties[].facts.garage_parking_capacity` | integer | Number of garage parking spaces |
| `properties[].facts.parking_capacity` | integer | Number of parking spaces |
| `properties[].facts.covered_parking_capacity` | integer | Number of covered parking spaces |
| `properties[].facts.has_garage` | boolean | Whether the home has a garage |
| `properties[].facts.property_sub_type` | array | Property subtypes (e.g. `Single Family Residence`, `Condominium`) |
| `properties[].facts.parking_features` | array | Parking features (e.g. `Attached`, `Driveway`) |
| `properties[].facts.stories` | integer | Number of stories |
| `properties[].facts.heating` | array | Heating types (e.g. `Central`, `Natural Gas`) |
| `properties[].facts.cooling` | array | Cooling types (e.g. `Central Air`) |
| `properties[].facts.flooring` | array | Flooring materials (e.g. `Tile`, `Wood`) |
| `properties[].facts.appliances` | array | Appliances included (e.g. `Dishwasher`) |
| `properties[].facts.roof_type` | string | Roof material (e.g. `Composition, Shingle`) |
| `properties[].facts.foundation_details` | array | Foundation types (e.g. `Slab`) |
| `properties[].facts.exterior_features` | array | Exterior features (e.g. `Private Yard`) |
| `properties[].facts.interior_features` | array | Interior features (e.g. `Kitchen Island`) |
| `properties[].facts.community_features` | array | Community features (e.g. `Pool`, `Sidewalks`) |
| `properties[].facts.has_cooling` | boolean | Whether the home has cooling |
| `properties[].facts.has_heating` | boolean | Whether the home has heating |
| `properties[].facts.fireplaces` | integer | Number of fireplaces |
| `properties[].facts.tax_annual_amount` | number | Annual property tax in US dollars |
| `properties[].facts.has_view` | boolean | Whether the home has a view |
| `properties[].facts.water_source` | array | Water sources (e.g. `Public`) |
| `properties[].facts.sewer` | array | Sewer types (e.g. `Public Sewer`, `Septic Tank`) |
| `properties[].facts.parcel_number` | string | Parcel number on the listing |
| `properties[].facts.levels` | string | Number of levels in words (e.g. `One`, `Two`) |
| `properties[].facts.stories_decimal` | number | Number of stories as a decimal |
| `properties[].facts.property_condition` | string | Condition of the property (e.g. `Resale`, `Updated/Remodeled`) |
| `properties[].facts.subdivision_name` | string | Subdivision name |
| `properties[].facts.lot_features` | array | Lot features (e.g. `Cul-De-Sac`, `Level`) |
| `properties[].facts.patio_and_porch_features` | array | Patio and porch features (e.g. `Deck`, `Covered`) |
| `properties[].facts.fencing` | string | Fence types, comma-separated (e.g. `Privacy, Wood`) |
| `properties[].facts.fireplace_features` | array | Fireplace locations and types (e.g. `Living Room`, `Wood Burning`) |
| `properties[].facts.main_level_bedrooms` | integer | Number of bedrooms on the main level |
| `properties[].facts.listing_terms` | string | Payment terms accepted, comma-separated (e.g. `Cash,Conventional,FHA`) |
| `properties[].facts.special_listing_conditions` | string | Special conditions of the sale (e.g. `Standard`) |
| `properties[].facts.tax_assessed_value` | integer | Tax assessed value in US dollars |
| `properties[].facts.on_market_date` | string | Date and time the home was put on the market (UTC) |
| `properties[].facts.high_school_district` | string | High school district name |
| `properties[].facts.elementary_school` | string | Elementary school name |
| `properties[].facts.middle_or_junior_school` | string | Middle or junior high school name |
| `properties[].facts.high_school` | string | High school name |
| `properties[].facts.virtual_tour` | string | Virtual tour URL |
| `properties[].facts.rooms` | array | Rooms in the home |
| `properties[].facts.rooms[].room_features` | array | Features of the room (e.g. `Ceiling Fan(s)`) |
| `properties[].facts.rooms[].room_level` | string | Level the room is on (e.g. `Main`, `Upper`) |
| `properties[].facts.rooms[].room_type` | string | Room type (e.g. `Kitchen`, `PrimaryBedroom`) |
| `properties[].facts.association_fee` | string | HOA fee and how often it is paid, as displayed |
| `properties[].facts.association_name` | string | Name of the homeowners association |
| `properties[].facts.architectural_style` | string | Architectural style (e.g. `Bungalow`) |
| `properties[].facts.construction_materials` | array | Construction materials (e.g. `Brick`) |
| `properties[].facts.basement` | string | Basement type (e.g. `Finished,Partial`) |
| `properties[].facts.has_fireplace` | boolean | Whether the home has a fireplace |
| `properties[].facts.building_area` | string | Building area in square feet |
| `properties[].facts.above_grade_finished_area` | string | Finished area above ground, in square feet |
| `properties[].facts.zoning` | string | Zoning code (e.g. `U-TU-C`) |
| `properties[].facts.structure_type` | string | Structure type (e.g. `House`) |
| `properties[].facts.security_features` | array | Security features (e.g. `Smoke Detector(s)`) |
| `properties[].facts.below_grade_finished_area` | integer | Finished area below ground, in square feet |
| `properties[].facts.main_level_bathrooms` | number | Number of bathrooms on the main level |
| `properties[].facts.ownership` | string | Ownership type (e.g. `Individual`) |
| `properties[].facts.cumulative_days_on_market` | string | Total time on the market as displayed (e.g. `10 days`) |
| `properties[].climate_risk` | object | Climate risk ratings for the home |
| `properties[].climate_risk.flood` | object | Flood risk |
| `properties[].climate_risk.flood.label` | string | Risk level: `MINIMAL`, `MINOR`, `MODERATE`, `MAJOR`, `SEVERE` or `EXTREME` |
| `properties[].climate_risk.flood.score` | integer | Risk score, from 1 to `score_max` |
| `properties[].climate_risk.flood.score_max` | integer | Highest possible risk score |
| `properties[].climate_risk.flood.insurance_recommendation` | string | Whether insurance for the risk is advised (`NOT_CRITICAL`, `RECOMMENDED` or `CRITICAL`) |
| `properties[].climate_risk.flood.insurance_separate_policy` | string | Whether a separate insurance policy is needed (e.g. `NOT_REQUIRED`, `LIKELY_OPTIONAL`, `LIKELY_REQUIRED`) |
| `properties[].climate_risk.flood.probability_by_year` | array | Probability of the risk over the next 30 years |
| `properties[].climate_risk.flood.probability_by_year[].years_ahead` | integer | Number of years from now |
| `properties[].climate_risk.flood.probability_by_year[].probability` | number | Probability by that year, as a fraction from 0 to 1 |
| `properties[].climate_risk.flood.report_url` | string | URL of the home's climate risk report |
| `properties[].climate_risk.flood.fema_zone` | string | FEMA flood zone (e.g. `X_UNSHADED`) |
| `properties[].climate_risk.flood.historic_events` | integer | Number of past floods on record |
| `properties[].climate_risk.fire` | object | Wildfire risk |
| `properties[].climate_risk.fire.label` | string | Risk level: `MINIMAL`, `MINOR`, `MODERATE`, `MAJOR`, `SEVERE` or `EXTREME` |
| `properties[].climate_risk.fire.score` | integer | Risk score, from 1 to `score_max` |
| `properties[].climate_risk.fire.score_max` | integer | Highest possible risk score |
| `properties[].climate_risk.fire.insurance_recommendation` | string | Whether insurance for the risk is advised (`NOT_CRITICAL`, `RECOMMENDED` or `CRITICAL`) |
| `properties[].climate_risk.fire.insurance_separate_policy` | string | Whether a separate insurance policy is needed (e.g. `NOT_REQUIRED`, `LIKELY_OPTIONAL`, `LIKELY_REQUIRED`) |
| `properties[].climate_risk.fire.probability_by_year` | array | Probability of the risk over the next 30 years |
| `properties[].climate_risk.fire.probability_by_year[].years_ahead` | integer | Number of years from now |
| `properties[].climate_risk.fire.probability_by_year[].probability` | number | Probability by that year, as a fraction from 0 to 1 |
| `properties[].climate_risk.fire.report_url` | string | URL of the home's climate risk report |
| `properties[].climate_risk.fire.historic_events` | integer | Number of past wildfires on record |
| `properties[].climate_risk.wind` | object | Wind risk |
| `properties[].climate_risk.wind.label` | string | Risk level: `MINIMAL`, `MINOR`, `MODERATE`, `MAJOR`, `SEVERE` or `EXTREME` |
| `properties[].climate_risk.wind.score` | integer | Risk score, from 1 to `score_max` |
| `properties[].climate_risk.wind.score_max` | integer | Highest possible risk score |
| `properties[].climate_risk.wind.insurance_recommendation` | string | Whether insurance for the risk is advised (`NOT_CRITICAL`, `RECOMMENDED` or `CRITICAL`) |
| `properties[].climate_risk.wind.insurance_separate_policy` | string | Whether a separate insurance policy is needed (e.g. `NOT_REQUIRED`, `LIKELY_OPTIONAL`, `LIKELY_REQUIRED`) |
| `properties[].climate_risk.wind.probability_by_year` | array | Probability of the risk over the next 30 years |
| `properties[].climate_risk.wind.probability_by_year[].years_ahead` | integer | Number of years from now |
| `properties[].climate_risk.wind.probability_by_year[].probability` | number | Probability by that year, as a fraction from 0 to 1 |
| `properties[].climate_risk.wind.report_url` | string | URL of the home's climate risk report |
| `properties[].climate_risk.wind.historic_events` | integer | Number of past wind events on record |
| `properties[].climate_risk.air` | object | Air quality risk |
| `properties[].climate_risk.air.label` | string | Risk level: `MINIMAL`, `MINOR`, `MODERATE`, `MAJOR`, `SEVERE` or `EXTREME` |
| `properties[].climate_risk.air.score` | integer | Risk score, from 1 to `score_max` |
| `properties[].climate_risk.air.score_max` | integer | Highest possible risk score |
| `properties[].climate_risk.air.report_url` | string | URL of the home's climate risk report |
| `properties[].climate_risk.air.bad_air_days` | array | Projected days of poor air quality over the next 30 years |
| `properties[].climate_risk.air.bad_air_days[].day_count` | integer | Projected number of days of poor air quality that year |
| `properties[].climate_risk.air.bad_air_days[].years_ahead` | integer | Number of years from now |
| `properties[].climate_risk.heat` | object | Extreme heat risk |
| `properties[].climate_risk.heat.label` | string | Risk level: `MINIMAL`, `MINOR`, `MODERATE`, `MAJOR`, `SEVERE` or `EXTREME` |
| `properties[].climate_risk.heat.score` | integer | Risk score, from 1 to `score_max` |
| `properties[].climate_risk.heat.score_max` | integer | Highest possible risk score |
| `properties[].climate_risk.heat.report_url` | string | URL of the home's climate risk report |
| `properties[].climate_risk.heat.hot_days` | array | Projected hot days over the next 30 years |
| `properties[].climate_risk.heat.hot_days[].day_count` | integer | Projected number of hot days that year |
| `properties[].climate_risk.heat.hot_days[].years_ahead` | integer | Number of years from now |
| `properties[].climate_risk.heat.temp_98th_percentile_f` | number | 98th percentile temperature at the home, in degrees Fahrenheit |
| `properties[].scores` | object | Walk, transit and bike scores |
| `properties[].scores.walk_score` | integer | Walk Score, 0 to 100 |
| `properties[].scores.walk_description` | string | Walk Score in words (e.g. `Very Walkable`) |
| `properties[].scores.transit_score` | integer | Transit Score, 0 to 100 |
| `properties[].scores.transit_description` | string | Transit Score in words (e.g. `Good Transit`) |
| `properties[].scores.bike_score` | integer | Bike Score, 0 to 100 |
| `properties[].scores.bike_description` | string | Bike Score in words (e.g. `Somewhat Bikeable`) |
| `properties[].price_unavailable_reason` | string | Reason code when a sold home has no price (e.g. `non_disclosure_state`) |
| `errors` | array | Requested IDs that returned no property |
| `errors[].zpid` | string | The property ID as requested |
| `errors[].code` | string | Error code (e.g. `NOT_FOUND`) |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/properties/bulk?zpids=29506918%2C29403239" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/properties/bulk",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"zpids": "29506918,29403239"}
)
print(response.json())
```

## Example Response

```json
{
  "properties": [
    {
      "zpid": "29506918",
      "url": "https://www.zillow.com/homedetails/29506918_zpid/",
      "status": "FOR_SALE",
      "home_type": "SINGLE_FAMILY",
      "price": 375000,
      "price_per_sqft": 281.74,
      "zestimate": 369400,
      "zestimate_low_pct": null,
      "zestimate_high_pct": null,
      "zestimate_history": [
        {
          "date": "2016-12-31 08:00:00",
          "value": 261971
        },
        {
          "date": "2017-01-31 08:00:00",
          "value": 262604
        }
      ],
      "rent_zestimate": 2178,
      "last_sold_price": null,
      "price_change": null,
      "price_change_date": null,
      "bedrooms": 3,
      "bathrooms": 2,
      "sqft": 1331,
      "lot_sqft": 6621.12,
      "year_built": 1983,
      "days_on_market": 10,
      "property_tax_rate": 1.46,
      "hoa_fee_monthly": null,
      "street_address": "9104 Marsh Dr",
      "city": "Austin",
      "state": "TX",
      "zipcode": "78748",
      "county": "Travis County",
      "neighborhood": null,
      "latitude": 30.185337,
      "longitude": -97.829285,
      "description": "A massive oak gives this refreshed South Austin home a memorable welcome. Inside, fresh paint and new rich wood-tone vinyl plank flooring carry through the connected living and dining areas. The remodeled kitchen features quartz countertops, white cabinetry and new stainless steel appliances, complemented by recent recessed LED lighting in the kitchen, dining and main living areas. A stone-surround gas fireplace creates a warm focal point, and a sliding glass door opens to a fenced backyard with…",
      "home_insights": [],
      "price_history": [
        {
          "date": "2026-12-19",
          "price": 375000,
          "price_per_sqft": 282,
          "event": "Listed for sale",
          "source": "Unlock MLS",
          "price_change_rate": 0,
          "is_rental": false
        }
      ],
      "tax_history": [
        {
          "year": 2026,
          "tax_paid": 8072.58,
          "assessed_value": 380591,
          "tax_increase_rate": -0.016439784,
          "value_increase_rate": -0.051023055
        },
        {
          "year": 2025,
          "tax_paid": 8207.51,
          "assessed_value": 401054,
          "tax_increase_rate": 0.016422478,
          "value_increase_rate": -0.015697632
        }
      ],
      "schools": [
        {
          "name": "Cowan Elementary School",
          "rating": 7,
          "level": "Primary",
          "grades": "PK-5",
          "type": "Public",
          "distance_miles": 0.3,
          "url": "https://www.greatschools.org/texas/austin/9146-Cowan-Elementary-School/",
          "district_name": "Austin Independent School District",
          "enrollment": 554,
          "student_teacher_ratio": 13.93
        },
        {
          "name": "Bailey Middle School",
          "rating": 6,
          "level": "Middle",
          "grades": "6-8",
          "type": "Public",
          "distance_miles": 2.9,
          "url": "https://www.greatschools.org/texas/austin/601-Bailey-Middle-School/",
          "district_name": "Austin Independent School District",
          "enrollment": 784,
          "student_teacher_ratio": 14.93
        }
      ],
      "images": [
        "https://photos.zillowstatic.com/fp/d61b7be266bd43f0921690d8314d4e02-uncropped_scaled_within_1536_1152.jpg",
        "https://photos.zillowstatic.com/fp/5a4d2595651516aba7abdd0f063ec550-uncropped_scaled_within_1536_1152.jpg",
        "https://photos.zillowstatic.com/fp/bba4ee0b844d066da3648b3cd8afb7b2-uncropped_scaled_within_1536_1152.jpg"
      ],
      "image_count": 28,
      "listing_agent": {
        "agent_name": "Ashley Brinkoeter",
        "agent_phone_number": "(512) 966-4720",
        "agent_license_number": null,
        "broker_name": "Keller Williams Realty Lone St",
        "broker_phone_number": "(512) 868-1771",
        "co_agent_name": null,
        "buyer_agent_name": null,
        "buyer_broker_name": null,
        "mls_id": "4048967",
        "mls_name": "Unlock MLS",
        "status": "Active",
        "updated_at": "2026-12-20 02:00:46"
      },
      "parcel_id": "342315",
      "nearby_areas": null,
      "facts": {
        "garage_parking_capacity": 2,
        "parking_capacity": 2,
        "covered_parking_capacity": 2,
        "has_garage": false,
        "property_sub_type": [
          "Single Family Residence"
        ],
        "parking_features": [
          "Attached"
        ],
        "stories": 1,
        "heating": [
          "Central",
          "Natural Gas"
        ],
        "cooling": [
          "Central Air"
        ],
        "flooring": [
          "Vinyl"
        ],
        "appliances": [
          "Dishwasher",
          "Disposal",
          "Free-Standing Range",
          "Self Cleaning Oven"
        ],
        "roof_type": "Composition, Shingle",
        "foundation_details": [
          "Slab"
        ],
        "exterior_features": [
          "Lighting",
          "Private Yard"
        ],
        "interior_features": [
          "Breakfast Bar",
          "Ceiling Fan(s)",
          "Quartz Counters",
          "Entrance Foyer",
          "In-Law Floorplan",
          "Pantry",
          "Primary Bedroom on Main",
          "Recessed Lighting",
          "Walk-In Closet(s)"
        ],
        "community_features": [
          "Curbs",
          "Sidewalks"
        ],
        "has_cooling": true,
        "has_heating": true,
        "fireplaces": 1,
        "tax_annual_amount": 8072,
        "has_view": false,
        "water_source": [
          "Public"
        ],
        "sewer": [
          "Public Sewer"
        ],
        "parcel_number": "04262309030000",
        "levels": "One",
        "stories_decimal": 1,
        "property_condition": "Updated/Remodeled",
        "subdivision_name": "PHEASANT RUN SEC 1",
        "lot_features": [
          "Level",
          "Public Maintained Road",
          "Trees-Large (Over 40 Ft)"
        ],
        "patio_and_porch_features": [
          "Covered",
          "Deck",
          "Patio"
        ],
        "fencing": "Privacy, Wood",
        "fireplace_features": [
          "Living Room"
        ],
        "main_level_bedrooms": 3,
        "listing_terms": "Cash,Conventional,FHA,Texas Vet,VA Loan",
        "special_listing_conditions": "Standard",
        "tax_assessed_value": 380591,
        "on_market_date": "2026-12-19 15:37:03",
        "high_school_district": "Austin ISD",
        "elementary_school": "Cowan",
        "middle_or_junior_school": "Bailey",
        "high_school": "Akins",
        "virtual_tour": "https://www.zillow.com/view-imx/278dc1aa-acd6-43b2-a022-b197aa827322?wl=true&setAttribution=mls&initialViewType=pano",
        "rooms": [
          {
            "room_features": [
              "Ceiling Fan(s)"
            ],
            "room_level": "Main",
            "room_type": "PrimaryBedroom"
          },
          {
            "room_features": [
              "Kitchn - Breakfast Area",
              "Breakfast Bar",
              "Quartz Counters",
              "Open to Family Room",
              "Recessed Lighting"
            ],
            "room_level": "Main",
            "room_type": "Kitchen"
          }
        ],
        "association_fee": null,
        "association_name": null,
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
        "cumulative_days_on_market": null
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
          "report_url": "https://firststreet.org/property/9104-marsh-dr-austin-tx-78748/4811861448_fsid",
          "fema_zone": "X_UNSHADED",
          "historic_events": 0
        },
        "fire": {
          "label": "MODERATE",
          "score": 3,
          "score_max": 10,
          "insurance_recommendation": "RECOMMENDED",
          "insurance_separate_policy": "LIKELY_OPTIONAL",
          "probability_by_year": [
            {
              "years_ahead": 10,
              "probability": 0.00019999999494757503
            },
            {
              "years_ahead": 15,
              "probability": 0.00039999998989515007
            }
          ],
          "report_url": "https://firststreet.org/property/9104-marsh-dr-austin-tx-78748/4811861448_fsid",
          "historic_events": 7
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
          "report_url": "https://firststreet.org/property/9104-marsh-dr-austin-tx-78748/4811861448_fsid",
          "historic_events": 27
        },
        "air": {
          "label": "MINOR",
          "score": 2,
          "score_max": 10,
          "report_url": "https://firststreet.org/property/9104-marsh-dr-austin-tx-78748/4811861448_fsid",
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
          "report_url": "https://firststreet.org/property/9104-marsh-dr-austin-tx-78748/4811861448_fsid",
          "hot_days": [
            {
              "day_count": 9,
              "years_ahead": 5
            },
            {
              "day_count": 11,
              "years_ahead": 10
            }
          ],
          "temp_98th_percentile_f": 108.0
        }
      },
      "scores": {
        "walk_score": 25,
        "walk_description": "Car-Dependent",
        "transit_score": 30,
        "transit_description": "Some Transit",
        "bike_score": 40,
        "bike_description": "Somewhat Bikeable"
      },
      "price_unavailable_reason": null
    }
  ],
  "errors": [],
  "count": 2
}
```
