# `POST /rest/watch/play/{id}`

Loads and plays a stored replay by its identifier.

---

## `POST /rest/watch/play/{id}`

Loads the specified replay into the game.

 - **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any
- **Source:** [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/renderer/hooks/useReplayGating.ts`, `src/main/api/lmu-api.live.test.ts`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `path` | `integer` / `string` | Yes | Replay ID from `GET /rest/watch/replays` |

### Response (`400 Bad Request`)

- The server responds with a 400 status code and does not load any replay.
The POST endpoint is therefore not recommended for replay playback. Instead, use the
GET `/rest/watch/play/{id}` endpoint, which successfully queues the replay for playback and returns a 200 status.

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Side effect:** Calling this endpoint makes LMU load the replay over whatever session is currently running, ending any active mid-race session.
