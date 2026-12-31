# `GET /rest/profile/`

Returns basic information for the active player profile.

---

## `GET /rest/profile/`

Returns basic information for the active player profile.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "name": "Player Name",
  "nick": "Player Name",
  "steamID": "<redacted>"
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `name` | `string` | Player name | Anonymized as `"Player Name"` |
| `nick` | `string` | Player nickname | Anonymized as `"Player Name"` |
| `steamID` | `string` | Steam identifier in the profile payload | Redacted in the example |

### Notes & Edge Cases

- Player names and the Steam identifier were replaced with placeholders for anonymization.
- The response is a JSON object served as `Content-Type: text/plain`.

Shared profile fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
