# `GET /rest/sessions/weather`

Returns weather forecast data for Practice, Qualify, and Race sessions.

---

## `GET /rest/sessions/weather`

Returns the weather forecast blocks keyed by session type.

- **Verified on LMU version:** `TBD`
- **Game state required:** Any
- **Source:** [TinyPedal](https://github.com/TinyPedal/TinyPedal) (`tinypedal/adapter/lmu_restapi.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; top-level keys below are those observed in TinyPedal.)*

```json
{
  "PRACTICE": {
    "START": {
      "WNV_SKY": { "currentValue": 0 },
      "WNV_TEMPERATURE": { "currentValue": 20.0 },
      "WNV_RAIN_CHANCE": { "currentValue": 0.0 }
    },
    "NODE_25": {},
    "NODE_50": {},
    "NODE_75": {},
    "FINISH": {}
  },
  "QUALIFY": {},
  "RACE": {}
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `<SESSION>` | `object` | Weather forecast for `PRACTICE`, `QUALIFY`, or `RACE` | Contains `START`, `NODE_25`, `NODE_50`, `NODE_75`, `FINISH` |
| `<SESSION>.<NODE>.WNV_SKY.currentValue` | `integer` | Sky condition code at forecast node | `int` |
| `<SESSION>.<NODE>.WNV_TEMPERATURE.currentValue` | `number` | Ambient temperature at forecast node | `float` |
| `<SESSION>.<NODE>.WNV_RAIN_CHANCE.currentValue` | `number` | Rain probability at forecast node | `0`–`100` (%) |

### Notes & Edge Cases

- Available even outside an active driving session (`active_only=False` in TinyPedal).
