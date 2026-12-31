# `GET /rest/garage/showOnlyRelevantSetups`

Returns whether only relevant setups are shown.

---

## `GET /rest/garage/showOnlyRelevantSetups`

Returns whether only relevant setups are shown.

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
true
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Response body | `boolean` | Bare JSON relevance-filter flag | Observed `true` |

### Notes & Edge Cases

- Only `true` was observed; `false` was not observed.
- The Swagger specification lists both GET and POST for this route; only GET was tested here.
- The response is a bare JSON boolean served as `Content-Type: text/plain`.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
