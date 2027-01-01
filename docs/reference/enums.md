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

## Options

### Option Value Types

- `LONG`, `FLOAT`, and `STRING` were observed as `valueType` values in `GET /rest/options/settings` (LMU 1.5.0.2).
- Some top-level option entries are `null` rather than option objects.

### Options Status and Response Conventions

- `GET /rest/options/assign/changestatus` returned `Status: 0`; its meaning was not established from the response.
- `GET /rest/options/resetVRView` returned `400 Bad Request` with an empty body while the game was in `Setup`; the Swagger specification lists a `200` response.
- JSON responses from the tested option GET endpoints used `Content-Type: text/plain`.

## Profile

- **Observed boolean responses:** `GET /rest/profile/eacActive` returned `true`; `GET /rest/profile/firstRun` and `GET /rest/profile/inDevMode` returned `false` (LMU 1.5.0.2). These endpoints return bare JSON booleans, not objects.
- **Language:** `english` was observed in `GET /rest/profile/profileInfo/getProfileInfo`; this is not an exhaustive language enum.
- **Response convention:** the tested profile GET endpoints returned JSON with `Content-Type: text/plain`.
- **Sensitive data:** `authSessionTicket` and profile identifiers must be redacted from documentation examples.

## Navigation

- **Observed `state` values (LMU 1.5.0.2):** `gamePhase: BEFORE`, `gameSession: PRACTICE1`, `gameState: GSTATE_SETUP`, `GSTATE_INIT`, `GSTATE_DYN`, `internalStateCode: OP_RAN_REALTIME_PASS`, `navigationState: NAV_MAIN_MENU`, `NAV_EVENT`, `settingMode: SETTING_GRANDPRIX`, `SETTING_REPLAY_PLAYBACK`, `steamBetaBranchName: default`, and `userState: DEFAULT`. These are observations, not exhaustive enums.
- **Loading state:** `loading: false` and `percentage: -1.0` were observed at the menu and in the ready replay state. During one observed replay load, `loading: true` was returned with percentage values increasing from approximately `0.17` to `1.0`; `loading: false` could still precede replay readiness.
- **Response convention:** the tested navigation GET endpoints returned JSON with `Content-Type: text/plain`.

## Garage

- **Observed boolean values (LMU 1.5.0.2):** `isRefreshInProgress` returned `false`; `showOnlyRelevantSetups` returned `true`; `summary.fixedSetupRace` and `summary.unsavedChanges` returned `false`.
- **Observed unit identifier:** `tireinfo.unitSystem` returned `US_METRIC`.
- **Observed errors:** `UIScreen/CoopOverview` returned `404 Not Found` with an empty body in the tested state; the tested `setup/notes/(.*)` path values also returned `404` with empty bodies.
- **Response convention:** the tested garage GET endpoints returned JSON with `Content-Type: text/plain`.
