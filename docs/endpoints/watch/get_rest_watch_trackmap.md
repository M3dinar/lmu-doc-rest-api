# `GET /rest/watch/trackmap`

Returns the track map geometry for the current session's circuit.

---

## `GET /rest/watch/trackmap`

Returns the circuit track map data as an array of geometry points.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session / Replay
- **Source:** Direct observation (LMU 1.5.0.2) and [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/userfile/track_map_official.py`, `tests/test_audit_i_results.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Array of geometry points. Observed on LMU 1.5.0.2 (Imola): **1417 points**, about 112 KB. Example — first points of the observed payload:

```json
[
  { "type": 0, "x": -52.94948196411133, "y": 0.6346314549446106, "z": 15.83371639251709 },
  { "type": 0, "x": -57.797760009765625, "y": 0.6640090346336365, "z": 16.311155319213867 }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| *(root)* | `array` | Track geometry points | 1417 points observed |
| `[].type` | `integer` | Point type identifier | observed values from `0` to `39` and `106` to `149`; meaning not determined |
| `[].x` / `[].y` / `[].z` | `number` | Point coordinates | meters (`float`) |

### Notes & Edge Cases

- The **x-z projection** of the points (y axis is altitude) reproduces the circuit outline as displayed in the in-game track map — shape and orientation verified against Imola on LMU 1.5.0.2.
- NeoPedal reports that this endpoint returns `null` outside a session/replay; that case was not re-observed on LMU 1.5.0.2.
- The `type` values do not form a small enum in the observed payload — many distinct values were present; their meaning is undetermined.
