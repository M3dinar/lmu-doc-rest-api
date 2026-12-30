# `POST /rest/replay/toggleactive`

Toggles replay mode on or off.

---

## `POST /rest/replay/toggleactive`

Switches between live/monitor view and replay mode.

- **Verified on LMU version:** `TBD`
- **Game state required:** In Session / Replay
- **Source:** [NeoPedal](https://github.com/Keenny38/NeoPedal) (`tests/test_bug_audit_2026_11_01.py`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Empty or status response; no payload fields documented.)*

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- Used by NeoPedal's replay controls.
