# `GET /rest/garage/UIScreen/DriverHandOffStintEnd`

Returns current stint vehicle wearables and virtual energy data for the player's car.

---

## `GET /rest/garage/UIScreen/DriverHandOffStintEnd`

Returns aerodynamic damage, brake wear, suspension damage, and maximum virtual energy for the current stint.

- **Verified on LMU version:** `TBD`
- **Game state required:** In Session (active vehicle)
- **Source:** [TinyPedal](https://github.com/TinyPedal/TinyPedal) (`tinypedal/adapter/lmu_restapi.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; fields below are those observed in TinyPedal.)*

```json
{
  "wearables": {
    "body": {
      "aero": 0.0
    },
    "brakes": [0.0, 0.0, 0.0, 0.0],
    "suspension": [0.0, 0.0, 0.0, 0.0]
  },
  "fuelInfo": {
    "maxVirtualEnergy": 0.0
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `wearables.body.aero` | `number` | Aerodynamic damage level | `float` (default `-1.0` when unavailable in TinyPedal) |
| `wearables.brakes` | `array<number>` | Brake thickness/wear per wheel (4 elements) | Meters (`float`, converted to mm in TinyPedal) |
| `wearables.suspension` | `array<number>` | Suspension damage per wheel (4 elements) | `float` |
| `fuelInfo.maxVirtualEnergy` | `number` | Maximum virtual energy capacity | `float` |

### Notes & Edge Cases

- Polled only when the player is in an active session (`active_only=True` in TinyPedal).
