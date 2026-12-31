# `GET /rest/sessions/weather`

Returns weather forecast data for Practice, Qualify, and Race sessions.

---

## `GET /rest/sessions/weather`

Returns weather forecast data for Practice, Qualify, and Race sessions.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any (tested during solo AI race; inactive behavior not retested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification; [TinyPedal](https://github.com/TinyPedal/TinyPedal), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response excerpt (`Content-Type: text/plain`; only START nodes included):

```json
{
  "PRACTICE": {
    "START": {
      "WNV_HUMIDITY": {
        "currentValue": 41,
        "stringValue": "41%"
      },
      "WNV_RAIN_CHANCE": {
        "currentValue": 0,
        "stringValue": "0%"
      },
      "WNV_SKY": {
        "currentValue": 1,
        "stringValue": "Light Clouds"
      },
      "WNV_TEMPERATURE": {
        "currentValue": 28,
        "stringValue": "28 °"
      },
      "WNV_WINDDIRECTION": {
        "currentValue": 2,
        "stringValue": "East"
      },
      "WNV_WINDSPEED": {
        "currentValue": 20,
        "stringValue": "72.0 kph"
      }
    }
  },
  "QUALIFY": {
    "START": {
      "WNV_HUMIDITY": {
        "currentValue": 51,
        "stringValue": "51%"
      },
      "WNV_RAIN_CHANCE": {
        "currentValue": 0,
        "stringValue": "0%"
      },
      "WNV_SKY": {
        "currentValue": 0,
        "stringValue": "Clear"
      },
      "WNV_TEMPERATURE": {
        "currentValue": 26,
        "stringValue": "26 °"
      },
      "WNV_WINDDIRECTION": {
        "currentValue": 5,
        "stringValue": "South West"
      },
      "WNV_WINDSPEED": {
        "currentValue": 3,
        "stringValue": "10.8 kph"
      }
    }
  },
  "RACE": {
    "START": {
      "WNV_HUMIDITY": {
        "currentValue": 55,
        "stringValue": "55%"
      },
      "WNV_RAIN_CHANCE": {
        "currentValue": 0,
        "stringValue": "0%"
      },
      "WNV_SKY": {
        "currentValue": 0,
        "stringValue": "Clear"
      },
      "WNV_TEMPERATURE": {
        "currentValue": 22,
        "stringValue": "22 °"
      },
      "WNV_WINDDIRECTION": {
        "currentValue": 5,
        "stringValue": "South West"
      },
      "WNV_WINDSPEED": {
        "currentValue": 7,
        "stringValue": "25.2 kph"
      }
    }
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `PRACTICE` / `QUALIFY` / `RACE` | `object` | Weather forecast grouped by session type | Each contains `START`, `NODE_25`, `NODE_50`, `NODE_75`, and `FINISH` in the full response |
| Weather setting entry | `object` | Forecast value and display string | Contains `currentValue` and `stringValue` |
| `WNV_HUMIDITY` / `WNV_RAIN_CHANCE` | `object` | Humidity and rain-chance settings | `stringValue` observed with `%` suffix |
| `WNV_SKY` | `object` | Sky condition setting | Display values include `"Clear"` and `"Light Clouds"` |
| `WNV_TEMPERATURE` | `object` | Temperature setting | Display values observed with `°` suffix |
| `WNV_WINDDIRECTION` / `WNV_WINDSPEED` | `object` | Wind direction and speed settings | Numeric `currentValue` and display `stringValue` observed |

### Notes & Edge Cases

- The example includes only the `START` node for each session; the other forecast nodes were observed in the full response but omitted from the excerpt.
- TinyPedal uses this route with `active_only=False`; the direct test was performed during the solo AI race.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared session fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
