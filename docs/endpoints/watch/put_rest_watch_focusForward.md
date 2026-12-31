# `PUT /rest/watch/focusForward`

Moves the camera focus to the next car.

---

## `PUT /rest/watch/focusForward`

Advances the camera focus to another car. No path parameters.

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

- **Verified on LMU 1.5.0.2:** each call returned `200 OK` and changed the focused slot, read back via `GET /rest/watch/focus`. Observed forward sequence: `10 → 1 → 40 → 22 → 15`.
- The navigation order is **not** slot ID order, nor the standings position order. It could not be determined from the standings fields (all cars were in formation state with identical values), and the game's automatic camera cycling (`TracksideCycle`) may influence the focused car between calls.
- Use `PUT /rest/watch/focus/{slotid}` for deterministic focus control.
