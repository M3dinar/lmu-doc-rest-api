# `GET /rest/garage/UIScreen/SessionSetup`

Returns session setup data including class selection, grid state, selected car, and track metadata.

---

## `GET /rest/garage/UIScreen/SessionSetup`

Returns session setup data including class selection, grid state, selected car, and track metadata.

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
  "classesSelection": [
    "GTE",
    "GT3"
  ],
  "fullGrid": false,
  "selectedCar": {
    "classes": [
      "Hypercar",
      "Toyota_GR010"
    ],
    "classesOverride": "",
    "desc": "Redacted 2026 #7:LM",
    "dlcAppID": 0,
    "drivers": [
      {
        "name": "Redacted",
        "nationality": "GB",
        "skill": "Platinum"
      },
      {
        "name": "Redacted",
        "nationality": "JP",
        "skill": "Platinum"
      }
    ],
    "engine": "Toyota H8909 3.5L V6 Twin-turbo",
    "fullPathTree": "WEC 2026, Hypercar, Toyota TR010",
    "fullTeam": "Redacted",
    "id": "<redacted>",
    "isOwned": true,
    "liveryName": "Le Mans",
    "manufacturer": "Toyota",
    "number": "7",
    "premID": 999998,
    "primaryVehFile": true,
    "sig": "<redacted>",
    "team": "Redacted",
    "teamFounded": "",
    "teamHeadquarters": "",
    "vehFile": "<redacted>",
    "vehicle": "Redacted 2026 #7:LM 1.57"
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
      }
    ],
    "defaultQualifyStartTime": 1200,
    "defaultQualifyWeather": [
      {
        "Duration": 30,
        "Humidity": 51,
        "RainChance": 0,
        "Sky": 0,
        "StartTime": 540,
        "Temperature": 26,
        "WindDirection": 5,
        "WindSpeed": 3
      },
      {
        "Duration": 30,
        "Humidity": 51,
        "RainChance": 0,
        "Sky": 0,
        "StartTime": 570,
        "Temperature": 26,
        "WindDirection": 5,
        "WindSpeed": 3
      }
    ],
    "defaultRaceLengthLaps": 0,
    "defaultRaceLengthTime": 1440,
    "defaultRaceStartTime": 960,
    "defaultRaceWeather": [
      {
        "Duration": 30,
        "Humidity": 55,
        "RainChance": 0,
        "Sky": 0,
        "StartTime": 540,
        "Temperature": 22,
        "WindDirection": 5,
        "WindSpeed": 7
      },
      {
        "Duration": 30,
        "Humidity": 50,
        "RainChance": 0,
        "Sky": 0,
        "StartTime": 570,
        "Temperature": 20,
        "WindDirection": 6,
        "WindSpeed": 8
      }
    ],
    "dlcAppID": 0,
    "eventName": "Circuit de la Sarthe Mulsanne",
    "grandPrixName": "Circuit de la Sarthe Mulsanne",
    "id": "<redacted>",
    "image": "<redacted>",
    "isOwned": true,
    "layoutName": "Mulsanne Circuit",
    "location": "Le Mans, France",
    "officialEvent": false,
    "openingYear": "1923",
    "premId": 999998,
    "properTrackName": "Circuit de la Sarthe Mulsanne",
    "sceneDesc": "LEMANSWEC_MULSANNE",
    "sceneSig": "<redacted>",
    "thumbnail": "<redacted>",
    "trackLength": "13.626",
    "trackName": "Circuit de la Sarthe",
    "type": "Road Course",
    "version": "1.39"
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `classesSelection` | `array` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `fullGrid` | `boolean` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `selectedCar` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `trackInfo` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |

### Notes & Edge Cases

- The example is a sanitized excerpt of a 4,295-byte response; omitted nested sections are not exhaustive.
- Driver, team, persistent identifier, signature, and file-path values were redacted or omitted for anonymization.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
