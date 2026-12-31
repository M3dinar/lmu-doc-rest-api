# `GET /rest/watch/standings`

Returns live standings and timing data for all vehicles in the session.

---

## `GET /rest/watch/standings`

Returns an array of vehicle standing entries including slot ID, position, driver, car number, class, team name, and lap timing fields.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session / Replay
- **Source:** Direct observation (LMU 1.5.0.2) and [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/car_numbers.py`, `neopedal/team_names.py`, `neopedal/process/game_info.py`, `tests/test_replay_map_motion.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Array of entries, one per vehicle. Observed on LMU 1.5.0.2: **44 entries** (Imola RACE replay), each with **61 fields**. Example — first entry of the observed payload:

```json
[
  {
    "attackMode": { "remainingCount": 0, "timeRemaining": 0, "totalCount": 0 },
    "bestLapSectorTime1": -1.0,
    "bestLapSectorTime2": -1.0,
    "bestLapTime": -1.0,
    "bestSectorTime1": -1.0,
    "bestSectorTime2": -1.0,
    "carAcceleration": { "velocity": 0.0, "x": 0.0, "y": 0.0, "z": 0.0 },
    "carClass": "GT3",
    "carId": "83b985d29e3a6dfaeab19e8f78cac5810c050b8e",
    "carNumber": "1",
    "carPosition": { "type": -1, "x": 112.09793853759766, "y": 29.938087463378906, "z": -365.62652587890625 },
    "carVelocity": { "velocity": 0.0, "x": 0.0, "y": 0.0, "z": 0.0 },
    "countLapFlag": "COUNT_NEITHER",
    "currentSectorTime1": -1.0,
    "currentSectorTime2": -1.0,
    "driverName": "Driver Name",
    "drsActive": false,
    "estimatedLapTime": 93.1059799194336,
    "finishStatus": "FSTAT_NONE",
    "flag": "GREEN",
    "focus": false,
    "fuelFraction": 0.6901960968971252,
    "fullTeamName": "No PaceRacing",
    "gamePhase": "FORMATION",
    "hasFocus": false,
    "headlights": false,
    "inControl": 3,
    "inGarageStall": false,
    "lapDistance": -0.2958984375,
    "lapStartET": 0.0,
    "lapsBehindClassLeader": 0,
    "lapsBehindLeader": 0,
    "lapsBehindNext": 0,
    "lapsCompleted": 0,
    "lastLapTime": 0.0,
    "lastSectorTime1": 0.0,
    "lastSectorTime2": 0.0,
    "pathLateral": -3.077655792236328,
    "penalties": 0,
    "pitGroup": "Group24",
    "pitLapDistance": 0.0,
    "pitState": "NONE",
    "pitstops": 0,
    "pitting": false,
    "player": false,
    "position": 1,
    "qualification": 36,
    "sector": "SECTOR1",
    "serverScored": true,
    "slotID": 0,
    "timeBehindClassLeader": 1.7152137756347656,
    "timeBehindLeader": 0.0,
    "timeBehindNext": 0.0,
    "timeIntoLap": -30.93582534790039,
    "trackEdge": -6.574999809265137,
    "underYellow": false,
    "upgradePack": "8E731000000000000000000000000000",
    "veFraction": 1.0,
    "vehicleFilename": "397_25_Z06GT3R",
    "vehicleName": "Z06GT3R Custom Team 2025 #397"
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `[].slotID` | `integer` | Vehicle slot identifier — matches `GET /rest/watch/focus` and `PUT /rest/watch/focus/{slotid}` | `0`–`43` observed |
| `[].position` | `integer` | Current overall standing position | `int` |
| `[].driverName` | `string` | Current driver name | `string` |
| `[].vehicleName` | `string` | Full vehicle / livery name | e.g. `"Z06GT3R Custom Team 2025 #397"` |
| `[].vehicleFilename` | `string` | Vehicle file identifier | e.g. `"397_25_Z06GT3R"` |
| `[].carId` | `string` | Car identifier hash | `string` |
| `[].carNumber` | `string` | Car number assigned by the game/server | e.g. `"1"` |
| `[].carClass` | `string` | Vehicle class | e.g. `"GT3"`, `"LMP2_ELMS"` |
| `[].fullTeamName` | `string` | Team name displayed by the game | `string` |
| `[].focus` / `[].hasFocus` | `boolean` | Whether this car is focused on camera | observed `false` |
| `[].player` | `boolean` | Whether this entry is the local player | observed `false` |
| `[].flag` | `string` | Current flag | e.g. `"GREEN"` |
| `[].sector` | `string` | Current sector | e.g. `"SECTOR1"` |
| `[].gamePhase` | `string` | Game phase — **string here**, unlike the numeric `gamePhase` in `sessionInfo` | e.g. `"FORMATION"` |
| `[].pitState` / `[].pitGroup` / `[].pitting` / `[].pitstops` | `string` / `string` / `boolean` / `integer` | Pit state, pit group, pitting flag, pit stop count | e.g. `"NONE"`, `"Group24"` |
| `[].fuelFraction` / `[].veFraction` | `number` | Fuel / vehicle fraction | observed `0.0`–`1.0` |
| `[].lapsCompleted` / `[].lapsBehindLeader` / `[].lapsBehindNext` / `[].lapsBehindClassLeader` | `integer` | Lap counters and gaps in laps | `int` |
| `[].lapStartET` / `[].timeIntoLap` / `[].estimatedLapTime` / `[].lastLapTime` / `[].bestLapTime` | `number` | Lap timing values | seconds (`float`) |
| `[].timeBehindLeader` / `[].timeBehindNext` / `[].timeBehindClassLeader` | `number` | Time gaps to leaders | seconds (`float`) |
| `[].bestLapSectorTime1` / `[].bestLapSectorTime2` / `[].bestSectorTime1` / `[].bestSectorTime2` / `[].currentSectorTime1` / `[].currentSectorTime2` / `[].lastSectorTime1` / `[].lastSectorTime2` | `number` | Sector timing values | seconds (`float`); `-1.0` when unset (observed) |
| `[].lapDistance` / `[].pathLateral` / `[].trackEdge` / `[].pitLapDistance` | `number` | Distance / lateral / edge values | meters |
| `[].qualification` / `[].penalties` / `[].inControl` | `integer` | Qualification position, penalty count, control state | observed `36`, `0`, `3` |
| `[].drsActive` / `[].headlights` / `[].underYellow` / `[].inGarageStall` / `[].serverScored` | `boolean` | Various state flags | observed `false` / `true` |
| `[].countLapFlag` / `[].finishStatus` | `string` | Lap counting and finish status | e.g. `"COUNT_NEITHER"`, `"FSTAT_NONE"` |
| `[].attackMode` | `object` | `{ "remainingCount", "timeRemaining", "totalCount" }` | observed all `0` |
| `[].carPosition` | `object` | `{ "type", "x", "y", "z" }` | position coordinates |
| `[].carVelocity` / `[].carAcceleration` | `object` | `{ "velocity", "x", "y", "z" }` | observed all `0.0` |
| `[].upgradePack` | `string` | Upgrade pack identifier | hex string observed |

### Notes & Edge Cases

- Examples are anonymized: driver/player names are replaced with placeholders and Steam IDs are removed.
- Observed on a 44-vehicle replay (Imola RACE, LMU 1.5.0.2); entries are ordered by standing `position`.
- Unset timing values are reported as `-1.0` (observed on sector/lap fields before the first lap).
- While a replay is being watched, standings keep reporting the **live** session, not the replayed moment (measured by lmu-steward on 2026-08-08).
- Online servers assign each car in a split its own `carNumber` regardless of the livery number.
- For online custom liveries, `fullTeamName` reflects the team name chosen by the players.

- Shared field definitions, enum values, units, sentinels, and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
