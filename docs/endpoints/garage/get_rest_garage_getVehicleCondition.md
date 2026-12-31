# `GET /rest/garage/getVehicleCondition`

Returns fuel and vehicle-condition data.

---

## `GET /rest/garage/getVehicleCondition`

Returns fuel and vehicle-condition data.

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
  "brakeCondition": [
    0.9999999999998819,
    1.0,
    0.9999999999999681,
    0.9999999999999681
  ],
  "fuel": 93.0,
  "fuelCapacity": 110.0,
  "suspensionDamage": [
    0.0,
    0.0,
    0.0,
    0.0
  ],
  "tireCondition": [
    1.0,
    1.0,
    1.0,
    1.0
  ],
  "vehicleDamage": 0.0
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `brakeCondition` / `suspensionDamage` / `tireCondition` | `array` | Per-wheel condition arrays | Four elements observed for each array |
| `fuel` / `fuelCapacity` | `number` | Fuel and capacity values | Observed `93.0` and `110.0`; units not specified by the response |
| `vehicleDamage` | `number` | Vehicle damage value | Observed `0.0` |

### Notes & Edge Cases

- The response uses `Content-Type: text/plain` despite containing JSON.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
