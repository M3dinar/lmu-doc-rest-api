# `GET /rest/garage/isRefreshInProgress`

Returns whether a garage setup refresh is in progress.

---

## `GET /rest/garage/isRefreshInProgress`

Returns whether a garage setup refresh is in progress.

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
false
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Response body | `boolean` | Bare JSON refresh-state flag | Observed `false` |

### Notes & Edge Cases

- Only `false` was observed; `true` was not observed.
- The response is a bare JSON boolean served as `Content-Type: text/plain`.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
