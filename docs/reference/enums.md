# Enums & Reference Values

Shared enums, status codes, and units observed across the LMU REST API.

> [!NOTE]
> Only add values that have been directly observed in API responses.

## Connection & Rates

*(Observed in [lmu-steward](https://github.com/misirlu13/lmu-steward) `constants.ts`)*

- **Default Base URL:** `http://localhost:6397`
- **Standings / Scoring Update Rate:** `~5 Hz` (`/rest/watch/standings` updates `carPosition` at ~5 Hz)

## Units

- **Distances** (e.g., `PitEntryDist`, brake thickness): meters (`m`)
- **Durations / Lap Times** (e.g., `total`, `damage`, `lapStartET`, `timeIntoLap`, `estimatedLapTime`): seconds (`s`)
- **Probabilities** (e.g., `WNV_RAIN_CHANCE`): percentage (`0`–`100` %)

## Enums

### Replay Commands (`REPLAY_COMMANDS`)

*(Observed in [lmu-steward](https://github.com/misirlu13/lmu-steward) `constants.ts`)*

- **UI toggles (`POST /rest/hud/toggle/{component}`):**
  - `speedo` (`TOGGLE_SPEEDOMETER`) — accepted, verified on LMU 1.5.0.2
  - `trackMap` (`TOGGLE_TRACK_MAP`) — accepted, verified on LMU 1.5.0.2
  - `hud` (`TOGGLE_HUD`) — rejected by the game with `400 Invalid request` (observed on LMU 1.5.0.2)
  - `replayUI` (`TOGGLE_REPLAY_UI`) — rejected by the game with `400 Invalid request` (observed on LMU 1.5.0.2)
  - `all` (`TOGGLE_ALL`) — rejected by the game with `400 Invalid request` on `/rest/hud/toggle/all` (observed on LMU 1.5.0.2); the global toggle goes through `POST /rest/sessions/setHudOnWatchScreen` + `POST /rest/watch/replay/setReplayUIVisible` instead
- **Time:**
  - `replayTime` (`SET_TIME`)
- **Focus car:**
  - `focusForward` (`NEXT_CAR`)
  - `focusBackward` (`PREVIOUS_CAR`)
  - `focusCar` (`FOCUS_CAR`)
- **Scan / VCR playback (`/rest/watch/replayCommand/{command}`):**
  - `VCRCOMMAND_REVERSESCAN` (`REVERSE_SCAN`)
  - `VCRCOMMAND_PLAYBACKWARDS` (`PLAYBACK_BACKWARDS`)
  - `VCRCOMMAND_SLOWBACKWARDS` (`SLOW_BACKWARDS`)
  - `VCRCOMMAND_STOP` (`STOP`)
  - `VCRCOMMAND_SLOW` (`SLOW`)
  - `VCRCOMMAND_PLAY` (`PLAY`)
  - `VCRCOMMAND_FORWARDSCAN` (`FORWARD_SCAN`)

- Shared field definitions, camera/HUD enums, sentinel values, and response conventions: see [fields.md](fields.md).

## Options

### Option Value Types

- `LONG`, `FLOAT`, and `STRING` were observed as `valueType` values in `GET /rest/options/settings` (LMU 1.5.x; exact patch not exposed).
- Some top-level option entries are `null` rather than option objects.

### Options Status and Response Conventions

- `GET /rest/options/assign/changestatus` returned `Status: 0`; its meaning was not established from the response.
- `GET /rest/options/resetVRView` returned `400 Bad Request` with an empty body while the game was in `Setup`; the Swagger specification lists a `200` response.
- JSON responses from the tested option GET endpoints used `Content-Type: text/plain`.
