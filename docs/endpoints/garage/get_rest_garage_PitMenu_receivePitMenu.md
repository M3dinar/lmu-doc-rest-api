# `GET /rest/garage/PitMenu/receivePitMenu`

Returns the current pit menu configuration for the player's vehicle.

---

## `GET /rest/garage/PitMenu/receivePitMenu`

Returns pitstop menu settings, used by TinyPedal to determine absolute fuel/energy refilling.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session (car stationary at the stand; tested state; other states not tested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification; [TinyPedal](https://github.com/TinyPedal/TinyPedal), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response excerpt (`Content-Type: text/plain`; sanitized):

```json
[
  {
    "PMC Value": 2,
    "currentSetting": 0,
    "default": 0,
    "name": "DAMAGE:",
    "settings": [
      {
        "text": "N/A"
      }
    ]
  },
  {
    "PMC Value": 5,
    "currentSetting": 0,
    "default": 0,
    "name": "DRIVER:",
    "settings": [
      {
        "text": "Driver Name"
      }
    ]
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `[].name` | `string` | Pit menu item label | e.g. `"VIRTUAL ENERGY:"`, `"FUEL:"` |
| `[].currentSetting` | `integer` / `number` | Current setting value (for Virtual Energy, percent) or index into `settings` (for Fuel) | `0`–`100` (Virtual Energy) or array index |
| `[].settings[].text` | `string` | Human-readable option text (e.g. fuel volume in `L` or `gal`) | e.g. `"50.0 L"` |

### Notes & Edge Cases

- Polled only when the player is in an active session (`active_only=True` in TinyPedal).

- Direct observation during the stationary-race test returned 18 pit-menu entries; the example contains the first three.
- Driver names appearing in pit-menu setting text were replaced with `Driver Name` for anonymization.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
