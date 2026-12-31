# `GET /rest/profile/firstRun`

Returns whether the game is in its first-run state.

---

## `GET /rest/profile/firstRun`

Returns whether the game is in its first-run state.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
false
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Response body | `boolean` | Bare JSON boolean rather than an object | Observed `false` |

### Notes & Edge Cases

- Only `false` was observed; `true` was not observed.
- The response is a bare JSON boolean served as `Content-Type: text/plain`.

Shared profile fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
