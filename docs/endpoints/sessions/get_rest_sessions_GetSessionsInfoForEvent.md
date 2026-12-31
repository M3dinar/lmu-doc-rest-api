# `GET /rest/sessions/GetSessionsInfoForEvent`

Returns the sessions scheduled for the current event.

---

## `GET /rest/sessions/GetSessionsInfoForEvent`

Returns the sessions scheduled for the current event.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any (tested during solo AI race; inactive behavior not retested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "scheduledSessions": [
    {
      "airTemp": 19,
      "lengthTime": 60,
      "name": "RACE",
      "rainChance": 0
    }
  ]
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `scheduledSessions` | `array` | Scheduled session entries | One entry observed |
| `airTemp` | `number` | Session air temperature value | Observed `19`; unit not specified by the response |
| `lengthTime` | `number` | Session length value | Observed `60`; unit not specified by the response |
| `name` | `string` | Session identifier | Observed `"RACE"` |
| `rainChance` | `number` | Rain chance value | Observed `0`; unit not specified by the response |

### Notes & Edge Cases

- The response contains one scheduled session in this snapshot.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared session fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
