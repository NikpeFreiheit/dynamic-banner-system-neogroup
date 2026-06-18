# API Specification

Two planes: a **management plane** (banner management interface -> banner CRUD) and a **delivery plane**
(registration clients -> resolve a banner for a context).

## Conventions
- Management requests inherit the internal-system session and authorization (FR-001).
- Delivery requests are unauthenticated context lookups, or bound to the consumer's session (to confirm — see [open-questions.md #8](open-questions.md)).
- Bodies are JSON. Targeting payload follows `targeting-model.md`.
- A method/endpoint table is given at specification level; no OpenAPI/YAML yet, by choice.
- Field naming and id types follow the data model (see [data-model/document-model.md](data-model/document-model.md)).

## Banners (management)
| Method | Endpoint | Description | Role |
|---|---|---|---|
| GET | /banners | List banners (filters: slot, platform, campaign, status). | Marketing |
| POST | /banners | Create a banner. | Marketing |
| GET | /banners/{id} | Retrieve one banner. | Marketing |
| PUT | /banners/{id} | Update banner parameters / targeting. | Marketing |
| PATCH | /banners/{id}/status | Enable / disable / archive without deleting. | Marketing |
| DELETE | /banners/{id} | Delete a banner. | Marketing |
| POST | /banners/{id}/assets | Upload an animated asset or static fallback. | Marketing |

## Campaigns (management)
| Method | Endpoint | Description | Role |
|---|---|---|---|
| GET | /campaigns | List campaigns. | Marketing |
| POST | /campaigns | Create a campaign (name, period). | Marketing |
| PUT | /campaigns/{id} | Update a campaign. | Marketing |

## Resolution (delivery)
| Method | Endpoint | Description | Role |
|---|---|---|---|
| GET | /banners/resolve | Resolve the banner for a display context. Query: slot, platform, theme, locale. Returns the winning banner with animated + fallback asset URLs, or the slot default. | Consumer |

## Example — resolve (GET /banners/resolve?slot=welcome&platform=ios&theme=dark)
```json
{
  "id": "summer_welcome_ios_dark",
  "slot": "welcome",
  "campaignId": "summer-2026",
  "assets": {
    "animation": { "format": "<animation-format>", "url": "https://cdn/.../summer_welcome_animation" },
    "fallback":  { "format": "png", "url": "https://cdn/.../summer_welcome.png" }
  },
  "priority": 10
}
```

## Example — create banner (POST /banners)
```json
{
  "name": "summer_welcome_ios_dark",
  "slot": "welcome",
  "platforms": ["ios"],
  "themes": ["dark"],
  "campaignId": "summer-2026",
  "validFrom": "2026-06-01T00:00:00Z",
  "validTo": "2026-06-30T23:59:59Z",
  "priority": 10
}
```
