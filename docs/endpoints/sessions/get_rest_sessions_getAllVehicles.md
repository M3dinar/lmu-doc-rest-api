# `GET /rest/sessions/getAllVehicles`

Returns the list of all available vehicles.

---

## `GET /rest/sessions/getAllVehicles`

Returns an array of vehicle entries with name, manufacturer, and file path metadata.

- **Verified on LMU version:** `TBD`
- **Game state required:** Any
- **Source:** [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/process/game_images.py`, `neopedal/ui/vehicle_brand_editor.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; fields below are those observed in NeoPedal.)*

```json
[
  {
    "name": "Example Vehicle Name",
    "manufacturer": "Example Manufacturer",
    "vehFile": "example.veh",
    "fullPathTree": "Class / Team / Vehicle"
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `[].name` | `string` | Vehicle display name | `string` |
| `[].manufacturer` | `string` | Vehicle manufacturer / brand | `string` |
| `[].vehFile` | `string` | Vehicle `.veh` file name | `string` |
| `[].fullPathTree` | `string` | Hierarchical path in vehicle selector | `string` |

### Notes & Edge Cases

- Used by NeoPedal's vehicle brand editor and game image resolver.
