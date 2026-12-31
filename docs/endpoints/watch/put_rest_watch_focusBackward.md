# `PUT /rest/watch/focusBackward`

Moves the camera focus to the previous car.

---

## `PUT /rest/watch/focusBackward`

Moves the camera focus to another car in the opposite direction of `focusForward`. No path parameters.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session / Replay
- **Source:** Direct observation (LMU 1.5.0.2), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `body` | body | `object` | Yes | An explicit JSON body is required in practice: send `{}` with `Content-Type: application/json`. |

### Response (`200 OK`)

Empty response body (`Content-Length: 0`).

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Verified on LMU 1.5.0.2:** each call returned `200 OK` and changed the focused slot, read back via `GET /rest/watch/focus`. Observed: `1 → 10` (back after a forward step) and `15 → 40`.
- `focusBackward` is **not** a strict inverse of `focusForward` in all cases: after the forward sequence `10 → 1 → 40 → 22 → 15`, a backward call from `15` went to `40`, not `22`. The navigation order is undetermined and may be influenced by the game's automatic camera cycling.
- Use `PUT /rest/watch/focus/{slotid}` for deterministic focus control.
