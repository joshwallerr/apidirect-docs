# Website Contact Details

Get the contact details on a website: email addresses, phone numbers, postal addresses, social profiles, company legal name, VAT number and registration number, each with the page it was found on. Link-in-bio pages such as Linktree also return their links.

## Endpoint

```
GET /v1/website/contacts
```

**Price:** $0.0125 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0125 |
| 10,001 to 50,000 | $0.0106 |
| 50,001 to 250,000 | $0.0094 |
| 250,001 to 1,000,000 | $0.0075 |
| Over 1,000,000 | $0.005 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Website URL, or the URL of any page on the website (e.g. `https://plausible.io`) |
| `country` | No | Two-letter country code used to read local phone numbers (e.g. `US`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `url` | string | Page URL after redirects |
| `domain` | string | Domain of the website |
| `platform` | string | Platform the website is built on (e.g. `shopify`, `linktree`) |
| `email` | string | Main email address found on the website |
| `phone_number` | string | Main phone number found on the website, in international format |
| `address` | string | Main postal address found on the website |
| `legal_name` | string | Company legal name found on the website |
| `vat_id` | string | VAT number found on the website |
| `registration_number` | string | Company registration number found on the website |
| `sources` | object | URLs of the pages the main contact details were found on |
| `sources.email` | string | URL of the page `email` was found on |
| `sources.phone_number` | string | URL of the page `phone_number` was found on |
| `sources.address` | string | URL of the page `address` was found on |
| `sources.legal_name` | string | URL of the page `legal_name` was found on |
| `sources.vat_id` | string | URL of the page `vat_id` was found on |
| `sources.registration_number` | string | URL of the page `registration_number` was found on |
| `emails` | array | Array of email addresses found on the website |
| `emails[].email` | string | Email address |
| `emails[].is_own_domain` | boolean | Whether the address is on the website's own domain |
| `emails[].is_role_address` | boolean | Whether it is a shared mailbox such as `sales@` or `hello@` |
| `emails[].source_url` | string | URL of the page it was found on |
| `emails[].source_type` | string | Type of page it was found on (e.g. `home`, `contact`, `legal`, `privacy`) |
| `phone_numbers` | array | Array of phone numbers found on the website |
| `phone_numbers[].phone_number` | string | Phone number in international format (e.g. `+1 212-254-2246`) |
| `phone_numbers[].e164` | string | Phone number in E.164 format (e.g. `+12122542246`) |
| `phone_numbers[].country` | string | Two-letter country code of the phone number |
| `phone_numbers[].source_url` | string | URL of the page it was found on |
| `phone_numbers[].source_type` | string | Type of page it was found on (e.g. `home`, `contact`, `legal`, `privacy`) |
| `addresses` | array | Array of postal addresses found on the website |
| `addresses[].address` | string | Postal address |
| `addresses[].zipcode` | string | Postal code |
| `addresses[].country` | string | Two-letter country code of the address |
| `addresses[].source_url` | string | URL of the page it was found on |
| `addresses[].source_type` | string | Type of page it was found on (e.g. `home`, `contact`, `legal`, `privacy`) |
| `legal_names` | array | Array of company legal names found on the website |
| `legal_names[].name` | string | Legal name |
| `legal_names[].source_url` | string | URL of the page it was found on |
| `legal_names[].source_type` | string | Type of page it was found on (e.g. `home`, `contact`, `legal`, `privacy`) |
| `legal_names[].is_brand_match` | boolean | Whether the name matches the website's own name |
| `social_links` | array | Array of social profiles the website links to |
| `social_links[].platform` | string | Social platform (e.g. `facebook`, `x`) |
| `social_links[].url` | string | Profile URL |
| `social_links[].username` | string | Username in the profile URL |
| `social_links[].source_url` | string | URL of the page it was found on |
| `social_links[].source_type` | string | Type of page it was found on (e.g. `home`, `contact`, `legal`, `privacy`) |
| `bio_link` | object | The link-in-bio profile, when the URL is a link-in-bio page |
| `bio_link.platform` | string | Link-in-bio platform (e.g. `linktree`) |
| `bio_link.username` | string | Username of the profile |
| `bio_link.title` | string | Title of the profile |
| `bio_link.is_verified` | boolean | Whether the profile is verified |
| `links` | array | Links on the link-in-bio page |
| `links[].url` | string | Link URL |
| `links[].title` | string | Link title |
| `links[].kind` | string | Kind of link: `website`, `social` or `other` |
| `websites` | array | Array of websites the link-in-bio page links to |
| `websites[].url` | string | Website URL |
| `websites[].domain` | string | Domain of the website |
| `websites[].is_profile_match` | boolean | Whether the website's domain matches the profile's username |
| `tax_ids` | array | Array of tax numbers found on the website |
| `tax_ids[].tax_id` | string | Tax number (e.g. `EE102324299`) |
| `tax_ids[].type` | string | Type of tax number (e.g. `vat`) |
| `tax_ids[].country` | string | Two-letter country code of the tax number |
| `tax_ids[].source_url` | string | URL of the page it was found on |
| `tax_ids[].source_type` | string | Type of page it was found on (e.g. `home`, `contact`, `legal`, `privacy`) |
| `registration_numbers` | array | Array of company registration numbers found on the website |
| `registration_numbers[].registration_number` | string | Registration number |
| `registration_numbers[].type` | string | Type of registration number (e.g. `company_number`) |
| `registration_numbers[].label` | string | Label of the number on the page (e.g. `Registration number`) |
| `registration_numbers[].court` | string | Court that keeps the register the number is from (e.g. `Charlottenburg`) |
| `registration_numbers[].source_url` | string | URL of the page it was found on |
| `registration_numbers[].source_type` | string | Type of page it was found on (e.g. `home`, `contact`, `legal`, `privacy`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/contacts?url=https%3A%2F%2Fwww.zalando.de" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/contacts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.zalando.de"}
)
print(response.json())
```

## Example Response

```json
{
  "url": "https://en.zalando.de/?_rfl=de",
  "domain": "en.zalando.de",
  "platform": null,
  "email": "authorities-dsa@zalando.de",
  "phone_number": "+49 30 20219808",
  "address": "Valeska-Gert-Straße 5, 10243 Berlin, Germany",
  "legal_name": "Zalando SE",
  "vat_id": null,
  "registration_number": "HRB 158855 B",
  "sources": {
    "email": "https://en.zalando.de/legal-notice/",
    "phone_number": "https://en.zalando.de/legal-notice/",
    "address": "https://en.zalando.de/legal-notice/",
    "legal_name": "https://en.zalando.de/legal-notice/",
    "vat_id": null,
    "registration_number": "https://en.zalando.de/legal-notice/"
  },
  "emails": [
    {
      "email": "authorities-dsa@zalando.de",
      "is_own_domain": true,
      "is_role_address": false,
      "source_url": "https://en.zalando.de/legal-notice/",
      "source_type": "legal"
    },
    {
      "email": "legalnotice@zalando.de",
      "is_own_domain": true,
      "is_role_address": false,
      "source_url": "https://en.zalando.de/legal-notice/",
      "source_type": "legal"
    }
  ],
  "phone_numbers": [
    {
      "phone_number": "+49 30 20219808",
      "e164": "+493020219808",
      "country": "DE",
      "source_url": "https://en.zalando.de/legal-notice/",
      "source_type": "legal"
    }
  ],
  "addresses": [
    {
      "address": "Valeska-Gert-Straße 5, 10243 Berlin, Germany",
      "zipcode": "10243",
      "country": "DE",
      "source_url": "https://en.zalando.de/legal-notice/",
      "source_type": "legal"
    }
  ],
  "legal_names": [
    {
      "name": "Zalando SE",
      "source_url": "https://en.zalando.de/legal-notice/",
      "source_type": "legal",
      "is_brand_match": true
    },
    {
      "name": "Zalando Payments GmbH",
      "source_url": "https://en.zalando.de/legal-notice/",
      "source_type": "legal",
      "is_brand_match": true
    }
  ],
  "social_links": [
    {
      "platform": "facebook",
      "url": "https://www.facebook.com/Zalando",
      "username": "Zalando",
      "source_url": "https://en.zalando.de/legal-notice/",
      "source_type": "legal"
    },
    {
      "platform": "instagram",
      "url": "https://www.instagram.com/zalando",
      "username": "zalando",
      "source_url": "https://en.zalando.de/legal-notice/",
      "source_type": "legal"
    }
  ],
  "bio_link": null,
  "links": [],
  "websites": [],
  "tax_ids": [],
  "registration_numbers": [
    {
      "registration_number": "HRB 158855 B",
      "type": "trade_register",
      "label": null,
      "court": "Charlottenburg",
      "source_url": "https://en.zalando.de/legal-notice/",
      "source_type": "legal"
    }
  ]
}
```
