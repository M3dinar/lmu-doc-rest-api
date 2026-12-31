# `GET /rest/garage/setup`

Returns the available garage setup entries.

---

## `GET /rest/garage/setup`

Returns the available garage setup entries.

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
[
  {
    "created": "",
    "modified": "",
    "name": "Setup Name",
    "numDiffUpgrades": 0,
    "sameVehicleClass": true
  },
  {
    "created": "",
    "modified": "",
    "name": "Setup Name",
    "numDiffUpgrades": 0,
    "sameVehicleClass": true
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Array entry | `object` | Setup metadata | 42 entries observed in the full response |
| `name` | `string` | Setup name | Replaced with `"Setup Name"` in the anonymized example |
| `created` / `modified` | `string` | Setup timestamps | Present in the observed entries |
| `numDiffUpgrades` / `sameVehicleClass` | `integer` / `boolean` | Setup upgrade and class metadata | Observed on entries |

### Notes & Edge Cases

- The example contains the first two entries; setup names were anonymized.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
