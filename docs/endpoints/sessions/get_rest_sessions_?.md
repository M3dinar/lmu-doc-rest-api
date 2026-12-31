# `GET /rest/sessions/?`

Returns session configuration settings for the current event.

---

## `GET /rest/sessions/?`

Returns session settings such as race time scale and private qualifying status.

- **Verified on LMU version:** `TBD`
- **Game state required:** Any
- **Source:** [TinyPedal](https://github.com/TinyPedal/TinyPedal) (`tinypedal/adapter/lmu_restapi.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; fields below are those observed in TinyPedal.)*

```json
{
  "SESSSET_race_timescale": {
    "currentValue": 1
  },
  "SESSSET_private_qual": {
    "currentValue": 0
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `SESSSET_race_timescale.currentValue` | `integer` | Race time scale multiplier | `int` (default `1` in TinyPedal) |
| `SESSSET_private_qual.currentValue` | `integer` | Private qualifying setting | `int` (default `0` in TinyPedal) |

### Notes & Edge Cases

- Available even outside an active driving session (`active_only=False` in TinyPedal).
- Called as `/rest/sessions` in TinyPedal.
