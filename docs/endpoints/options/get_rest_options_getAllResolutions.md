# `GET /rest/options/getAllResolutions`

Returns the display resolutions and refresh-rate values exposed by the game.

---

## `GET /rest/options/getAllResolutions`

Returns the display resolutions and refresh-rate values exposed by the game.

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
[
  {
    "Height": 720,
    "RefreshRate": [
      50,
      60
    ],
    "Width": 1280
  },
  {
    "Height": 768,
    "RefreshRate": [
      60,
      75
    ],
    "Width": 1366
  },
  {
    "Height": 900,
    "RefreshRate": [
      60,
      75
    ],
    "Width": 1440
  },
  {
    "Height": 900,
    "RefreshRate": [
      60
    ],
    "Width": 1600
  },
  {
    "Height": 1050,
    "RefreshRate": [
      60
    ],
    "Width": 1680
  },
  {
    "Height": 990,
    "RefreshRate": [
      50,
      60
    ],
    "Width": 1760
  },
  {
    "Height": 1080,
    "RefreshRate": [
      50,
      60
    ],
    "Width": 1920
  },
  {
    "Height": 1200,
    "RefreshRate": [
      60
    ],
    "Width": 1920
  },
  {
    "Height": 1440,
    "RefreshRate": [
      24,
      25,
      30,
      50,
      60
    ],
    "Width": 2560
  },
  {
    "Height": 1728,
    "RefreshRate": [
      24,
      25,
      30,
      50,
      60
    ],
    "Width": 3072
  },
  {
    "Height": 1800,
    "RefreshRate": [
      24,
      25,
      30,
      50,
      60
    ],
    "Width": 3200
  },
  {
    "Height": 2160,
    "RefreshRate": [
      24,
      25,
      30,
      50,
      60
    ],
    "Width": 3840
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Array entry | `object` | A resolution entry | 12 entries observed |
| `Width` / `Height` | `integer` | Resolution dimensions | Observed values from `1280` × `720` through `3840` × `2160` |
| `RefreshRate` | `integer[]` | Refresh-rate values associated with the resolution | Observed values `24`, `25`, `30`, `50`, `60`, and `75` |

### Notes & Edge Cases

- The response is a JSON array rather than an object.
- Refresh-rate units were not specified in the response; the values are reported as observed.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared option structures and value types: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
