# `POST /rest/sessions/setHudOnWatchScreen`

Sets the HUD visibility on the watch screen.

---

## `POST /rest/sessions/setHudOnWatchScreen`

Shows or hides the HUD elements of the watch screen.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** `TBD` (exercised while watching a replay)
- **Source:** Direct observation (LMU 1.5.0.2) and [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `postToggleUIElement`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `body` | body | `boolean` | Yes | `true` shows the watch-screen HUD, `false` hides it. Sent as a JSON boolean with `Content-Type: application/json` (body `true` / `false`). |

### Response (`200 OK`)

Empty response body (`Content-Length: 0`).

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Verified on LMU 1.5.0.2:** `false` hid the watch-HUD elements (observed: speedometer and track map disappeared) while the replay UI elements (replay timeline, replay options, replay standings) **remained visible** — those belong to the replay UI, not the watch HUD. `true` restored them. Both calls returned `200 OK` with an empty body, confirmed visually.
- lmu-steward sends this request **together with** `POST /rest/watch/replay/setReplayUIVisible`, using the same boolean value for both (payload `{ all: boolean }`). Both responses must be OK for the toggle to be reported as successful.
- Individual HUD elements can instead be toggled through `POST /rest/hud/toggle/{component}` (accepted components observed: `speedo`, `trackMap`).
