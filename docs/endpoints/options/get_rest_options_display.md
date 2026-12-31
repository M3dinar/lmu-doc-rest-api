# `GET /rest/options/display`

Returns display, graphics, and related video option entries.

---

## `GET /rest/options/display`

Returns display, graphics, and related video option entries.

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
  "GAMEOPT_enable_plugins": {
    "currentValue": 1,
    "maxValue": 1,
    "minValue": 0,
    "stepValue": 1,
    "stringValue": "On",
    "valueType": "LONG"
  },
  "GAMEOPT_units": {
    "currentValue": 0,
    "maxValue": 1,
    "minValue": 0,
    "stepValue": 1,
    "stringValue": "metric",
    "valueType": "LONG"
  },
  "GRAPHOPT_TextureFilter": {
    "currentValue": 4,
    "maxValue": 5,
    "minValue": 0,
    "stepValue": 1,
    "stringValue": "X8 Anisotropic",
    "valueType": "LONG"
  },
  "GRAPHOPT_vfov": {
    "currentValue": 41,
    "maxValue": 100,
    "minValue": 9,
    "stepValue": 1,
    "stringValue": "",
    "valueType": "LONG"
  },
  "GRAPHOPT_vehicle_occlusion_culling": {
    "currentValue": 1,
    "maxValue": 1,
    "minValue": 0,
    "stepValue": 1,
    "stringValue": "On",
    "valueType": "LONG"
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Top-level keys | `string` | Option identifiers such as `GAMEOPT_*`, `GRAPHOPT_*`, and `MULTI_*` | Observed keys depend on the game configuration |
| Option entry | `object` | Current value, bounds, display string, and value type | See shared option fields in [fields.md](../../reference/fields.md) |
| `stringValue` | `string` | Human-readable option value | Observed `"On"`, `"metric"`, `"X8 Anisotropic"`, and `""` |

### Notes & Edge Cases

- The example is an excerpt of 26 observed top-level entries; omitted entries are not exhaustive.
- `GRAPHOPT_vfov` had a numeric `currentValue` but an empty `stringValue` in the observed response.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared option structures and value types: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
