# `GET /rest/multiplayer/teams`

Returns multiplayer team and driver metadata for an online server session.

---

## `GET /rest/multiplayer/teams`

Returns a dictionary of drivers on an online server, including their nationality and team name.

- **Verified on LMU version:** `TBD`
- **Game state required:** Online / Multiplayer Session
- **Source:** [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/driver_nations.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; structure and fields below are those observed in NeoPedal.)*

```json
{
  "Driver Name": {
    "nationality": "FRA",
    "teamName": "Example Team"
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `<driverName>.nationality` | `string` | Driver nationality code/name as reported by the server | e.g. `"FRA"` |
| `<driverName>.teamName` | `string` | Team name | `string` |

### Notes & Edge Cases

- Used by NeoPedal to resolve driver nationalities on online servers.
