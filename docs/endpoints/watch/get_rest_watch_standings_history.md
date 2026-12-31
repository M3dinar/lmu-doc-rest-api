# `GET /rest/watch/standings/history`

Returns per-vehicle standing history entries.

---

## `GET /rest/watch/standings/history`

Returns an object keyed by vehicle slot ID, each value being an array of standing entries for that vehicle.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session / Replay
- **Source:** Direct observation (LMU 1.5.0.2), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Object whose keys are slot IDs (as strings) and whose values are arrays of entries. Observed on LMU 1.5.0.2: **44 keys** (one per vehicle), each array containing **1 entry** at observation time (early race). Example:

```json
{
  "0": [
    {
      "carClass": "GT3",
      "driverName": "Driver Name",
      "finishStatus": "FSTAT_NONE",
      "lapTime": -1.0,
      "pitting": true,
      "position": 24,
      "sectorTime1": -1.0,
      "sectorTime2": -1.0,
      "slotID": 0,
      "totalLaps": 0,
      "vehicleName": "Z06GT3R Custom Team 2025 #397"
    }
  ]
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| *(root)* | `object` | Keys are slot IDs as strings; values are arrays of entries | 44 keys observed |
| `[slotID][].slotID` | `integer` | Vehicle slot identifier — matches `slotID` in `GET /rest/watch/standings` | `0`–`43` observed |
| `[slotID][].driverName` / `[slotID][].vehicleName` / `[slotID][].carClass` | `string` | Driver, vehicle, and class names | same values as `GET /rest/watch/standings` |
| `[slotID][].position` | `integer` | Standing position | `int` |
| `[slotID][].totalLaps` | `integer` | Laps completed | observed `0` |
| `[slotID][].lapTime` / `[slotID][].sectorTime1` / `[slotID][].sectorTime2` | `number` | Lap and sector times | seconds (`float`); `-1.0` when unset (observed) |
| `[slotID][].pitting` | `boolean` | Pitting state | observed `true` |
| `[slotID][].finishStatus` | `string` | Finish status | e.g. `"FSTAT_NONE"` |

### Notes & Edge Cases

- Examples are anonymized: driver names are replaced with placeholders.
- The root object keys are stringified slot IDs; key order in the observed payload was not sorted numerically (`"0"`, `"1"`, `"10"`, `"11"`...).
- Unset timing values are reported as `-1.0` (observed).

- Shared field definitions, enum values, units, sentinels, and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
