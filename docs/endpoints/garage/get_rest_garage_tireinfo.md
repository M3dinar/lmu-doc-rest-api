# `GET /rest/garage/tireinfo`

Returns tire condition data for each wheel and the unit system.

---

## `GET /rest/garage/tireinfo`

Returns tire condition data for each wheel and the unit system.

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
  "frontLeft": {
    "centerTemperature": 339.16961669921875,
    "leftTemperature": 339.2388916015625,
    "load": 258.53999999999996,
    "pressure": 165.91529846191406,
    "rightTemperature": 339.04815673828125
  },
  "frontRight": {
    "centerTemperature": 339.15191650390625,
    "leftTemperature": 339.0417175292969,
    "load": 258.53999999999996,
    "pressure": 165.8956298828125,
    "rightTemperature": 339.1885986328125
  },
  "rearLeft": {
    "centerTemperature": 339.1806945800781,
    "leftTemperature": 339.2477722167969,
    "load": 297.46000000000004,
    "pressure": 165.92343139648438,
    "rightTemperature": 339.06744384765625
  },
  "rearRight": {
    "centerTemperature": 339.17474365234375,
    "leftTemperature": 339.0690002441406,
    "load": 297.46000000000004,
    "pressure": 165.923095703125,
    "rightTemperature": 339.2335205078125
  },
  "unitSystem": "US_METRIC"
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `frontLeft` / `frontRight` / `rearLeft` / `rearRight` | `object` | Per-wheel tire data | Each object contains five observed fields |
| `unitSystem` | `string` | Tire unit-system identifier | Observed `US_METRIC` |

### Notes & Edge Cases

- The response uses `Content-Type: text/plain` despite containing JSON.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
