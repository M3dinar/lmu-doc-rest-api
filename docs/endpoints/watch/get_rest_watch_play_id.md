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

- Calling `GET /rest/watch/play/0` returns `Content-Type: application/json` with a bare integer (`7`). The exact meaning of the integer value has not been determined yet.
