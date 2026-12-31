# `GET /rest/watch/focus`

Returns the slot ID of the vehicle currently focused by the camera.

---

## `GET /rest/watch/focus`

Returns the integer slot ID of the focused vehicle, or `-1` when outside a session (e.g. in menus).

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any
- **Source:** Live LMU REST API & [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/ui/quick/game_camera.py`, `neopedal/ui/quick/replays_common.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

```json
0
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| *(root)* | `integer` | Slot ID of the car on camera | `>= 0` in session; `-1` outside a session (or `400` with `-1` body) |

### Notes & Edge Cases

- Answers even outside an active session (`-1`), making it useful as a lightweight check that the game is running.

- Shared field definitions, enum values, units, sentinels, and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
