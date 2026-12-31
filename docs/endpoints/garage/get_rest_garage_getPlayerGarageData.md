# `GET /rest/garage/getPlayerGarageData`

Returns the player's current garage setup data.

---

## `GET /rest/garage/getPlayerGarageData`

Returns the player's vehicle garage setup parameters, including steering lock.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session (car stationary at the stand; tested state; other states not tested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification; [TinyPedal](https://github.com/TinyPedal/TinyPedal), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response excerpt (`Content-Type: text/plain`; sanitized):

```json
{
  "VM_ANTILOCKBRAKESYSTEMMAP": {
    "available": true,
    "diffComparisonValue": 0,
    "isFreeSetting": true,
    "key": "VM_ANTILOCKBRAKESYSTEMMAP",
    "lastSavedStringValue": "N/A",
    "maxValue": 1,
    "minValue": 0,
    "numChangesValue": 0,
    "stringValue": "N/A",
    "value": 0
  },
  "VM_ANTILOCK_BRAKES": {
    "available": true,
    "diffComparisonValue": 0,
    "isFreeSetting": true,
    "key": "VM_ANTILOCK_BRAKES",
    "lastSavedStringValue": "N/A",
    "maxValue": 1,
    "minValue": 0,
    "numChangesValue": 0,
    "stringValue": "N/A",
    "value": 0
  },
  "VM_STEER_LOCK": {
    "available": true,
    "caption": "Wheel Range (Lock)",
    "diffComparisonValue": 0,
    "isFreeSetting": true,
    "key": "VM_STEER_LOCK",
    "lastSavedStringValue": "527 (20) deg",
    "maxValue": 1,
    "minValue": 0,
    "numChangesValue": 0,
    "stringValue": "527 (20) deg",
    "value": 0
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `VM_STEER_LOCK.stringValue` | `string` | Steering lock setting as a string | Parsed to `float` via `steerlock_to_number` in TinyPedal |

### Notes & Edge Cases

- Available even outside an active driving session (`active_only=False` in TinyPedal).
- TinyPedal also exports the full car setup structure from this payload via `export_lmu_car_setup`.

- Direct observation returned 173 top-level VM entries; the example contains a small sanitized excerpt.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
