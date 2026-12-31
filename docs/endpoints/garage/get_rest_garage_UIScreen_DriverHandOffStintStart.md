# `GET /rest/garage/UIScreen/DriverHandOffStintStart`

Returns the latest stint report and race-progress data at stint handoff start.

---

## `GET /rest/garage/UIScreen/DriverHandOffStintStart`

Returns the latest stint report and race-progress data at stint handoff start.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session (car stationary at the stand; tested state; other states not tested)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "latestStintReport": {
    "averageLapTime": -1.0,
    "fastestLap": -1.0,
    "positionAfterStint": 105,
    "positionBeforeStint": 105,
    "positionInClassAfterStint": 105,
    "positionInClassBeforeStint": 105,
    "stintDriverID": 0,
    "stintLengthLaps": 1.0,
    "stintLengthTime": 608.3150018310547
  },
  "raceProgress": {
    "entireRaceLengthSeconds": 3600.0,
    "preciseLaps": 0.018301619216799736,
    "timeRemainingSeconds": 2991.684921875,
    "totalLaps": 2147483647
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `latestStintReport` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `raceProgress` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |
| `teamInfo` | `object` | Top-level response field | Nested content omitted or redacted in the excerpt |

### Notes & Edge Cases

- The example is a sanitized excerpt of a 557-byte response; omitted nested sections are not exhaustive.
- Driver, team, persistent identifier, signature, and file-path values were redacted or omitted for anonymization.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared garage fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
