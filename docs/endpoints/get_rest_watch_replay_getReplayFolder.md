# `GET /rest/watch/replay/getReplayFolder`

Returns the configured custom and default replay folder paths.

---

## `GET /rest/watch/replay/getReplayFolder`

Returns a JSON object containing the `custom` and `default` directory paths where Le Mans Ultimate stores replay files.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any
- **Source:** Live LMU REST API

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

```json
{
  "custom": "<LMU_INSTALL_DIR>\\UserData\\Replays\\",
  "default": "<LMU_INSTALL_DIR>\\UserData\\Replays\\"
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `custom` | `string` | Custom replay folder path (can be updated via `PUT /rest/watch/replay/setReplayFolder`) | Windows filesystem path |
| `default` | `string` | Default replay folder path | Windows filesystem path |

### Notes & Edge Cases

- The endpoint returns `Content-Type: text/plain` even though the body is valid JSON.
- Returned paths use escaped backslashes (`\\`) and include a trailing backslash.
