# `GET /rest/watch/trackmap`

Returns the track map geometry for the current session's circuit.

---

## `GET /rest/watch/trackmap`

Returns the circuit track map data for the active session, or `null` when outside a session.

- **Verified on LMU version:** `TBD`
- **Game state required:** In Session / Replay
- **Source:** [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/userfile/track_map_official.py`, `tests/test_audit_i_results.py`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; returns `null` outside sessions.)*

```json
null
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | Track map geometry for the current session | `null` outside sessions |

### Notes & Edge Cases

- Returns `null` when not in a session or replay.
