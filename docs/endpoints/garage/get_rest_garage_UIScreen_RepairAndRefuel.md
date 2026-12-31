# `GET /rest/garage/UIScreen/RepairAndRefuel`

Returns repair and refuel data including pit recommendations, stop times, fuel, and wearables.

---

## `GET /rest/garage/UIScreen/RepairAndRefuel`

Returns repair and refuel data including pit recommendations, stop times, fuel, and wearables.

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
    "ambientTempKelvin": 293.1480804626423,
    "cloudCoverage": 0.0,
    "humidity": 0.5,
    "lightLevel": 0.9727233052253723,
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
  "pitRecommendations": {
    "FL TIRE:": 0,
    "FR TIRE:": 0,
    "RL TIRE:": 0,
    "RR TIRE:": 0,
    "TIRES:": 0,
    "fuel": 0,
    "virtualEnergy": 0
  },
  "pitStopLength": {
    "timeInSeconds": 0.0
  },
  "pitStopTimes": {
    "times": {
      "BrakeChange": 120.0,
      "BrakeTimeConcurrent": 0.0,
      "DriverChange": 25.0,
      "DriverConcurrent": 1.0,
      "DriverDamage": 0.0,
      "DriverRandom": 2.0,
      "FenderFlareAdjust": 0.0,
      "FixAeroDamage": 25.0,
      "FixAllDamage": 25.0,
      "FixRandomDelay": 5.0,
      "FixTimeConcurrent": 0.0,
      "FourTireChange": 12.0,
      "FrontWingAdjust": 20.0,
      "FrontWingReplace": 20.0,
      "FuelFillRate": 4.0,
      "FuelInsert": 1.0,
      "FuelRandomDelay": 2.0,
      "FuelRemove": 1.0,
      "FuelTimeConcurrent": 1.0,
      "OnTheFlyPressure": false,
      "PressureChange": 5.0,
      "RadiatorChange": 10.0,
      "RandomBrakeDelay": 0.0,
      "RandomTireDelay": 1.0,
      "RearWingAdjust": 20.0,
      "RearWingReplace": 50.0,
      "SimultaneousStopGo": false,
      "SpringRubberChange": 0.0,
      "TireTimeConcurrent": 0.0,
      "TrackBarChange": 0.0,
      "TwoTireChange": 4.5,
      "WedgeChange": 0.0,
      "virtualEnergyFillRate": 0.02500000037252903,
      "virtualEnergyInsert": 0.0,
      "virtualEnergyRandomDelay": 0.0,
      "virtualEnergyRemove": 0.0,
      "virtualEnergyTimeConcurrent": 1.0
    }
  },
  "racePosition": {
    "gapToFirstInClassLaps": 3,
    "gapToFirstInClassTime": 0.0,
    "gapToLastInClassLaps": 0,
    "gapToLastInClassTime": 0.0,
    "placeInClass": 18,
    "placeOverall": 43
  },
  "sessionTime": {
    "timeOfDay": 38537.375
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
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `currentWeather` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `fuelInfo` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `pitMenu` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `pitRecommendations` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `pitStopLength` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `pitStopTimes` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `racePosition` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `sessionTime` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `teamInfo` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `wearables` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `weatherForecast` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |

### Notes & Edge Cases

- The example is a sanitized excerpt of a 15,716-byte response; omitted nested sections are not exhaustive.
- Driver, team, persistent identifier, signature, and file-path values were redacted or omitted for anonymization.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
