# `GET /navigation/state`

Returns navigation, loading, and game-state metadata.

---

## `GET /navigation/state`

Returns navigation, loading, and game-state metadata.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Menu / Setup, replay loading, and active replay (tested states)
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
| `loadingStatus.loading` | `boolean` | Whether LMU reports a loading operation | `true` during the observed replay load; `false` at the menu and when ready |
| `loadingStatus.loadingData` | `string` | JSON-encoded loading data | Observed as a string containing `selectedCar` and `trackInfo`; redacted in the example |
| `loadingStatus.percentage` | `number` | Loading progress or sentinel value | Observed values from approximately `0.17` to `1.0` during replay loading; `-1.0` when not loading |
| `state` | `object` | Navigation and game state | Includes phase, session, state, mode, build, and user fields |

### Notes & Edge Cases

- The example is an excerpt; track signatures and other identifying values were omitted or redacted.
- `loadingData` is a JSON string, not a nested JSON object; its contents were parsed only to confirm its shape.
- Observed state values include `BEFORE`, `PRACTICE1`, `GSTATE_SETUP`, `NAV_MAIN_MENU`, and `DEFAULT`; they are not exhaustive enums.
- The response is a JSON object served as `Content-Type: text/plain`.
- During the observed replay load, `state.gameState` was `GSTATE_INIT` and later
  `GSTATE_DYN`; `state.settingMode` was `SETTING_REPLAY_PLAYBACK` and
  `state.navigationState` was `NAV_EVENT`. These are observations, not exhaustive
  enum definitions.
- `loadingStatus.loading: false` can occur before the replay is ready. See the
  [Edge cases](../../reference/edge-cases.md) for the complete observed sequence
  and client guidance.

Shared navigation fields and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
