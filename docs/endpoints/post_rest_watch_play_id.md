# `POST /rest/watch/play/{id}`

Loads and plays a stored replay by its identifier.

---

## `POST /rest/watch/play/{id}`

Loads the specified replay into the game.

- **Verified on LMU version:** `TBD`
- **Game state required:** Any
- **Source:** [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/renderer/hooks/useReplayGating.ts`, `src/main/api/lmu-api.live.test.ts`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `path` | `integer` / `string` | Yes | Replay ID from `GET /rest/watch/replays` |

### Response (`200 OK`)

*(Empty or status response; no payload fields documented.)*

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Side effect:** Calling this endpoint makes LMU load the replay over whatever session is currently running, ending any active mid-race session.
