# `GET /rest/sessions/SaveLoad/getSaveJSON`

Returns the current session save data as JSON.

---

## `GET /rest/sessions/SaveLoad/getSaveJSON`

Returns the current session save data as JSON.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session (tested during solo AI race with AI participants)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response excerpt (`Content-Type: text/plain`; nested save data omitted):

```json
{
  "RealRoad": null,
  "VehicleSetup": "",
  "aiVehicles": [],
  "calculateRaceLaps": 2147483647,
  "currentSession": 10,
  "gamePhase": 0,
  "maxLaps": 2147483647,
  "saveVersion": 18,
  "sessionFinished": false,
  "sessionState": 8,
  "sessionTimescale": 1.0
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `RealRoad` | `null` | Observed top-level save field | Type observed in the full response |
| `SessionPreset` | `object` | Observed top-level save field; nested vehicle/session data omitted from the example | Type observed in the full response |
| `VehicleSetup` | `string` | Observed top-level save field | Type observed in the full response |
| `Weather` | `array` | Observed top-level save field; array contents omitted from the example | Type observed in the full response |
| `aiVehicles` | `array` | Observed top-level save field; array contents omitted from the example | Type observed in the full response |
| `allowedVehiclesFilter` | `object` | Observed top-level save field | Type observed in the full response |
| `calculateRaceLaps` | `integer` | Observed top-level save field | Type observed in the full response |
| `cloudCoverage` | `number` | Observed top-level save field | Type observed in the full response |
| `coop` | `null` | Observed top-level save field | Type observed in the full response |
| `coopGameID` | `string` | Observed top-level save field | Type observed in the full response |
| `currentSession` | `integer` | Observed top-level save field | Type observed in the full response |
| `currentTemp` | `number` | Observed top-level save field | Type observed in the full response |
| `endET` | `number` | Observed top-level save field | Type observed in the full response |
| `eventTimescale` | `number` | Observed top-level save field | Type observed in the full response |
| `gamePhase` | `integer` | Observed top-level save field | Type observed in the full response |
| `greenET` | `number` | Observed top-level save field | Type observed in the full response |
| `maxLaps` | `integer` | Observed top-level save field | Type observed in the full response |
| `pitExitLight` | `integer` | Observed top-level save field | Type observed in the full response |
| `playerVehicle` | `object` | Observed top-level save field; nested vehicle/session data omitted from the example | Type observed in the full response |
| `raceMaxTime` | `number` | Observed top-level save field | Type observed in the full response |
| `rainIntensity` | `number` | Observed top-level save field | Type observed in the full response |
| `raining` | `number` | Observed top-level save field | Type observed in the full response |
| `redLightET` | `number` | Observed top-level save field | Type observed in the full response |
| `saveVersion` | `integer` | Observed top-level save field | Type observed in the full response |
| `sessionET` | `number` | Observed top-level save field | Type observed in the full response |
| `sessionFinished` | `boolean` | Observed top-level save field | Type observed in the full response |
| `sessionState` | `integer` | Observed top-level save field | Type observed in the full response |
| `sessionTimescale` | `number` | Observed top-level save field | Type observed in the full response |
| `startET` | `number` | Observed top-level save field | Type observed in the full response |
| `startTime` | `number` | Observed top-level save field | Type observed in the full response |
| `timeOfDay` | `number` | Observed top-level save field | Type observed in the full response |
| `uniqueSessionID` | `integer` | Observed top-level save field | Type observed in the full response |

### Notes & Edge Cases

- The example is an excerpt of 32 observed top-level entries from a 120,517-byte response.
- Player, AI, coop, setup, and other nested data were omitted or redacted; the observed `aiVehicles` array was empty in this snapshot.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared session fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
