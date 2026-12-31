# `PUT /rest/watch/focus/{slotid}`

Moves the replay camera focus to a given car slot.

---

## `PUT /rest/watch/focus/{slotid}`

Focuses the camera on the car identified by its slot ID.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Replay / In Session
- **Source:** Direct observation (LMU 1.5.0.2) and [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `postReplayRewatch`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `slotid` | `path` | `integer` | Yes | Car slot ID. This is the only key the focus endpoint takes. Valid slot IDs and their drivers can be read from `GET /rest/watch/standings` (`slotID` ↔ `driverName` / `vehicleName`); the current focus is readable via `GET /rest/watch/focus`. |
| `body` | body | `object` | Yes | An explicit JSON body is required in practice: send `{}` with `Content-Type: application/json`. |

### Response (`200 OK`)

Empty response body (`Content-Length: 0`).

### Error Responses

- **`400 Bad Request`** when the slot is outside a session (per lmu-steward's code comments). By comparison, `Replay / CameraController / setCamera` answers `200` to anything, so `focus` is the one call in the rewatch sequence that LMU can actually refuse.

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Verified on LMU 1.5.0.2:** `PUT /rest/watch/focus/10` with body `{}` returned `200 OK` and moved the camera focus from slot `9` to slot `10` — confirmed by `GET /rest/watch/focus` returning `10` and visually on the game.
- lmu-steward sends the focus **last** in its rewatch sequence (after `toggleactive` and the seek), because neither the toggle — which lands at lap 1 and resets the view — nor the seek should be able to move the camera off the car afterwards.
- Related endpoints: `GET /rest/watch/focus` (current slot), `PUT /rest/watch/focusForward`, `PUT /rest/watch/focusBackward`, and the camera controller endpoints under `/rest/replay/CameraController/`.
