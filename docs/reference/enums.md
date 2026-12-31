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

## Sessions

- **Observed `GetGameState` values (LMU 1.5.0.2):** `MultiStintState: DRIVING`, `PitState: NONE`, `gamePhase: GPHASE_FORMATION`, `exitGarageState: None`, and `teamVehicleState: IN CONTROL`. These are observations, not exhaustive enums.
- **Observed session values:** `GetSessionsInfoForEvent` returned `name: RACE`; `amount` returned `PRACTICE: 0`, `QUALIFY: 0`, `RACE: 1`, and `WARMUP: 0`; `restartStintAvailable` returned `false`.
- **Response content types:** the tested session GET endpoints generally returned `text/plain`; `getTracksAll` and `getTracksInSeries` returned `application/json; charset=utf-8`.
