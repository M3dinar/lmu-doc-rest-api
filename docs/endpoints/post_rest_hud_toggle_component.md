# `POST /rest/hud/toggle/{component}`

Toggles an individual HUD component.

---

## `POST /rest/hud/toggle/{component}`

Toggles the visibility of one HUD element. No request body.

- **Verified on LMU version:** `TBD`
- **Game state required:** `TBD`
- **Source:** [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `postToggleUIElement`; `constants.ts`, `REPLAY_COMMANDS.UI`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `component` | `path` | `string` | Yes | HUD element to toggle. Known values (lmu-steward `constants.ts`): `speedo`, `trackMap`, `hud`, `replayUI`. See [Enums & Reference Values](../reference/enums.md#replay-commands-replay_commands). |

### Response (`200 OK`)

No response payload is read by the only known client (lmu-steward): it checks only the status code (`response.ok`).

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- lmu-steward does **not** send `all` to this endpoint: a payload `{ all: boolean }` is routed to `POST /rest/sessions/setHudOnWatchScreen` + `POST /rest/watch/replay/setReplayUIVisible` instead.
- The `component` values above are the ones declared in lmu-steward's constants; the current lmu-steward renderer no longer calls this endpoint, so they have not been re-verified recently.
