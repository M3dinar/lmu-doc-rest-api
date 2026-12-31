# `GET /rest/garage/PitMenu/receivePitMenu`

Returns the current pit menu configuration for the player's vehicle.

---

## `GET /rest/garage/PitMenu/receivePitMenu`

Returns pitstop menu settings, used by TinyPedal to determine absolute fuel/energy refilling.

- **Verified on LMU version:** `TBD`
- **Game state required:** In Session (active vehicle)
- **Source:** [TinyPedal](https://github.com/TinyPedal/TinyPedal) (`tinypedal/adapter/lmu_restapi.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; array structure and fields below are those observed in TinyPedal's `absolute_refilling`.)*

```json
[
  {
    "name": "VIRTUAL ENERGY:",
    "currentSetting": 100
  },
  {
    "name": "FUEL:",
    "currentSetting": 0,
    "settings": [
      {
        "text": "50.0 L"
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
