# `GET /rest/garage/UIScreen/TireManagement`

Returns tire inventory, expected usage, compound conditions, wearables, and related race data.

---

## `GET /rest/garage/UIScreen/TireManagement`

Returns tire inventory, expected usage, compound conditions, wearables, and related race data.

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
    "ambientTempKelvin": 293.1480901058042,
    "cloudCoverage": 0.0,
    "humidity": 0.5,
    "lightLevel": 0.9727250933647156,
    "rainIntensity": 0.0,
    "raining": 0.0,
    "trackTempKelvin": 305.32198838009367
  },
  "expectedUsage": {
    "compoundsWearPerLap": [
      {
        "type": "Soft",
        "wearPerLap": 0.1
      },
      {
        "type": "Medium",
        "wearPerLap": 0.1
      }
    ],
    "fuelConsumption": 6.793387413024902,
    "fuelFractionPerLap": 0.06175806745886803,
    "virtualEnergyConsumption": 69751248.0,
    "virtualEnergyFractionPerLap": 0.07715845853090286
  },
  "optimalCompoundConditions": {
    "compounds": [
      {
        "optimalTemperature": 81.0,
        "type": "Soft"
      },
      {
        "optimalTemperature": 92.0,
        "type": "Medium"
      }
    ]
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
    "timeOfDay": 38537.44140625
  },
  "tireInvGarageOptions": {
    "newTiresRemaining": 16,
    "selectedTires": [
      {
        "compoundIndex": 0,
        "index": 1,
        "isUsed": false,
        "type": 0,
        "wearValue": 100
      },
      {
        "compoundIndex": 0,
        "index": 1,
        "isUsed": false,
        "type": 0,
        "wearValue": 100
      }
    ],
    "tireOptions": [
      [
        {
          "compoundIndex": 0,
          "index": 0,
          "isUsed": true,
          "type": 2,
          "wearValue": 100
        },
        {
          "compoundIndex": 0,
          "index": 1,
          "isUsed": false,
          "type": 0,
          "wearValue": 100
        }
      ],
      [
        {
          "compoundIndex": 0,
          "index": 0,
          "isUsed": true,
          "type": 2,
          "wearValue": 100
        },
        {
          "compoundIndex": 0,
          "index": 1,
          "isUsed": false,
          "type": 0,
          "wearValue": 100
        }
      ]
    ]
  },
  "tireInventory": {
    "bestConditionsUsed": [
      [
        100,
        100
      ],
      [
        -1,
        -1
      ]
    ],
    "maxAvailableTires": 24,
    "newTires": 16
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
        "brakeTemp": 294.3737622892922,
        "compound": 0,
        "tirePressure": 141.44834367865514,
        "tireTemp": 306.2617492675781
      },
      {
        "brakeTemp": 294.3737416576977,
        "compound": 0,
        "tirePressure": 141.44468053667066,
        "tireTemp": 306.2623596191406
      }
    ]
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `currentWeather` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `expectedUsage` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `optimalCompoundConditions` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `pitMenu` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `racePosition` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `sessionTime` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `teamInfo` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `tireInvGarageOptions` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `tireInventory` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `wearables` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `weatherForecast` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `wheelInfo` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |

### Notes & Edge Cases

- The example is a sanitized excerpt of a 18,102-byte response; omitted nested sections are not exhaustive.
- Driver, team, persistent identifier, signature, and file-path values were redacted or omitted for anonymization.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
