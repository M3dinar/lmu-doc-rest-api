# `GET /rest/sessions/restartStintAvailable`

Returns whether a stint restart action is available.

---

## `GET /rest/sessions/restartStintAvailable`

Returns whether a stint restart action is available.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session (tested during solo AI race with AI participants)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "isRestartStintActionAvailable": false
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `isRestartStintActionAvailable` | `boolean` | Restart-action availability flag | Observed `false` |

### Notes & Edge Cases

- Only `false` was observed during this race snapshot; `true` was not observed.
- The Swagger specification lists both GET and POST for this route; only GET was tested here.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared session fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
