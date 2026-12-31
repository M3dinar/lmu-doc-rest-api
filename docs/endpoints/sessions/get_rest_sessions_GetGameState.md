# `GET /rest/sessions/GetGameState`

Returns current game state and session geometry metadata.

---

## `GET /rest/sessions/GetGameState`

Returns current game state information, including session phase, driving/monitor status, pit state, weather node, and pit lane entry lap distance.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session (returns `503` when not in an active session)
- **Source:** Direct observation (LMU `1.5.0.2`); [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/adapter/lmu_restapi.py`, `neopedal/process/game_info.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

```json
{
  "MultiStintState": "DRIVING",
  "PitEntryDist": 1341.09375,
  "PitState": "NONE",
  "closeestWeatherNode": {
    "Duration": 0,
    "Humidity": 40,
    "RainChance": 0,
    "Sky": 1,
    "StartTime": 0,
    "Temperature": 23,
    "WindDirection": 7,
    "WindSpeed": 12
  },
  "exitGarageState": "None",
  "gamePhase": "GPHASE_FORMATION",
  "haveILoadedAllMyTiresYet": false,
  "inControlOfVehicle": true,
  "inMonitor": false,
  "isReplayActive": false,
  "playerVehicleLoaded": true,
  "raceFinished": false,
  "teamVehicleState": "IN CONTROL",
  "timeOfDay": 37817.54296875
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `MultiStintState` | `string` | Current multi-stint / driving state | Observed: `"DRIVING"`, `"MONITOR_MENU"` |
| `PitEntryDist` | `number` | Lap distance of the pit lane entry | Meters (`float`) |
| `PitState` | `string` | Current pit state of the player | Observed: `"NONE"` |
| `closeestWeatherNode` | `object` | Closest weather node metadata (note the `closeest` spelling in the API) | Object with `Duration`, `Humidity`, `RainChance`, `Sky`, `StartTime`, `Temperature`, `WindDirection`, `WindSpeed` |
| `closeestWeatherNode.Duration` | `integer` | Weather node duration | Minutes (`-1` when unbounded/unset) |
| `closeestWeatherNode.Humidity` | `integer` | Relative humidity | Percentage (`0`–`100`) |
| `closeestWeatherNode.RainChance` | `integer` | Chance of rain | Percentage (`0`–`100`) |
| `closeestWeatherNode.Sky` | `integer` | Sky condition index | Observed: `0`, `2`, `3` |
| `closeestWeatherNode.StartTime` | `integer` | Weather node start time | Minutes (`-1` when unbounded/unset) |
| `closeestWeatherNode.Temperature` | `integer` | Ambient temperature | °C |
| `closeestWeatherNode.WindDirection` | `integer` | Wind direction index | Observed: `0`, `3`, `7` |
| `closeestWeatherNode.WindSpeed` | `integer` | Wind speed | Observed: `5`, `7`, `8` |
| `exitGarageState` | `string` | Garage exit state | Observed: `"None"` |
| `gamePhase` | `string` | Current session game phase | Observed: `"GPHASE_BEFORE"`, `"GPHASE_FORMATION"`, `"GPHASE_GREEN"` |
| `haveILoadedAllMyTiresYet` | `boolean` | Whether all player tires have finished loading | `true` / `false` |
| `inControlOfVehicle` | `boolean` | Whether the player is in control of the vehicle | `true` / `false` |
| `inMonitor` | `boolean` | Whether the player is currently on the monitor/standings screen | `true` / `false` |
| `isReplayActive` | `boolean` | Whether a replay is currently active | `true` / `false` |
| `playerVehicleLoaded` | `boolean` | Whether the player's vehicle is loaded | `true` / `false` |
| `raceFinished` | `boolean` | Whether the race has finished | `true` / `false` |
| `teamVehicleState` | `string` | Current team vehicle control state | Observed: `"IN CONTROL"` |
| `timeOfDay` | `number` | Current in-game time of day | Seconds since midnight (`float`) |

### Notes & Edge Cases

- Polled only during active sessions (`active_only=True` in NeoPedal).
- When called outside an active session (e.g., on the main menu), the endpoint returns `503 Service Unavailable`:
  ```json
  {
    "status": "unavailable",
    "reason": "Game is not in an active session",
    "gameState": "Setup"
  }
  ```

- Also observed during a solo AI race with AI participants; the payload above is that live snapshot.

Shared session fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
