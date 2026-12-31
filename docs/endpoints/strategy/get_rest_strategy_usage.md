# `GET /rest/strategy/usage`

Returns per-driver lap-by-lap strategy usage (virtual energy, fuel, tyres, pitstops, and stints).

---

## `GET /rest/strategy/usage`

Returns a dictionary keyed by driver name, where each value is a list of lap usage records.

- **Verified on LMU version:** `TBD`
- **Game state required:** In Session
- **Source:** [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/energy_usage.py`, `neopedal/process/team_usage.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; structure and fields below are those observed in NeoPedal.)*

```json
{
  "Driver Name": [
    {
      "lap": 1,
      "pit": false,
      "stint": 1,
      "ve": 0.0,
      "fuel": 0.0,
      "tyres": {}
    }
  ]
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `<driverName>[].lap` | `integer` | Lap number | `int` |
| `<driverName>[].pit` | `boolean` | Whether a pit stop occurred on this lap | `true` / `false` |
| `<driverName>[].stint` | `integer` | Stint index | `int` |
| `<driverName>[].ve` | `number` | Virtual energy level / usage | `float` (percent of a full tank) |
| `<driverName>[].fuel` | `number` | Fuel level / usage (optional) | `float` |
| `<driverName>[].tyres` | `object` | Tyre data (optional) | `object` |

### Notes & Edge Cases

- `fuel` and `tyres` may be omitted depending on vehicle/session.
