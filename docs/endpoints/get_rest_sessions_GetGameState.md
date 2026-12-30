# `GET /rest/sessions/GetGameState`

Returns current game state and session geometry metadata.

---

## `GET /rest/sessions/GetGameState`

Returns game state information, including the pit lane entry lap distance.

- **Verified on LMU version:** `TBD`
- **Game state required:** In Session
- **Source:** [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/adapter/lmu_restapi.py`, `neopedal/process/game_info.py`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; fields below are those observed in NeoPedal.)*

```json
{
  "PitEntryDist": 0.0
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `PitEntryDist` | `number` | Lap distance of the pit lane entry | Meters (`float`) |

### Notes & Edge Cases

- Polled only during active sessions (`active_only=True` in NeoPedal).
