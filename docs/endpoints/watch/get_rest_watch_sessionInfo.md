# `GET /rest/watch/sessionInfo`

Returns information about the session the game is currently showing (live session or replay).

---

## `GET /rest/watch/sessionInfo`

Returns a JSON object describing the current session: track, session type, times, weather, players, flags.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Main menu, replay loading, live session, and active replay (tested states)
- **Source:** Direct observation (LMU 1.5.0.2) and [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/session.ts`, `src/main/api/replay.ts`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed payload (published by lmu-steward in `src/main/api/session.ts`):

```json
{
  "ambientTemp": 30.029863147605113,
  "averagePathWetness": 0.0,
  "currentEventTime": 0.0,
  "darkCloud": 0.0,
  "endEventTime": 1200.0,
  "gameMode": "UNKNOWN",
  "gamePhase": 9,
  "inRealtime": false,
  "lapDistance": 5820.32568359375,
  "maxPathWetness": 0.0,
  "maxPlayers": 0,
  "maxTime": 1200.0,
  "maximumLaps": 4294967295,
  "minPathWetness": 0.0,
  "numRedLights": 4,
  "numberOfPlayers": 0,
  "numberOfVehicles": 20,
  "passwordProtected": false,
  "playerFileName": "Settings",
  "playerName": "Player Name",
  "raceCompletion": { "timeCompletion": -1.0 },
  "raining": 0.0,
  "sectorFlag": ["UNKNOWN", "UNKNOWN", "UNKNOWN"],
  "serverName": "-none-",
  "serverPort": 0,
  "session": "RACE1",
  "startEventTime": 5.0,
  "startLightFrame": 0,
  "timeRemainingInGamePhase": 1200.0,
  "trackName": "Sebring International Raceway",
  "trackTemp": 42.9999793758962,
  "windSpeed": { "velocity": 0.0, "x": 0.0, "y": 0.0, "z": 0.0 },
  "yellowFlagState": "NONE"
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `trackName` | `string` | Full name of the circuit, e.g. `"Sebring International Raceway"`. May differ from replay metadata names (e.g. `DAYTONARC`) — lmu-steward uses an alias table to match them. | |
| `session` | `string` | Session type the game is showing, e.g. `"RACE1"`. Replay metadata may omit the number (`RACE`). | |
| `currentEventTime` | `number` | Current time in the event. Keeps advancing in real time even while a replay is being watched (measured by lmu-steward). | seconds |
| `startEventTime` / `endEventTime` / `maxTime` / `timeRemainingInGamePhase` | `number` | Event timing values | seconds |
| `lapDistance` | `number` | Distance along the lap | meters |
| `gameMode` | `string` | Game mode | e.g. `"UNKNOWN"` |
| `gamePhase` | `number` | Game phase | e.g. `9` |
| `inRealtime` | `boolean` | Whether the session is in real time | |
| `ambientTemp` / `trackTemp` | `number` | Air / track temperature | unit not specified by source |
| `averagePathWetness` / `maxPathWetness` / `minPathWetness` / `raining` / `darkCloud` | `number` | Wetness / rain / cloud values | |
| `windSpeed` | `object` | `{ "velocity": number, "x": number, "y": number, "z": number }` | |
| `sectorFlag` | `string[]` | Flag for each sector | e.g. `["UNKNOWN","UNKNOWN","UNKNOWN"]` |
| `yellowFlagState` | `string` | Yellow flag state | e.g. `"NONE"` |
| `numRedLights` | `number` | Red lights count | |
| `startLightFrame` | `number` | Start lights frame | |
| `numberOfPlayers` / `numberOfVehicles` / `maxPlayers` | `number` | Player / vehicle counts | |
| `maximumLaps` | `number` | Maximum laps | e.g. `4294967295` (unset/max uint32) |
| `passwordProtected` | `boolean` | Server password protection | |
| `serverName` / `serverPort` | `string` / `number` | Server name and port | e.g. `"-none-"`, `0` |
| `playerName` / `playerFileName` | `string` | Player profile name and file | |
| `raceCompletion` | `object` | `{ "timeCompletion": number }` | e.g. `-1.0` when not finished |

### Notes & Edge Cases

- The example payload is anonymized: the player name is replaced with a placeholder.
- lmu-steward uses `trackName` and `session` to verify that the replay the game is showing matches the expected one; track names can differ between the API and replay metadata (measured 2026-08-10: `"Daytona International Speedway Road Course"` vs `DAYTONARC`).
- While a replay is being watched, `currentEventTime` and standings keep reporting the **live** session, not the replayed moment (measured by lmu-steward on 2026-08-08).
- At the main menu, the endpoint returned `200 OK` with a zero-byte body; clients must not attempt to parse that body as session JSON.
- During one observed replay-loading transition, requests timed out or returned an empty body. Treat these responses as transient and retry with a delay.
- In the ready replay observation, `trackName` and `session` were populated and `inRealtime` was `false`.
- See [Edge cases](../../reference/edge-cases.md) for the complete loading sequence.

- Shared field definitions, enum values, units, sentinels, and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
