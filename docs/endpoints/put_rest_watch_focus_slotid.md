# `PUT /rest/watch/focus/{slotid}`

Moves the replay camera focus to a given car slot.

---

## `PUT /rest/watch/focus/{slotid}`

Focuses the camera on the car identified by its slot ID.

- **Verified on LMU version:** `TBD`
- **Game state required:** Replay / In Session
- **Source:** [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `postReplayRewatch`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `slotid` | `path` | `integer` | Yes | Car slot ID. This is the only key the focus endpoint takes. No request body. |

### Response (`200 OK`)

No response payload is read by the only known client (lmu-steward): it checks only the status code (`response.ok`).

### Error Responses

- **`400 Bad Request`** when the slot is outside a session (per lmu-steward's code comments). By comparison, `Replay / CameraController / setCamera` answers `200` to anything, so `focus` is the one call in the rewatch sequence that LMU can actually refuse.

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- lmu-steward sends the focus **last** in its rewatch sequence (after `toggleactive` and the seek), because neither the toggle — which lands at lap 1 and resets the view — nor the seek should be able to move the camera off the car afterwards.
- Related endpoints: `PUT /rest/watch/focusForward`, `PUT /rest/watch/focusBackward`, and the camera controller endpoints under `/rest/replay/CameraController/`.
