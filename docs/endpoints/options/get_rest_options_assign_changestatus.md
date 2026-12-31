# `GET /rest/options/assign/changestatus`

Returns the status of the current option-assignment operation.

---

## `GET /rest/options/assign/changestatus`

Returns the status of the current option-assignment operation.

- **Verified on LMU version:** `1.5.x (exact patch not exposed)`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "Info": null,
  "Status": 0
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `Info` | `null` | Additional information, if any | Observed as `null` |
| `Status` | `integer` | Assignment status code | Observed `0`; meaning not established |

### Notes & Edge Cases

- The meaning of `Status: 0` was not established from this response alone.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared option structures and value types: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
