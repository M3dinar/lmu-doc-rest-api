# `GET /rest/options/resetVRView`

Attempts to reset the VR view; the tested request was rejected.

---

## `GET /rest/options/resetVRView`

Attempts to reset the VR view; the tested request was rejected.

- **Verified on LMU version:** `1.5.x (exact patch not exposed)`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`400 Bad Request`)

Observed response:

```text
Empty body (Content-Length: 0)
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | No response fields were returned | Empty body |

### Notes & Edge Cases

- The Swagger specification lists a `200` response, but the observed request returned `400 Bad Request`.
- The game was in `Setup` when tested; behavior in other game states was not established.
- No response body or content type was returned.

Shared option structures and value types: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
