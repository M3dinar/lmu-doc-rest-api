# `GET /navigation/getReferrer`

Returns the current navigation referrer value.

---

## `GET /navigation/getReferrer`

Returns the current navigation referrer value.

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
  "referrer": ""
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `referrer` | `string` | Navigation referrer | Observed as an empty string |

### Notes & Edge Cases

- Only an empty referrer was observed; non-empty behavior was not established.
- The response is a JSON object served as `Content-Type: text/plain`.

Shared navigation fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
