# `GET /rest/profile/profileInfo/getProfileInfo`

Returns profile metadata for the active player.

---

## `GET /rest/profile/profileInfo/getProfileInfo`

Returns profile metadata for the active player.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification; profile route also covered by [lmu-steward](https://github.com/misirlu13/lmu-steward), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "language": "english",
  "name": "Player Name",
  "nationality": "<redacted>",
  "nick": "Player Name",
  "steamID": "<redacted>"
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `language` | `string` | Profile language identifier | Observed `"english"`; not an exhaustive enum |
| `name` / `nick` | `string` | Player name and nickname | Anonymized as `"Player Name"` |
| `nationality` | `string` | Player nationality | Redacted in the example |
| `steamID` | `string` | Steam identifier in the profile payload | Redacted in the example |

### Notes & Edge Cases

- Player names, nationality, and Steam identifier were replaced with placeholders for anonymization.
- The response is a JSON object served as `Content-Type: text/plain`.

Shared profile fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
