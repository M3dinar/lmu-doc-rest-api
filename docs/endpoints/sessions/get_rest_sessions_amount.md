# `GET /rest/sessions/amount`

Returns session counts by session type.

---

## `GET /rest/sessions/amount`

Returns session counts by session type.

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
  "PRACTICE": 0,
  "QUALIFY": 0,
  "RACE": 1,
  "WARMUP": 0
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `PRACTICE` / `QUALIFY` / `RACE` / `WARMUP` | `integer` | Count for each session type | Observed `0`, `0`, `1`, and `0` respectively |

### Notes & Edge Cases

- Counts are a point-in-time snapshot taken during the solo AI race.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared session fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
