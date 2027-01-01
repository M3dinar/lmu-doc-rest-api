# `GET /navigation/state`

Returns navigation, loading, and game-state metadata.

---

## `GET /navigation/state`

Returns navigation, loading, and game-state metadata.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "loadingStatus": {
    "loading": false,
    "loadingData": "<JSON string redacted>",
    "percentage": -1.0,
    "track": {
      "displayProperties": {},
      "dlcappID": 0,
      "length": "13.626",
      "owned": true,
      "sceneDesc": "LEMANSWEC_MULSANNE",
      "track": "Circuit de la Sarthe Mulsanne",
      "type": "Road Course",
      "venue": "Circuit de la Sarthe 1.39"
    }
  },
  "state": {
    "appBuild": 15000,
    "gamePhase": "BEFORE",
    "gameSession": "PRACTICE1",
    "gameState": "GSTATE_SETUP",
    "internalStateCode": "OP_RAN_REALTIME_PASS",
    "navigationState": "NAV_MAIN_MENU",
    "settingMode": "SETTING_GRANDPRIX",
    "steamBetaBranchName": "default",
    "user": {
      "admin": false,
      "userState": "DEFAULT"
    }
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `loadingStatus` | `object` | Loading state and track metadata | Contains `loading`, `loadingData`, `percentage`, and `track` |
| `loadingStatus.loadingData` | `string` | JSON-encoded loading data | Observed as a string containing `selectedCar` and `trackInfo`; redacted in the example |
| `loadingStatus.percentage` | `number` | Loading percentage value | Observed `-1.0` |
| `state` | `object` | Navigation and game state | Includes phase, session, state, mode, build, and user fields |

### Notes & Edge Cases

- The example is an excerpt; track signatures and other identifying values were omitted or redacted.
- `loadingData` is a JSON string, not a nested JSON object; its contents were parsed only to confirm its shape.
- Observed state values include `BEFORE`, `PRACTICE1`, `GSTATE_SETUP`, `NAV_MAIN_MENU`, and `DEFAULT`; they are not exhaustive enums.
- The response is a JSON object served as `Content-Type: text/plain`.

- Loading-related behavior and client guidance: see [Edge cases](../../reference/edge-cases.md).

Shared navigation fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
