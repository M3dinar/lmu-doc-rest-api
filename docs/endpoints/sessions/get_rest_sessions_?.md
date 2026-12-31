# `GET /rest/sessions/?`

Returns session configuration settings for the current event.

---

## `GET /rest/sessions/?`

Returns session configuration settings for the current event.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any (tested during solo AI race; inactive behavior not retested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification; [TinyPedal](https://github.com/TinyPedal/TinyPedal), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "SESSSET_AI_Aggression": {
    "currentValue": 1,
    "numStepsTotal": 2,
    "settingID": 46,
    "stringValue": "Medium",
    "uiSelectionType": "Arrow",
    "valueType": "LONG"
  },
  "SESSSET_private_qual": {
    "currentValue": 1,
    "numStepsTotal": 2,
    "settingID": 33,
    "stringValue": "On",
    "uiSelectionType": "Arrow",
    "valueType": "LONG"
  },
  "SESSSET_race_timescale": {
    "currentValue": 1,
    "numStepsTotal": 61,
    "settingID": 32,
    "stringValue": "Normal",
    "uiSelectionType": "Arrow",
    "valueType": "LONG"
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Top-level keys | `string` | Session setting identifiers | 62 entries observed in the full response |
| Option entry | `object` | Setting value and UI metadata | See fields below |
| `currentValue` | `number` | Current setting value | Numeric value; type depends on `valueType` |
| `numStepsTotal` | `integer` | Number of steps or range metadata | Observed positive and sentinel-like values |
| `settingID` | `integer` | Numeric setting identifier | Observed on each non-null entry |
| `stringValue` | `string` | Display value | e.g. `"Medium"`, `"On"`, `"Normal"` |
| `uiSelectionType` | `string` | UI selector type | Observed `"Arrow"` and `"Switch"` |
| `valueType` | `string` | Setting value type | Observed `LONG` and `FLOAT` |

### Notes & Edge Cases

- The example is an excerpt of 62 observed top-level entries; omitted entries are not exhaustive.
- TinyPedal calls this route `/rest/sessions` and uses `active_only=False`; the direct test used `/rest/sessions/?`.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared session fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
