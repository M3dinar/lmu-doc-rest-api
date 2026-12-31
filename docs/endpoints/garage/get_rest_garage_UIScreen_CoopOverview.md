# `GET /rest/garage/UIScreen/CoopOverview`

Attempts to return coop overview data; the tested request was not available.

---

## `GET /rest/garage/UIScreen/CoopOverview`

Attempts to return coop overview data; the tested request was not available.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session (car stationary at the stand; tested state; other states not tested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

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

- The observed response was `404 Not Found` with an empty body and no content type.
- The game was in a solo race with the car stationary at the stand; behavior in coop or other UI states was not established.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
