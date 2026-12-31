# Shopify Store Contacts

Get a Shopify store's business contact details by domain. Returns email addresses, phone numbers, postal addresses, legal name, VAT ID, registration number and social profiles, each with the page it appears on.

## Endpoint

```
GET /v1/shopify/store/contacts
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
| `domain` | Yes | Store domain (e.g. `allbirds.com`) |
| `include_policies` | No | Set to true to include the text of the store's policy pages |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Store name |
| `country` | string | Country code of the store |
| `trade_name` | string | Name the business trades under |
| `legal_name` | string | Legal name of the business |
| `email` | string | Main contact email address |
| `phone_number` | string | Main contact phone number |
| `address` | string | Postal address of the business |
| `vat_id` | string | VAT ID of the business |
| `registration_number` | string | Company registration number |
| `sources` | object | URL where each contact detail appears |
| `sources.email` | string | URL where the email address appears |
| `sources.phone_number` | string | URL where the phone number appears |
| `sources.legal_name` | string | URL where the legal name appears |
| `sources.trade_name` | string | URL where the trade name appears |
| `sources.address` | string | URL where the postal address appears |
| `sources.vat_id` | string | URL where the VAT ID appears |
| `sources.registration_number` | string | URL where the registration number appears |
| `emails` | array | Array of email addresses |
| `emails[].email` | string | Email address |
| `emails[].is_own_domain` | boolean | Whether the address is on the store's own domain |
| `emails[].is_role_address` | boolean | Whether it is a general contact address such as `support@` or `help@` |
| `emails[].source_url` | string | URL of the page the entry appears on |
| `phone_numbers` | array | Array of phone numbers |
| `phone_numbers[].phone_number` | string | Phone number with its country calling code |
| `phone_numbers[].e164` | string | Phone number in E.164 format |
| `phone_numbers[].country` | string | Two-letter code of the phone number's country |
| `phone_numbers[].source_url` | string | URL of the page the entry appears on |
| `legal_names` | array | Array of legal names |
| `legal_names[].name` | string | Legal name |
| `legal_names[].source_url` | string | URL of the page the entry appears on |
| `legal_names[].is_brand_match` | boolean | Whether the legal name matches the store's brand name |
| `social_links` | array | Social profiles of the store |
| `social_links[].platform` | string | Social network (e.g. `instagram`, `tiktok`) |
| `social_links[].url` | string | Profile URL |
| `social_links[].username` | string | Username or ID in the profile URL |
| `social_links[].source_url` | string | URL of the page the entry appears on |
| `policies` | array | The store's policy pages |
| `policies[].type` | string | Policy type: `contact-information`, `legal-notice`, `terms-of-service` or `privacy-policy` |
| `policies[].url` | string | Policy page URL |
| `policies[].body_text` | string | Policy text, when `include_policies` is true |
| `addresses` | array | Array of postal addresses |
| `addresses[].address` | string | Postal address |
| `addresses[].zipcode` | string | Postal code |
| `addresses[].country` | string | Country code of the address |
| `addresses[].source_url` | string | URL of the page the entry appears on |
| `tax_ids` | array | Array of tax IDs |
| `tax_ids[].tax_id` | string | Tax ID |
| `tax_ids[].type` | string | Type of tax ID (e.g. `vat`) |
| `tax_ids[].country` | string | Country code of the tax ID |
| `tax_ids[].source_url` | string | URL of the page the entry appears on |
| `registration_numbers` | array | Array of company registration numbers |
| `registration_numbers[].registration_number` | string | Registration number |
| `registration_numbers[].type` | string | Type of registration number (e.g. `trade_register`) |
| `registration_numbers[].court` | string | Court that keeps the register (e.g. `Mannheim`) |
| `registration_numbers[].source_url` | string | URL of the page the entry appears on |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/shopify/store/contacts?domain=allbirds.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/shopify/store/contacts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "allbirds.com"}
)
print(response.json())
```

## Example Response

```json
{
  "name": "Allbirds",
  "country": "US",
  "trade_name": "Allbirds",
  "legal_name": "AB Dnam, LLC",
  "email": "help@allbirds.com",
  "phone_number": "+1 424-363-8064",
  "address": null,
  "vat_id": null,
  "registration_number": null,
  "sources": {
    "email": "https://allbirds.com/policies/contact-information",
    "phone_number": "https://allbirds.com/policies/privacy-policy",
    "legal_name": "https://allbirds.com/policies/terms-of-service",
    "trade_name": "https://allbirds.com/meta.json",
    "address": null,
    "vat_id": null,
    "registration_number": null
  },
  "emails": [
    {
      "email": "help@allbirds.com",
      "is_own_domain": true,
      "is_role_address": true,
      "source_url": "https://allbirds.com/policies/contact-information"
    }
  ],
  "phone_numbers": [
    {
      "phone_number": "+1 424-363-8064",
      "e164": "+14243638064",
      "country": "US",
      "source_url": "https://allbirds.com/policies/privacy-policy"
    }
  ],
  "legal_names": [
    {
      "name": "AB Dnam, LLC",
      "source_url": "https://allbirds.com/policies/terms-of-service",
      "is_brand_match": false
    }
  ],
  "social_links": [
    {
      "platform": "instagram",
      "url": "https://www.instagram.com/allbirds",
      "username": "allbirds",
      "source_url": "https://allbirds.com/policies/contact-information"
    },
    {
      "platform": "pinterest",
      "url": "https://www.pinterest.com/weareallbirds",
      "username": "weareallbirds",
      "source_url": "https://allbirds.com/policies/contact-information"
    }
  ],
  "policies": [
    {
      "type": "contact-information",
      "url": "https://allbirds.com/policies/contact-information",
      "body_text": null
    },
    {
      "type": "legal-notice",
      "url": "https://allbirds.com/policies/legal-notice",
      "body_text": null
    }
  ],
  "addresses": [],
  "tax_ids": [],
  "registration_numbers": []
}
```
