# `GET /rest/garage/setup/notes/(.*)`

Attempts to return notes for a setup; the tested path values were not available.

---

## `GET /rest/garage/setup/notes/(.*)`

Attempts to return notes for a setup; the tested path values were not available.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session (car stationary at the stand; tested state; other states not tested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `setup` | path | `string` | Not specified | Setup identifier captured by `(.*)`; accepted format unresolved |

### Response (`404 Not Found`)

Observed response:

```text
Empty body (Content-Length: 0)
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | No response fields were returned | Empty body |

### Notes & Edge Cases

- The Swagger path parameter `setup` is a string, but its accepted format was not established.
- Requests using the active setup name, the first listed setup name, and the first listed name with a `.setup` suffix all returned `404 Not Found` with empty bodies.
- No valid notes payload was observed; the path format remains unresolved.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
