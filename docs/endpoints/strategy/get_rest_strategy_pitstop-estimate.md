# `GET /rest/strategy/pitstop-estimate`

Returns estimated pitstop duration breakdown for the player's vehicle.

---

## `GET /rest/strategy/pitstop-estimate`

Returns estimated total pitstop time and damage repair time.

- **Verified on LMU version:** `TBD`
- **Game state required:** In Session (active vehicle)
- **Source:** [TinyPedal](https://github.com/TinyPedal/TinyPedal) (`tinypedal/adapter/lmu_restapi.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; fields below are those observed in TinyPedal.)*

```json
{
  "total": 0.0,
  "damage": 0.0
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `total` | `number` | Estimated total pitstop duration | Seconds (`float`) |
| `damage` | `number` | Estimated damage repair duration | Seconds (`float`) |

### Notes & Edge Cases

- Polled only when the player is in an active session (`active_only=True` in TinyPedal).
