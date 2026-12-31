# `GET /rest/hud`

Returns the visibility state of the HUD components.

---

## `GET /rest/hud`

Returns a JSON object with one boolean per HUD component, indicating whether it is currently visible.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** `TBD` (observed while watching a replay)
- **Source:** Direct observation (LMU 1.5.0.2), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

```json
{"chat":false,"mfd":true,"speedo":true,"timing":true,"trackMap":true}
```

Observed on LMU 1.5.0.2. Note: the response is served with **`Content-Type: text/plain`**, not `application/json`, although the body is JSON.

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `chat` | `boolean` | Chat visibility | observed `false` |
| `mfd` | `boolean` | Multi-function display visibility | observed `true` |
| `speedo` | `boolean` | Speedometer visibility | observed `true` |
| `timing` | `boolean` | Timing/standings visibility | observed `true` |
| `trackMap` | `boolean` | Track map visibility | observed `true` |

### Notes & Edge Cases

- The field names match the components accepted by `POST /rest/hud/toggle/{component}`: `speedo` and `trackMap` are both listed here and accepted by the toggle endpoint, while `hud`, `replayUI`, and `all` are rejected by the toggle endpoint and do not appear in this payload.
- **Correlation with the toggle endpoint verified on LMU 1.5.0.2:** after `POST /rest/hud/toggle/speedo`, this payload showed `speedo:false`; after a second toggle call, it showed `speedo:true` — other fields unchanged. This endpoint can be used to read toggle states programmatically instead of relying on visual confirmation.
- `chat`, `mfd`, and `timing` have not been exercised with the toggle endpoint.

- Shared field definitions, enum values, units, sentinels, and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
