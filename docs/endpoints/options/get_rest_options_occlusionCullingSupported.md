# `GET /rest/options/occlusionCullingSupported`

Returns whether occlusion culling is supported.

---

## `GET /rest/options/occlusionCullingSupported`

Returns whether occlusion culling is supported.

- **Verified on LMU version:** `1.5.x (exact patch not exposed)`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "occlusionCullingSupported": true
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `occlusionCullingSupported` | `boolean` | Occlusion-culling support flag | Observed `true` |

### Notes & Edge Cases

- Only `true` was observed in this test; `false` was not observed.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared option structures and value types: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
