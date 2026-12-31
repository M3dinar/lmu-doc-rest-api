# `GET /rest/profile/getAuthSessionTicket`

Returns an authentication session ticket for the active profile.

---

## `GET /rest/profile/getAuthSessionTicket`

Returns an authentication session ticket for the active profile.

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
{
  "authSessionTicket": "<redacted>"
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `authSessionTicket` | `string` | Authentication session ticket | Sensitive value; redacted in the example |

### Notes & Edge Cases

- The observed ticket was a non-empty string; its value was redacted and must not be committed or logged.
- The response is a JSON object served as `Content-Type: text/plain`.

Shared profile fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
