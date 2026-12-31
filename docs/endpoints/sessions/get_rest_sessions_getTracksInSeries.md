# `GET /rest/sessions/getTracksInSeries`

Returns the tracks and layouts in the current series.

---

## `GET /rest/sessions/getTracksInSeries`

Returns the tracks and layouts in the current series.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any (tested during solo AI race; inactive behavior not retested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response excerpt (`Content-Type: application/json; charset=utf-8`; identifiers and paths redacted):

```json
[
  {
    "cmpName": "Sebring_2023",
    "corners": "17",
    "countryCode": "US",
    "defaultPracticeStartTime": 655,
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
    "eventName": "1000 Miles of Sebring",
    "isOwned": true,
    "location": "Sebring, Florida, USA",
    "properTrackName": "Sebring International Raceway",
    "sceneDesc": "SEBRINGWEC",
    "trackLength": "6.019",
    "trackName": "Sebring International Raceway",
    "type": "Permanent Road Course",
    "version": "1.31"
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Array entry | `object` | Track/layout metadata | 37 entries observed in the full response |
| `sceneDesc` / `cmpName` | `string` | Scene and component identifiers | Observed values include `SEBRINGWEC` and `Sebring_2023` |
| `properTrackName` / `trackName` / `eventName` | `string` | Track, venue, and event names | Observed values vary by entry |
| `defaultPracticeWeather` / `defaultQualifyWeather` / `defaultRaceWeather` | `array` | Default weather entries | Weather arrays observed with five entries each |
| `id`, `sceneSig`, `image`, `thumbnail`, `premId` | `string` / `number` | Persistent identifiers and asset metadata | Present in the full response; redacted or omitted in the example |

### Notes & Edge Cases

- The example is an excerpt of 37 observed entries from a 101,034-byte response.
- The list can depend on the installed content and current series; only this snapshot was tested.
- Persistent identifiers, signatures, and asset paths were redacted or omitted; weather arrays are shortened in the excerpt.
- This endpoint returned `Content-Type: application/json; charset=utf-8`.

Shared session fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
