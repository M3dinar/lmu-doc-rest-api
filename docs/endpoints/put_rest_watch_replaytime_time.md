# `PUT /rest/watch/replaytime/{time}`

Seeks the replay playback to a given time in seconds.

---

## `PUT /rest/watch/replaytime/{time}`

Sets the replay time to a specific position, provided in seconds in the path.

- **Verified on LMU version:** `TBD`
- **Game state required:** Replay (see edge cases — inert outside replay mode)
- **Source:** [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `putReplayTime`, `postReplayRewatch`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `time` | `path` | `number` | Yes | Time position in seconds. lmu-steward sends it as a string in the path (e.g. `/rest/watch/replaytime/3800`). No request body. |

### Response (`200 OK`)

No response payload is read by the only known client (lmu-steward): it checks only the status code (`response.ok`).

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Inert while replay is not active:** measured by lmu-steward (2026-08-08) — at the live edge the endpoint answers `200` but **does nothing**. A seek sent before entering replay mode (`POST /rest/replay/toggleactive`) silently fails.
- Seeking alone rewinds the clock but leaves the camera wherever it was; lmu-steward sends `PUT /rest/watch/focus/{slotId}` **after** the seek so the camera ends up on the right car.
- lmu-steward's rewatch sequence is: read `GET /rest/replay/isActive` → toggle if live → seek → focus, in that order.
- **Empty body warning (observed on LMU 1.5.0.2):** requests sent **without a body** were refused with `400 Bad Request` (empty response body), and one request hung without any response. An explicit body (e.g. `{}` with `Content-Type: application/json`) is recommended — this was not yet verified for this endpoint.
