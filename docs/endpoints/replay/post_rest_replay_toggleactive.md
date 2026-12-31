# `POST /rest/replay/toggleactive`

Toggles replay mode on or off.

---

## `POST /rest/replay/toggleactive`

Switches between live/monitor view and replay mode.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Replay
 - **Source:** [NeoPedal](https://github.com/Keenny38/NeoPedal) (`tests/test_bug_audit_2026_11_01.py`), see [Sources & Acknowledgments](../../sources.md)
 
 ### Request Headers

 | Header | Description |
 | :--- | :--- |
 | Accept | Must be set to `application/json`.
 
 **Body**: The request body must be empty.

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

The endpoint does not return a payload.  It merely toggles the replay
state:
* If the game was playing a replay, the call pauses it.
* If the game was paused, the call resumes playback from the timestamp at the beginning of the replay or to the live session.

* When replay is resumed, playback starts from the **beginning** of the replay (not from the paused position).
* The camera switches to the *cycle all* view. The focus remains on the same vehicle as before the toggle.
* Audio may freeze when toggling from active to inactive state.

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- Used by NeoPedal's replay controls.
