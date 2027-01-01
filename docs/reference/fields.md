# Shared Fields & Conventions

Common field definitions, enum values, units, sentinel values, and response conventions observed across the LMU REST API (LMU 1.5.0.2 unless noted).

For replay VCR commands and general units, see [Enums & Reference Values](enums.md).

## Vehicle & Standings Fields

Fields shared by `GET /rest/watch/standings`, `GET /rest/watch/standings/history`, and related payloads.

| Field | Type | Description | Observed values |
| :--- | :--- | :--- | :--- |
| `slotID` | `integer` | Vehicle slot identifier — matches `GET /rest/watch/focus` and `PUT /rest/watch/focus/{slotid}` | `0`–`43` observed (44 vehicles) |
| `position` | `integer` | Standing position | `int` |
| `driverName` | `string` | Driver name — anonymized in examples | `string` |
| `vehicleName` | `string` | Full vehicle / livery name | e.g. `"Z06GT3R Custom Team 2025 #397"` |
| `vehicleFilename` | `string` | Vehicle file identifier | e.g. `"397_25_Z06GT3R"` |
| `carId` | `string` | Car identifier hash | `string` |
| `carNumber` | `string` | Car number assigned by the game/server | e.g. `"1"` |
| `carClass` | `string` | Vehicle class — see enum values below | `"GT3"`, `"LMP2_ELMS"` observed |
| `fullTeamName` | `string` | Team name displayed by the game | `string` |
| `focus` / `hasFocus` | `boolean` | Whether this car is focused on camera | observed `false` |
| `player` | `boolean` | Whether this entry is the local player | observed `false` |
| `flag` | `string` | Current flag | `"GREEN"` observed |
| `sector` | `string` | Current sector | `"SECTOR1"` observed |
| `gamePhase` | `string` / `number` | Game phase — **string in standings** (e.g. `"FORMATION"`), **number in `sessionInfo`** (e.g. `9`) | observed both |
| `pitState` / `pitGroup` / `pitting` / `pitstops` | `string` / `string` / `boolean` / `integer` | Pit state, pit group, pitting flag, pit stop count | `"NONE"`, `"Group24"` observed |
| `fuelFraction` / `veFraction` | `number` | Fuel / vehicle fraction | `0.0`–`1.0` observed |
| `lapsCompleted` / `lapsBehindLeader` / `lapsBehindNext` / `lapsBehindClassLeader` | `integer` | Lap counters and gaps in laps | `int` |
| `lapStartET` / `timeIntoLap` / `estimatedLapTime` / `lastLapTime` / `bestLapTime` | `number` | Lap timing values | seconds (`float`) |
| `timeBehindLeader` / `timeBehindNext` / `timeBehindClassLeader` | `number` | Time gaps to leaders | seconds (`float`) |
| Sector timing fields (`bestLapSectorTime1/2`, `bestSectorTime1/2`, `currentSectorTime1/2`, `lastSectorTime1/2`) | `number` | Sector timing values | seconds (`float`); `-1.0` when unset |
| `lapDistance` / `pathLateral` / `trackEdge` / `pitLapDistance` | `number` | Distance / lateral / edge values | meters |
| `qualification` / `penalties` / `inControl` | `integer` | Qualification position, penalty count, control state | observed `36`, `0`, `3` |
| `drsActive` / `headlights` / `underYellow` / `inGarageStall` / `serverScored` | `boolean` | Various state flags | observed `false` / `true` |
| `countLapFlag` / `finishStatus` | `string` | Lap counting and finish status | `"COUNT_NEITHER"`, `"FSTAT_NONE"` observed |
| `attackMode` | `object` | `{ "remainingCount", "timeRemaining", "totalCount" }` | observed all `0` |
| `carPosition` | `object` | `{ "type", "x", "y", "z" }` | position coordinates |
| `carVelocity` / `carAcceleration` | `object` | `{ "velocity", "x", "y", "z" }` | observed all `0.0` |
| `upgradePack` | `string` | Upgrade pack identifier | hex string observed |
| `steamID` | `integer` | Steam ID — **removed from examples for anonymization** | see [CONTRIBUTING](../../CONTRIBUTING.md) |

## Common Enum Values

| Field | Observed values |
| :--- | :--- |
| `carClass` | `GT3`, `LMP2_ELMS` |
| `flag` | `GREEN` |
| `sector` | `SECTOR1` |
| `finishStatus` | `FSTAT_NONE` |
| `countLapFlag` | `COUNT_NEITHER` |
| `pitState` | `NONE` |
| `gamePhase` (standings) | `FORMATION` (string); `sessionInfo` reports a number instead |

## Camera Groups, Names & Selectable Names

- **Camera groups** (`currentCameraGroup`): `Driving`, `Trackside`, `Onboard`, `TracksideCycle`.
- **`cameraName` identifiers**: `COCKPIT`, `TVCOCKPIT`, `SWINGMAN`, `NOSECAM`, `TRACKINGxxx` (changes by itself as the trackside director cycles), `ONBOARD00`–`ONBOARD07`.
- **`selectableCameraName` values** (accepted by `setCameraByName`): `Cockpit`, `BonnetCamera`, `Swingman`, `NoseCamera`, `TracksideCycle`, `CycleGroup1`–`CycleGroup4`, `RoofCam`, `CockpitSide`, `Dashcam`, `Mirror`, `FrontBumper`, `RearBumper`, `ReverseRoofCamera`. `ONBOARD07` has an empty `selectableCameraName`.
- **`setCamera` body**: `{"cameraGroup": "Driving" | "Trackside" | "Onboard", "direction": -1 | 1}`. `direction`: `-1` steps back, `1` steps forward, `0` advances (does not step back).
- Full per-group inventory: see `get_rest_replay_CameraController_getCameraInfo.md`.

## HUD Components

- **Accepted by `POST /rest/hud/toggle/{component}`** (verified 1.5.0.2): `speedo`, `trackMap`.
- **Rejected** (`400 Invalid request`): `hud`, `replayUI`, `all`.
- **`GET /rest/hud` fields** (booleans): `chat`, `mfd`, `speedo`, `timing`, `trackMap` — reflects component visibility and can be used to read toggle states.
- Global UI toggle goes through `POST /rest/sessions/setHudOnWatchScreen` + `POST /rest/watch/replay/setReplayUIVisible` with the same boolean.

## Units & Sentinel Values

- **Times / durations / lap times**: seconds (`float`).
- **Distances**: meters (`float`).
- **`-1.0`**: unset timing value (sector/lap fields before first lap).
- **`-1`**: no focused slot / outside a session (`GET /rest/watch/focus`).
- **`4294967295`**: max uint32, observed as unset `maximumLaps` in `sessionInfo`.

## Response Conventions & Status Codes

- **Mutating endpoints** return `200 OK` with an **empty body** (`Content-Length: 0`) in all observed cases.
- **Explicit body required**: mutating endpoints expect an explicit body (`{}` or a boolean). Requests without a body were refused (`400`) or left the request hanging — one case crashed the game (see endpoint notes).
- **`400 Bad Request` plain-text bodies observed**:
  - `Invalid request` — `hud/toggle` with unsupported component (`hud`, `replayUI`, `all`).
  - `Invalid camera name` — `setCameraByName` with a `cameraName` identifier instead of a selectable name.
  - `Cannot check replay status when not in a session` — `GET /rest/replay/isActive` outside a session.
- **Content-Type quirks**: `GET /rest/hud` returns JSON with **`Content-Type: text/plain`**; most other JSON responses use `application/json`.
- `GET /rest/watch/play/{id}` returns a bare integer result code (observed `7`; meaning undetermined).

## Anonymization

Examples in this documentation must use anonymized data — driver/player names replaced with placeholders and personal identifiers (e.g. Steam IDs) removed. See [CONTRIBUTING](../../CONTRIBUTING.md).

## Session Fields

Shared structures observed in the `/rest/sessions` GET responses (LMU 1.5.0.2).

| Field / structure | Type | Description | Observed values / notes |
| :--- | :--- | :--- | :--- |
| Session option entry | `object` | Setting value and UI metadata returned by `/rest/sessions/?` | Contains `currentValue`, `numStepsTotal`, `settingID`, `stringValue`, `uiSelectionType`, and `valueType` |
| `currentValue`, `numStepsTotal`, `settingID` | `number` / `integer` | Numeric setting value and metadata | Observed on session option entries |
| `stringValue`, `uiSelectionType`, `valueType` | `string` | Display value, selector type, and value type | `Arrow`, `Switch`, `LONG`, and `FLOAT` observed |
| `scheduledSessions` | `array` | Sessions scheduled for the current event | Entries contain `airTemp`, `lengthTime`, `name`, and `rainChance` |
| Save JSON top level | `object` | Current session save data | 32 top-level entries observed; nested player/AI data omitted from examples |
| `SessionPreset`, `playerVehicle` | `object` | Nested save session and vehicle data | Present in the full response; contents redacted in examples |
| `Weather`, `aiVehicles` | `array` | Save weather and AI vehicle arrays | Arrays observed; `aiVehicles` was empty in the tested snapshot |
| Vehicle entry | `object` | Vehicle metadata returned by `getAllVehicles` | Display field is `vehicle`; identifiers, signatures, paths, and driver names are redacted in examples |
| Track entry | `object` | Track/layout metadata returned by track GET endpoints | Includes scene, event, venue, default session, and weather fields; identifiers/assets redacted |
| Opponent entry | `object` | Opponent metadata | `id` is an integer and `name` is a string; both anonymized in examples |
| `isRestartStintActionAvailable` | `boolean` | Restart-action availability | `false` observed |

## Options Fields

Shared structures observed in the `/rest/options` GET responses (LMU 1.5.0.2).

| Field / structure | Type | Description | Observed values / notes |
| :--- | :--- | :--- | :--- |
| `currentValue`, `minValue`, `maxValue`, `stepValue` | `number` | Current value and numeric bounds/step of an option entry | Numeric values; ranges vary by option |
| `stringValue` | `string` | Display string associated with an option entry | e.g. `"Off"`, `"On"`, `"metric"`, `"0.80"`; can be empty |
| `valueType` | `string` | Type of an option entry | `LONG`, `FLOAT`, `STRING` observed |
| Option entry | `object` or `null` | Value used by `GET /rest/options/settings` and `GET /rest/options/display` | Some top-level entries are `null` |
| `allControls` | `object` | Control configuration grouped into `directInput`, `gamepad`, `keyboard`, and `global` | Observed in `GET /rest/options/UIScreen/Controls` |
| `input axis properties` | `object` | Axis names mapped to `{ "center": number, "max": number, "min": number }` | Observed on control devices |
| `Available` / `Selected` | `array` / `object` | Available and selected audio/haptic device entries | Device entries contain string metadata fields |
| `HardwareDevice`, `Name`, `OutputOnDevice`, `Renderer` | `string` | Device metadata | Empty strings observed for default/disabled entries |
| `Width`, `Height`, `RefreshRate` | `integer` / `integer[]` | Resolution and its associated refresh-rate values | Observed in `GET /rest/options/getAllResolutions` |
| `liveInputs` | `object` | Live input snapshot grouped into `di`, `gamepad`, `keyboard`, and `processed inputs` | Values are a point-in-time snapshot |
| `raw inputs` / `processed inputs` | `object` | Input values keyed by control name | Analog values are numbers; buttons are booleans; `directManualShift` is an integer |
| `minmax` | `object` | Per-control `{ "min": number, "max": number }` ranges | Observed in `GET /rest/options/liveInputs` |


## Profile Fields

Shared structures observed in the `/rest/profile` GET responses (LMU 1.5.0.2).

| Field / structure | Type | Description | Observed values / notes |
| :--- | :--- | :--- | :--- |
| `name`, `nick` | `string` | Player name and nickname in profile payloads | Anonymized in examples |
| `steamID` (profile payloads) | `string` | Steam identifier returned by profile endpoints | Redacted in examples; profile payloads use a string |
| `language`, `nationality` | `string` | Profile language and nationality metadata | `english` observed for `language`; other identifiers redacted |
| `authSessionTicket` | `string` | Authentication session ticket | Sensitive; redacted in examples |
| Bare boolean response | `boolean` | Response body of `eacActive`, `firstRun`, and `inDevMode` | `true` observed for `eacActive`; `false` observed for the other two |

## Navigation Fields

Shared structures observed in the `/navigation` GET responses (LMU 1.5.0.2).

| Field / structure | Type | Description | Observed values / notes |
| :--- | :--- | :--- | :--- |
| `referrer` | `string` | Navigation referrer returned by `getReferrer` | Empty string observed |
| `selectedCar` / `trackInfo` | `object` | Vehicle and track metadata returned by `GetLoadingScreen` | Identifiers, signatures, and paths redacted in examples |
| `loadingStatus` | `object` | Loading state returned by `state` | Contains `loading`, `loadingData`, `percentage`, and `track` |
| `loadingStatus.loading` | `boolean` | Whether LMU reports a loading operation | `true` during the observed replay load; `false` at the menu and in the ready state |
| `loadingStatus.loadingData` | `string` | JSON-encoded loading data | A string containing `selectedCar` and `trackInfo`, not a nested object |
| `loadingStatus.percentage` | `number` | Loading progress or sentinel value | `-1.0` when not loading; values from approximately `0.17` to `1.0` observed during one replay load |
| `state` | `object` | Navigation and game-state metadata | Includes phase, session, state, mode, build, and user fields |

## Garage Fields

Shared structures observed in the `/rest/garage` GET responses (LMU 1.5.0.2).

| Field / structure | Type | Description | Observed values / notes |
| :--- | :--- | :--- | :--- |
| Pit-menu entry | `object` | Pit menu item | Contains `PMC Value`, `currentSetting`, `default`, `name`, and `settings`; setting text is in `settings[].text` |
| Setup entry | `object` | Garage setup metadata | Contains `created`, `modified`, `name`, `numDiffUpgrades`, and `sameVehicleClass`; names anonymized in examples |
| `VM_*` entry | `object` | Vehicle setup parameter | 173 top-level entries observed in `getPlayerGarageData`; nested setup data sanitized in examples |
| Vehicle-condition fields | `object` | Fuel and condition data | `brakeCondition`, `suspensionDamage`, and `tireCondition` are four-element arrays; `fuel`, `fuelCapacity`, and `vehicleDamage` are numbers |
| Tire-info fields | `object` | Per-wheel tire data | `frontLeft`, `frontRight`, `rearLeft`, and `rearRight` are objects; `unitSystem` is a string |
| UI-screen response | `object` | Screen-specific garage metadata | Top-level sections include weather, fuel, race position/progress, team, wearables, and wheel data; identifying nested values are redacted |
| Garage summary fields | `object` | Active setup and track summary | Setup names, raw setup data, paths, and comparison identifiers are redacted in examples |
