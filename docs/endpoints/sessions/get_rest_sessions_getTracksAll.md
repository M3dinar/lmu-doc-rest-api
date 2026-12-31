# `GET /rest/sessions/getTracksAll`

Returns the list of all available tracks and layouts.

---

## `GET /rest/sessions/getTracksAll`

Returns an array of track/layout entries with scene, venue, and event names.

- **Verified on LMU version:** `1.3` (per NeoPedal test fixture)
- **Game state required:** Any
- **Source:** [NeoPedal](https://github.com/Keenny38/NeoPedal) (`tests/test_track_names.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; fields below are those observed in NeoPedal.)*

```json
[
  {
    "sceneDesc": "LEMANSWEC",
    "properTrackName": "Circuit de la Sarthe",
    "cmpName": "LeMans_2023",
    "trackName": "Circuit de la Sarthe",
    "eventName": "24 Heures du Mans"
  },
  {
    "sceneDesc": "LEMANSWEC_MULSANNE",
    "properTrackName": "Circuit de la Sarthe Mulsanne",
    "cmpName": "LeMans_2023",
    "trackName": "Circuit de la Sarthe",
    "eventName": "Circuit de la Sarthe Mulsanne",
    "layoutName": "Mulsanne Circuit"
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `[].sceneDesc` | `string` | Scene descriptor identifier | e.g. `"LEMANSWEC"`, `"PORTIMAOWEC"` |
| `[].properTrackName` | `string` | Full proper track name | e.g. `"Circuit de la Sarthe"` |
| `[].cmpName` | `string` | Component / package name | e.g. `"LeMans_2023"` |
| `[].trackName` | `string` | Base venue / track name | e.g. `"Circuit de la Sarthe"` |
| `[].eventName` | `string` | Event name | e.g. `"24 Heures du Mans"` |
| `[].layoutName` | `string` | Layout name (optional, present on alternate layouts) | e.g. `"Mulsanne Circuit"` |

### Notes & Edge Cases

- `layoutName` is only present for alternate layouts (e.g. `LEMANSWEC_MULSANNE`, `BAHRAINWEC_OUTER`).
