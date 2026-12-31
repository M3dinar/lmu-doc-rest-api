# `GET /rest/garage/UIScreen/DriverHandOffStintEnd`

Returns current stint vehicle wearables and virtual energy data for the player's car.

---

## `GET /rest/garage/UIScreen/DriverHandOffStintEnd`

Returns aerodynamic damage, brake wear, suspension damage, and maximum virtual energy for the current stint.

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
  "fuelInfo": {
    "currentBattery": 5400000.0,
    "currentFuel": 93.0,
    "currentVirtualEnergy": 904000000.0,
    "maxBattery": 5400000.0,
    "maxFuel": 110.0,
    "maxVirtualEnergy": 904000000.0
  },
  "racePosition": {
    "gapToFirstInClassLaps": 3,
    "gapToFirstInClassTime": 0.0,
    "gapToLastInClassLaps": 0,
    "gapToLastInClassTime": 0.0,
    "placeInClass": 18,
    "placeOverall": 43
  },
  "raceProgress": {
    "entireRaceLengthSeconds": 3600.0,
    "preciseLaps": 0.018301619216799736,
    "timeRemainingSeconds": 2991.722421875,
    "totalLaps": 2147483647
  },
  "scoringInfo": {
    "NumOfOutstandingPenalties": 0,
    "avgLapTime": 0.0,
    "avgLapTimeThisStint": 0.0,
    "bestLapTime": -1.0,
    "bestLapTimeOfDriver": -1.0,
    "completedLapsThisStint": 0,
    "completedPitStops": 0
  },
  "wearables": {
    "body": {
      "aero": 0.0,
      "detachableParts": [
        true,
        true
      ]
    },
    "brakes": [
      0.033999999999995985,
      0.034
    ],
    "suspension": [
      0.0,
      0.0
    ],
    "tires": [
      0.999999995964468,
      0.9999999983771355
    ]
  },
  "wheelInfo": {
    "wheelLocs": [
      {
        "brakeTemp": 294.3740827663086,
        "compound": 0,
        "tirePressure": 141.45218486632425,
        "tireTemp": 306.26422119140625
      },
      {
        "brakeTemp": 294.37406212948054,
        "compound": 0,
        "tirePressure": 141.44851943007612,
        "tireTemp": 306.2648620605469
      }
    ]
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

- Direct observation during the stationary-race test supplied the sanitized payload excerpt; team and identifying fields were omitted or redacted.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
