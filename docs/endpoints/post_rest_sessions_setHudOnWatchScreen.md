# `POST /rest/sessions/setHudOnWatchScreen`

Sets the HUD visibility on the watch screen.

---

## `POST /rest/sessions/setHudOnWatchScreen`

Shows or hides the HUD on the game's watch screen.

- **Verified on LMU version:** `TBD`
- **Game state required:** `TBD` (used while watching a replay)
- **Source:** [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `postToggleUIElement`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `body` | body | `boolean` | Yes | `true` shows the HUD, `false` hides it. Sent as a JSON boolean with `Content-Type: application/json` (body `true` / `false`). |

### Response (`200 OK`)

No response payload is read by the only known client (lmu-steward): it checks only the status code (`response.ok`).

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- lmu-steward sends this request **together with** `POST /rest/watch/replay/setReplayUIVisible`, using the same boolean value for both (payload `{ all: boolean }`). Both responses must be OK for the toggle to be reported as successful.
- Individual HUD elements are toggled instead through `POST /rest/hud/toggle/{component}`.
