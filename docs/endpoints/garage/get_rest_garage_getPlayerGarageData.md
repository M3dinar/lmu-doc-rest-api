# `GET /rest/garage/getPlayerGarageData`

Returns the player's current garage setup data.

---

## `GET /rest/garage/getPlayerGarageData`

Returns the player's vehicle garage setup parameters, including steering lock.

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
  "VM_STEER_LOCK": {
    "stringValue": "0.0"
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `VM_STEER_LOCK.stringValue` | `string` | Steering lock setting as a string | Parsed to `float` via `steerlock_to_number` in TinyPedal |

### Notes & Edge Cases

- Available even outside an active driving session (`active_only=False` in TinyPedal).
- TinyPedal also exports the full car setup structure from this payload via `export_lmu_car_setup`.
