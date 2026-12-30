# `GET /rest/watch/standings`

Returns live standings and timing data for all vehicles in the session.

---

## `GET /rest/watch/standings`

Returns an array of vehicle standing entries including slot ID, position, driver, car number, class, team name, and lap timing fields.

- **Verified on LMU version:** `TBD`
- **Game state required:** In Session / Replay
- **Source:** [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/car_numbers.py`, `neopedal/team_names.py`, `neopedal/process/game_info.py`, `tests/test_replay_map_motion.py`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; fields below are those observed in NeoPedal.)*

```json
[
  {
    "slotID": 0,
    "position": 1,
    "driverName": "Driver Name",
    "carNumber": "4",
    "carClass": "Hypercar",
    "fullTeamName": "Example Team",
    "lapStartET": 1700.0,
    "timeIntoLap": 40.0,
    "estimatedLapTime": 100.0
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `[].slotID` | `integer` | Vehicle slot identifier | `int` |
| `[].position` | `integer` | Current overall standing position | `int` |
| `[].driverName` | `string` | Current driver name | `string` |
| `[].carNumber` | `string` | Car number assigned by the game/server | e.g. `"4"` |
| `[].carClass` | `string` | Vehicle class | e.g. `"Hypercar"` |
| `[].fullTeamName` | `string` | Team name displayed by the game | `string` |
| `[].lapStartET` | `number` | Elapsed time at lap start | Seconds (`float`) |
| `[].timeIntoLap` | `number` | Current time into the lap | Seconds (`float`) |
| `[].estimatedLapTime` | `number` | Estimated lap time | Seconds (`float`) |

### Notes & Edge Cases

- Online servers assign each car in a split its own `carNumber` regardless of the livery number.
- For online custom liveries, `fullTeamName` reflects the team name chosen by the players.
