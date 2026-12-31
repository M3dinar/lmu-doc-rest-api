# `GET /navigation/GetLoadingScreen`

Returns selected vehicle and track metadata for the loading screen.

---

## `GET /navigation/GetLoadingScreen`

Returns selected vehicle and track metadata for the loading screen.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "selectedCar": {
    "classes": [
      "Hypercar",
      "Toyota_GR010",
      "WEC2026"
    ],
    "desc": "Toyota Racing 2026 #7:LM",
    "engine": "Toyota H8909 3.5L V6 Twin-turbo",
    "fullTeam": "Toyota Racing",
    "isOwned": true,
    "liveryName": "Le Mans",
    "manufacturer": "Toyota",
    "number": "7",
    "vehicle": "Toyota Racing 2026 #7:LM 1.57",
    "drivers": [
      {
        "name": "Driver Name",
        "nationality": "GB",
        "skill": "Platinum"
      }
    ]
  },
  "trackInfo": {
    "cmpName": "LeMans_2023",
    "corners": "38",
    "countryCode": "FR",
    "defaultPracticeStartTime": 840,
    "defaultPracticeWeather": [
      {
        "Duration": 30,
        "Humidity": 41,
        "RainChance": 0,
        "Sky": 1,
        "StartTime": 540,
        "Temperature": 28,
        "WindDirection": 2,
        "WindSpeed": 20
      },
      {
        "Duration": 30,
        "Humidity": 38,
        "RainChance": 0,
        "Sky": 1,
        "StartTime": 570,
        "Temperature": 29,
        "WindDirection": 2,
        "WindSpeed": 18
      },
      {
        "Duration": 30,
        "Humidity": 39,
        "RainChance": 0,
        "Sky": 1,
        "StartTime": 600,
        "Temperature": 30,
        "WindDirection": 1,
        "WindSpeed": 16
      },
      {
        "Duration": 30,
        "Humidity": 38,
        "RainChance": 0,
        "Sky": 1,
        "StartTime": 630,
        "Temperature": 31,
        "WindDirection": 1,
        "WindSpeed": 16
      },
      {
        "Duration": 30,
        "Humidity": 36,
        "RainChance": 0,
        "Sky": 1,
        "StartTime": 660,
        "Temperature": 31,
        "WindDirection": 1,
        "WindSpeed": 12
      }
    ]
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `selectedCar` | `object` | Selected vehicle metadata | Includes class, driver, engine, team, and vehicle fields |
| `trackInfo` | `object` | Track and event metadata | Includes circuit identifiers and default session/weather settings |
| `defaultPracticeWeather` / `defaultQualifyWeather` / `defaultRaceWeather` | `array` | Weather entries for each session | Entries contain duration, humidity, rain, sky, start time, temperature, and wind fields |

### Notes & Edge Cases

- The example is an excerpt of the observed 3,794-byte response; omitted fields are not exhaustive.
- Driver names, persistent identifiers, signatures, and file paths were redacted or omitted for anonymization.
- The response is a JSON object served as `Content-Type: text/plain`.

Shared navigation fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
