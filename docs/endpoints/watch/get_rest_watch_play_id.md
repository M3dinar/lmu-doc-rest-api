# `GET /rest/watch/play/{id}`

Returns a status/result code for playing the replay identified by `id`.

---

## `GET /rest/watch/play/{id}`

Queries or triggers playback for a given replay `id` (from `GET /rest/watch/replays`) and returns an integer response.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any
- **Source:** Live LMU REST API

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `path` | `integer` | Yes | Replay identifier from `GET /rest/watch/replays` |

### Response (`200 OK`)

```json
7
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| *(root)* | `integer` | Integer status/result code returned by the endpoint | Observed: `7` |

### Notes & Edge Cases

- Calling `GET /rest/watch/play/0` returns `Content-Type: application/json` with a bare integer (`7`). In a direct replay-load test, this response was followed by an asynchronous loading sequence; it did not mean that loading had finished.
- The exact meaning of the integer value has not been determined yet. Clients should poll the navigation, replay-active, and session-information endpoints with retries and a timeout rather than treating HTTP `200` as proof of readiness.
- See [Edge cases](../../reference/edge-cases.md) for the observed sequence.
