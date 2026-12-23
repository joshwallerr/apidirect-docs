# Google Play App Data Safety

Get a Google Play app's data safety declaration by app ID. Returns the data it shares and collects, by category and data type, with purposes and whether each is optional, plus its security practices.

## Endpoint

```
GET /v1/googleplay/app/data-safety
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
| `app_id` | Yes | App ID, the package name (e.g. com.whatsapp) |
| `language` | No | Language code (e.g. en, de, ja) (default: en) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `app_id` | string | App ID (package name) |
| `url` | string | URL of the app's data safety page |
| `title` | string | App title |
| `developer` | object | The developer |
| `developer.name` | string | Developer name |
| `developer.id` | string | Developer's numeric ID |
| `developer.page_id` | string | ID of the developer's store page, a name or a number |
| `developer.url` | string | Developer's store page URL |
| `developer.listed_by_name` | boolean | Whether the developer's store page is addressed by name |
| `developer.website` | string | Developer's website |
| `developer.email` | string | Developer's support email |
| `developer.legal_name` | string | Developer's legal name |
| `developer.legal_email` | string | Developer's legal contact email |
| `developer.legal_address` | string | Developer's legal address |
| `developer.legal_phone` | string | Developer's legal phone number |
| `privacy_policy_url` | string | Privacy policy URL |
| `data_shared` | object | Data the app shares with third parties |
| `data_shared.title` | string | Section heading (e.g. `No data shared with third parties`) |
| `data_shared.none_text` | string | Text shown when the app shares no data |
| `data_collected` | object | Data the app collects |
| `data_collected.title` | string | Section heading (e.g. `Data collected`) |
| `data_collected.categories` | array | Data categories collected |
| `data_collected.categories[].category` | string | Data category (e.g. `Personal info`) |
| `data_collected.categories[].summary` | string | Data types in the category, as listed |
| `data_collected.categories[].data_types` | array | Data types in the category |
| `data_collected.categories[].data_types[].data_type` | string | Data type (e.g. `Email address`) |
| `data_collected.categories[].data_types[].optional` | boolean | Whether the user can choose if this data is shared or collected |
| `data_collected.categories[].data_types[].purposes` | string | Purposes, comma separated (e.g. `App functionality, Analytics`) |
| `security_practices` | array | Security practices the developer declares |
| `security_practices[].practice` | string | Practice (e.g. `Data is encrypted in transit`) |
| `security_practices[].description` | string | Description of the practice |
| `declared` | boolean | Whether the developer has filled in the data safety section |
| `data_shared.categories` | array | Data categories shared |
| `data_shared.categories[].category` | string | Data category (e.g. `Personal info`) |
| `data_shared.categories[].summary` | string | Data types in the category, as listed |
| `data_shared.categories[].data_types` | array | Data types in the category |
| `data_shared.categories[].data_types[].data_type` | string | Data type (e.g. `Email address`) |
| `data_shared.categories[].data_types[].optional` | boolean | Whether the user can choose if this data is shared or collected |
| `data_shared.categories[].data_types[].purposes` | string | Purposes, comma separated (e.g. `App functionality, Analytics`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleplay/app/data-safety?app_id=com.whatsapp" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleplay/app/data-safety",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"app_id": "com.whatsapp"}
)
print(response.json())
```

## Example Response

```json
{
  "app_id": "com.whatsapp",
  "url": "https://play.google.com/store/apps/datasafety?id=com.whatsapp",
  "title": "WhatsApp",
  "developer": {
    "name": "WhatsApp LLC",
    "id": "5191370068110375942",
    "page_id": "WhatsApp LLC",
    "url": "https://play.google.com/store/apps/developer?id=WhatsApp+LLC",
    "listed_by_name": true,
    "website": "http://www.whatsapp.com/",
    "email": "android@support.whatsapp.com",
    "legal_name": "Meta Platforms, Inc.",
    "legal_email": "android@support.whatsapp.com",
    "legal_address": "1 Meta Way\nMenlo Park, CA 94025-1444\nUnited States",
    "legal_phone": "+1 650-853-1300"
  },
  "privacy_policy_url": "https://www.whatsapp.com/legal/privacy-policy",
  "data_shared": {
    "title": "No data shared with third parties",
    "none_text": "The developer says this app doesn't share user data with other companies or organizations. Learn more about how developers declare sharing.",
    "categories": []
  },
  "data_collected": {
    "title": "Data collected",
    "categories": [
      {
        "category": "App activity",
        "summary": "App interactions, In-app search history, and Other user-generated content",
        "data_types": [
          {
            "data_type": "Other user-generated content",
            "optional": true,
            "purposes": "App functionality, Analytics, Fraud prevention, security, and compliance, Personalization"
          },
          {
            "data_type": "App interactions",
            "optional": false,
            "purposes": "App functionality, Analytics, Advertising or marketing, Fraud prevention, security, and compliance"
          }
        ]
      },
      {
        "category": "Personal info",
        "summary": "Email address, User IDs, and Phone number",
        "data_types": [
          {
            "data_type": "Email address",
            "optional": true,
            "purposes": "App functionality, Fraud prevention, security, and compliance"
          },
          {
            "data_type": "User IDs",
            "optional": false,
            "purposes": "App functionality, Analytics, Advertising or marketing, Fraud prevention, security, and compliance, Account management"
          }
        ]
      }
    ]
  },
  "security_practices": [
    {
      "practice": "Data is encrypted in transit",
      "description": "Your data is transferred over a secure connection"
    },
    {
      "practice": "You can request that data be deleted",
      "description": "The developer provides a way for you to request that your data be deleted"
    }
  ],
  "declared": true
}
```
