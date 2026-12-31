# `GET /rest/watch/getIncidentsList/{minTimeBetweenContacts}`

Returns the list of contact incidents detected in the session or replay.

---

## `GET /rest/watch/getIncidentsList/{minTimeBetweenContacts}`

Returns contact incidents with the event time, the player, and the element they contacted.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session / Replay
- **Source:** Direct observation (LMU 1.5.0.2), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `minTimeBetweenContacts` | `path` | `number` | Yes | Minimum time between contacts. Observed used as `5` (e.g. `/rest/watch/getIncidentsList/5`); exact filtering semantics not determined. |

### Response (`200 OK`)

Array of incident entries. Observed on LMU 1.5.0.2: **137 entries** with the path value `5`. Example:

```json
[
  { "contactWith": "Driver B", "et": 86.11, "player": "Driver A" },
  { "contactWith": "Driver D", "et": 92.75, "player": "Driver C" },
  { "contactWith": "Immovable", "et": 164.75, "player": "Driver E" }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `[].player` | `string` | Driver name of the player involved in the contact | driver names from `GET /rest/watch/standings` |
| `[].contactWith` | `string` | Driver name of the other party, or a special value | driver names, or `"Immovable"` (observed — contact with a fixed object) |
| `[].et` | `number` | Event time of the contact | seconds (`float`), e.g. `86.11` |

### Notes & Edge Cases

- Examples are anonymized: driver names are replaced with placeholders (`Driver A`, `Driver B`, ...).
- `"Immovable"` appears as a `contactWith` value (observed) — presumably a contact with a fixed object rather than another car; exact semantics not determined.
- Entries are ordered by increasing `et` in the observed payload.

- Shared field definitions, enum values, units, sentinels, and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
