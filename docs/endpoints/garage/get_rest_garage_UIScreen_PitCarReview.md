# `GET /rest/garage/UIScreen/PitCarReview`

Returns pit-car review data including weather, fuel, race progress, standings-related sections, and wearables.

---

## `GET /rest/garage/UIScreen/PitCarReview`

Returns pit-car review data including weather, fuel, race progress, standings-related sections, and wearables.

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
  "currentWeather": {
    "airPressure": 99.0,
    "ambientTempKelvin": 293.1480756391092,
    "cloudCoverage": 0.0,
    "humidity": 0.5,
    "lightLevel": 0.9727225303649902,
    "rainIntensity": 0.0,
    "raining": 0.0,
    "trackTempKelvin": 305.32198838009367
  },
  "fuelInfo": {
    "currentBattery": 5400000.0,
    "currentFuel": 93.0,
    "currentVirtualEnergy": 904000000.0,
    "maxBattery": 5400000.0,
    "maxFuel": 110.0,
    "maxVirtualEnergy": 904000000.0
  },
  "pitStopLength": {
    "timeInSeconds": 0.0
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
    "timeRemainingSeconds": 2991.649921875,
    "totalLaps": 2147483647
  },
  "sessionTime": {
    "timeOfDay": 38537.328125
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
  "weatherForecast": {
    "nodes": {
      "Duration": [
        0,
        0
      ],
      "Humidity": [
        55,
        50
      ],
      "RainChance": [
        0,
        0
      ],
      "Sky": [
        0,
        0
      ],
      "StartTime": [
        0,
        0
      ],
      "Temperature": [
        22,
        20
      ],
      "WindDirection": [
        5,
        6
      ],
      "WindSpeed": [
        7,
        8
      ]
    }
  },
  "wheelInfo": {
    "wheelLocs": [
      {
        "brakeTemp": 294.3739225162324,
        "compound": 0,
        "tirePressure": 141.45017806975085,
        "tireTemp": 306.26300048828125
      },
      {
        "brakeTemp": 294.37390188195,
        "compound": 0,
        "tirePressure": 141.44647744750537,
        "tireTemp": 306.26361083984375
      }
    ]
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `currentWeather` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `fuelInfo` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `pitMenu` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `pitStopLength` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `racePosition` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `raceProgress` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `sessionTime` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `standings` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `teamInfo` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `wearables` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `weatherForecast` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `wheelInfo` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |

### Notes & Edge Cases

- The example is a sanitized excerpt of a 40,041-byte response; omitted nested sections are not exhaustive.
- Driver, team, persistent identifier, signature, and file-path values were redacted or omitted for anonymization.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
