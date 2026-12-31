# `GET /rest/race/car`

Returns vehicle/car metadata for the race.

---

## `GET /rest/race/car`

Referenced by TinyPedal's vehicle brand editor to retrieve car information.

- **Verified on LMU version:** `TBD`
- **Game state required:** `TBD`
- **Source:** [TinyPedal](https://github.com/TinyPedal/TinyPedal) (`tinypedal/ui/vehicle_brand_editor.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; array structure and fields below are those observed in TinyPedal's `parse_brand_data`.)*

```json
[
  {
    "name": "Example Car Name",
    "manufacturer": "Example Manufacturer"
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `[].name` | `string` | Vehicle name | — |
| `[].manufacturer` | `string` | Vehicle manufacturer / brand | — |

### Notes & Edge Cases

- Referenced in TinyPedal at `tinypedal/ui/vehicle_brand_editor.py`.
