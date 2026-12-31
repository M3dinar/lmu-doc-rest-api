# `GET /rest/sessions/getTracksAll`

Returns the list of available tracks and layouts.

---

## `GET /rest/sessions/getTracksAll`

Returns the list of available tracks and layouts.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any (tested during solo AI race; inactive behavior not retested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification; [NeoPedal](https://github.com/Keenny38/NeoPedal), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response excerpt (`Content-Type: application/json; charset=utf-8`; identifiers and paths redacted):

```json
[
  {
    "cmpName": "PortimaoWEC_2023",
    "corners": "15",
    "countryCode": "PT",
    "defaultPracticeStartTime": 660,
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
      }
    ],
    "eventName": "4 Hours of Portimao",
    "isOwned": true,
    "location": "Portimão, Portugal",
    "properTrackName": "Algarve International Circuit",
    "sceneDesc": "PORTIMAOELMS",
    "trackLength": "4.653",
    "trackName": "Algarve International Circuit",
    "type": "Road Course",
    "version": "1.29"
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Array entry | `object` | Track/layout metadata | 42 entries observed in the full response |
| `sceneDesc` / `cmpName` | `string` | Scene and component identifiers | Observed values include `PORTIMAOELMS` and `PortimaoWEC_2023` |
| `properTrackName` / `trackName` / `eventName` | `string` | Track, venue, and event names | Observed values vary by entry |
| `defaultPracticeWeather` / `defaultQualifyWeather` / `defaultRaceWeather` | `array` | Default weather entries | Weather arrays observed with five entries each |
| `id`, `sceneSig`, `image`, `thumbnail`, `premId` | `string` / `number` | Persistent identifiers and asset metadata | Present in the full response; redacted or omitted in the example |

### Notes & Edge Cases

- The example is an excerpt of 42 observed entries from a 114,536-byte response.
- Persistent identifiers, signatures, and asset paths were redacted or omitted; weather arrays are shortened in the excerpt.
- NeoPedal previously documented alternate-layout names; direct observation on LMU 1.5.0.2 confirms the response structure.
- This endpoint returned `Content-Type: application/json; charset=utf-8`.

Shared session fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
