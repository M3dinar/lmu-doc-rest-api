# `GET /rest/sessions/opponents/all`

Returns opponent identifiers and driver names.

---

## `GET /rest/sessions/opponents/all`

Returns opponent identifiers and driver names.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session (tested during solo AI race with AI participants)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response excerpt (`Content-Type: text/plain`; IDs and names anonymized):

```json
[
  {
    "id": 0,
    "name": "Driver Name"
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Array entry | `object` | Opponent metadata | 597 entries observed in the full response |
| `id` | `integer` | Opponent identifier | Numeric IDs observed; replaced with `0` in the anonymized example |
| `name` | `string` | Driver name | Replaced with `"Driver Name"` in the example |

### Notes & Edge Cases

- The response was byte-identical to `GET /rest/sessions/opponents` in this snapshot; it also contained 597 entries.
- The full response was not included because it contains driver-related data.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared session fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
