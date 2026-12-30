# `GET /rest/replay/isActive`

Returns whether the game is currently in replay mode.

---

## `GET /rest/replay/isActive`

Returns a boolean indicating if replay playback is active.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any
- **Source:** Live LMU REST API & [NeoPedal](https://github.com/Keenny38/NeoPedal) (`tests/test_replay_map_motion.py`, `tests/test_perf_director.py`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

```json
false
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| *(root)* | `boolean` | Whether replay mode is currently active | `true` / `false` |

### Notes & Edge Cases

- Returns `false` during live sessions.
