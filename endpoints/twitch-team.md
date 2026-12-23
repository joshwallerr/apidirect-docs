# Twitch Team Details

Get a Twitch team by name, with its member channels. Returns the team's display name, description, logo and images, and each member's Partner and Affiliate status, live status, viewer count and game.

## Endpoint

```
GET /v1/twitch/team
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
| `name` | Yes | Team name, as in twitch.tv/team/<name> (e.g. tsm) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `team` | object | The team |
| `team.team_id` | string | Team ID |
| `team.name` | string | Team name, as in its URL (e.g. `tsm`) |
| `team.full_name` | string | Team display name |
| `team.description` | string | Team description |
| `team.logo` | string | Team logo URL |
| `team.cover_image_url` | string | Banner image URL |
| `team.background_image` | string | Team page background image URL |
| `team.url` | string | Team page URL |
| `members` | array | Array of the team's member channels |
| `members[].channel_id` | string | Channel ID |
| `members[].username` | string | Channel username |
| `members[].full_name` | string | Channel display name |
| `members[].profile_pic_url` | string | Profile picture URL |
| `members[].is_partner` | boolean | Whether the channel is a Twitch Partner |
| `members[].is_affiliate` | boolean | Whether the channel is a Twitch Affiliate |
| `members[].is_live` | boolean | Whether the channel is live now |
| `members[].viewers` | integer | Current viewer count |
| `members[].url` | string | Channel URL |
| `members[].game` | object | Game being streamed, while live |
| `members[].game.game_id` | string | Game ID |
| `members[].game.name` | string | Game name |
| `members[].game.full_name` | string | Game display name |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/team?name=tsm" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/team",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"name": "tsm"}
)
print(response.json())
```

## Example Response

```json
{
  "team": {
    "team_id": "272",
    "name": "tsm",
    "full_name": "TSM",
    "description": null,
    "logo": "https://static-cdn.jtvnw.net/team-assets/tsm-4ebe432e844c4636907433190056a37f.png",
    "cover_image_url": "https://static-cdn.jtvnw.net/team-assets/tsm-858f0515a2e9414197a8bcc504da9498.png",
    "background_image": "https://static-cdn.jtvnw.net/team-assets/tsm-479effbb832c4c4eaa1e3ff20fef3b5a.jpeg",
    "url": "https://www.twitch.tv/team/tsm"
  },
  "members": [
    {
      "channel_id": "30080840",
      "username": "tsm_theoddone",
      "full_name": "TSM_TheOddOne",
      "profile_pic_url": "https://static-cdn.jtvnw.net/jtv_user_pictures/tsm_theoddone-profile_image-338e7c68c54f0574-150x150.png",
      "is_partner": true,
      "is_affiliate": false,
      "is_live": true,
      "viewers": 258,
      "url": "https://www.twitch.tv/tsm_theoddone",
      "game": {
        "game_id": "327598602",
        "name": "Onimusha: Way of the Sword",
        "full_name": "Onimusha: Way of the Sword"
      }
    },
    {
      "channel_id": "90020006",
      "username": "tsm_viss",
      "full_name": "TSM_Viss",
      "profile_pic_url": "https://static-cdn.jtvnw.net/jtv_user_pictures/88f91de3-65af-45b4-b464-8e80acc98f8c-profile_image-150x150.png",
      "is_partner": true,
      "is_affiliate": false,
      "is_live": true,
      "viewers": 77,
      "url": "https://www.twitch.tv/tsm_viss",
      "game": {
        "game_id": "491931",
        "name": "Escape from Tarkov",
        "full_name": "Escape from Tarkov"
      }
    }
  ]
}
```
