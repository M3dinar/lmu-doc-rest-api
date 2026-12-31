# `GET /rest/garage/UIScreen/CarSetupOverview`

Returns car setup, weather, race-position, and session metadata for the setup overview screen.

---

## `GET /rest/garage/UIScreen/CarSetupOverview`

Returns car setup, weather, race-position, and session metadata for the setup overview screen.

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
    "ambientTempKelvin": 293.1480515295427,
    "cloudCoverage": 0.0,
    "humidity": 0.5,
    "lightLevel": 0.9727181792259216,
    "rainIntensity": 0.0,
    "raining": 0.0,
    "trackTempKelvin": 305.32198838009367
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
    "timeOfDay": 38537.1953125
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
| `carPresetSetups` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `carSetup` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `currentWeather` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `racePosition` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `sessionTime` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `teamInfo` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `weatherForecast` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |

### Notes & Edge Cases

- The example is a sanitized excerpt of a 43,446-byte response; omitted nested sections are not exhaustive.
- Driver, team, persistent identifier, signature, and file-path values were redacted or omitted for anonymization.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
