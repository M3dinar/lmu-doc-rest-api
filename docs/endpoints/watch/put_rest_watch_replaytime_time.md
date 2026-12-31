# `PUT /rest/watch/replaytime/{time}`

Seeks the replay playback to a given time in seconds.

---

## `PUT /rest/watch/replaytime/{time}`

Sets the replay time to a specific position, provided in seconds in the path.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Replay (see edge cases — inert outside replay mode)
- **Source:** Direct observation (LMU 1.5.0.2) and [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `putReplayTime`, `postReplayRewatch`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `time` | `path` | `number` | Yes | Time position in seconds (e.g. `1800`). No path formatting constraints observed. |
| `body` | body | `object` | Yes | An explicit JSON body is required in practice: send `{}` with `Content-Type: application/json`. Requests sent **without a body** were refused with `400 Bad Request` (empty response body) or left the request hanging, on LMU 1.5.0.2. |

### Response (`200 OK`)

Empty response body (`Content-Length: 0`). The seek is applied: verified on LMU 1.5.0.2 by seeking to `1800` s during a loaded replay — the picture jumped to that position.

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Inert while replay is not active:** measured by lmu-steward (2026-08-08) — at the live edge the endpoint answers `200` but **does nothing**. A seek sent before entering replay mode (`POST /rest/replay/toggleactive`) silently fails.
- **Empty body warning:** a `PUT` without a body can make the REST server stop responding (observed as a hang, and associated with a game crash on a previous session). Always send an explicit body such as `{}`.
- Seeking alone rewinds the clock but leaves the camera wherever it was; lmu-steward sends `PUT /rest/watch/focus/{slotId}` **after** the seek so the camera ends up on the right car.
- lmu-steward's rewatch sequence is: read `GET /rest/replay/isActive` → toggle if live → seek → focus, in that order.
