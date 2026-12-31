# `GET /rest/options/settings`

Returns the game settings dictionary, including numeric option entries and null entries.

---

## `GET /rest/options/settings`

Returns the game settings dictionary, including numeric option entries and null entries.

- **Verified on LMU version:** `1.5.x (exact patch not exposed)`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response excerpt (`Content-Type: text/plain`):

```json
{
  "CONTROL_auto_reverse": {
    "currentValue": 0,
    "maxValue": 1,
    "minValue": 0,
    "stepValue": 1,
    "stringValue": "Off",
    "valueType": "LONG"
  },
  "COPY_practice1_time": null,
  "GAMEOPT_broadcast_group_lap1range": {
    "currentValue": 0.800000011920929,
    "maxValue": 2.0,
    "minValue": 0.25,
    "stepValue": 0.10000000149011612,
    "stringValue": "0.80",
    "valueType": "FLOAT"
  },
  "GAMEOPT_ai_driverstrength": {
    "currentValue": 100,
    "maxValue": 105,
    "minValue": 75,
    "stepValue": 1,
    "stringValue": "Professional (100%)",
    "valueType": "LONG"
  },
  "SERVEROPT_HTTP_server_document_path": {
    "stringValue": "Packages",
    "valueType": "STRING"
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Top-level keys | `string` | Setting identifiers with various prefixes | 226 entries observed in the full response |
| Option entry | `object` or `null` | Setting value and metadata | `null` observed for some entries |
| `currentValue`, `minValue`, `maxValue`, `stepValue` | `number` | Numeric value and bounds/step | Present on numeric option entries |
| `stringValue` | `string` | Display value | Present on non-null option entries; can be empty |
| `valueType` | `string` | Setting value type | `LONG`, `FLOAT`, and `STRING` observed |

### Notes & Edge Cases

- The example is an excerpt of 226 observed top-level entries; omitted entries are not exhaustive.
- Ten top-level entries were `null` in the observed response.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared option structures and value types: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
