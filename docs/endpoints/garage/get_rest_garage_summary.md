# `GET /rest/garage/summary`

Returns garage summary data for the active setup and track.

---

## `GET /rest/garage/summary`

Returns garage summary data for the active setup and track.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session (car stationary at the stand; tested state; other states not tested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "activeSetup": "<redacted>",
  "activeSetupRawData": "<redacted>",
  "compareToSetup": "<redacted>",
  "currentTrackFolder": "<redacted>",
  "defaultSetup": "<redacted>",
  "fixedSetupRace": false,
  "unsavedChanges": false
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `activeSetup` | `string` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `activeSetupRawData` | `string` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `car` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `compareToSetup` | `string` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `currentTrackFolder` | `string` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `defaultSetup` | `string` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `fixedSetupRace` | `boolean` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `settingSummaries` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `track` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `unsavedChanges` | `boolean` | Top-level response field | Nested content omitted or redacted in the excerpt |

### Notes & Edge Cases

- The example is a sanitized excerpt of a 25,918-byte response; car, track, and setting-summary objects were omitted.
- Setup names, raw setup data, track-folder paths, and comparison identifiers were redacted.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
