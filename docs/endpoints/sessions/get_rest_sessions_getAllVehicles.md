# `GET /rest/sessions/getAllVehicles`

Returns the list of available vehicles.

---

## `GET /rest/sessions/getAllVehicles`

Returns the list of available vehicles.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any (tested during solo AI race; inactive behavior not retested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification; [NeoPedal](https://github.com/Keenny38/NeoPedal), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response excerpt (`Content-Type: text/plain`; identifiers and paths redacted):

```json
[
  {
    "classes": [
      "Corvette_Z06_LMGT3R",
      "GT3",
      "WEC2026"
    ],
    "classesOverride": "",
    "engine": "LT6.R 5.5L 90 degree V8",
    "isOwned": true,
    "liveryName": "Le Mans",
    "manufacturer": "Corvette",
    "number": "13",
    "primaryVehFile": true,
    "teamFounded": "1995",
    "teamHeadquarters": "Worcestershire",
    "desc": "Vehicle Name",
    "fullPathTree": "<redacted>",
    "fullTeam": "Team Name",
    "team": "Team Name",
    "vehicle": "Vehicle Name",
    "drivers": [
      {
        "name": "Driver Name",
        "nationality": "GB",
        "skill": "Gold"
      }
    ]
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| Array entry | `object` | Vehicle metadata | 597 entries observed in the full response |
| `vehicle` | `string` | Vehicle display name | Observed on entries; this is the display field, not `name` |
| `classes` / `manufacturer` / `fullTeam` | `array` / `string` / `string` | Vehicle classification and team metadata | Observed values vary by vehicle |
| `drivers` | `array` | Driver metadata | Names anonymized in the example |
| `id`, `sig`, `vehFile`, `premID` | `string` / `number` | Persistent identifiers and file metadata | Present in the full response; redacted or omitted in the example |

### Notes & Edge Cases

- The example is an excerpt of 597 observed entries from a 619,944-byte response.
- Driver names, persistent identifiers, signatures, and file paths were redacted or omitted for anonymization.
- NeoPedal also uses this route for vehicle metadata; the example above is from direct observation.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared session fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
