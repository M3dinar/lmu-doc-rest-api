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

- **UI toggles:**
  - `speedo` (`TOGGLE_SPEEDOMETER`)
  - `trackMap` (`TOGGLE_TRACK_MAP`)
  - `hud` (`TOGGLE_HUD`)
  - `replayUI` (`TOGGLE_REPLAY_UI`)
  - `all` (`TOGGLE_ALL`)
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
