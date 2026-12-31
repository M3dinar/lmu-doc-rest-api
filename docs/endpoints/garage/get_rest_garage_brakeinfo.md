# `GET /rest/garage/brakeinfo`

Returns brake information as an array of numeric values.

---

## `GET /rest/garage/brakeinfo`

Returns brake information as an array of numeric values.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session (car stationary at the stand; tested state; other states not tested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
[
  0.03400000184774399,
  0.03400000184774399,
  0.03200000151991844,
  0.03200000151991844
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Array entries | `number` | Brake-related numeric values | Four values observed; units not specified by the response |

### Notes & Edge Cases

- The response is a bare JSON array rather than an object.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
