# `POST /rest/hud/toggle/{component}`

Toggles an individual HUD component.

---

## `POST /rest/hud/toggle/{component}`

Toggles the visibility of one HUD element.

- **Verified on LMU version:** `1.5.0.2` (`speedo`, `trackMap`)
- **Game state required:** `TBD`
- **Source:** Direct observation (LMU 1.5.0.2) and [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `postToggleUIElement`; `constants.ts`, `REPLAY_COMMANDS.UI`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `component` | `path` | `string` | Yes | HUD element to toggle. Known values (lmu-steward `constants.ts`): `speedo`, `trackMap`, `hud`, `replayUI`. See [Enums & Reference Values](../../reference/enums.md#replay-commands-replay_commands). |
| `body` | body | `object` | Yes | An explicit JSON body is required in practice: send `{}` with `Content-Type: application/json`. |

### Response (`200 OK`)

Empty response body (`Content-Length: 0`).

### Error Responses

- **`400 Bad Request`** with a plain-text body `Invalid request` (`Content-Type: text/plain`) — observed on LMU 1.5.0.2 for components `hud`, `replayUI`, and `all`, even though all three are listed in lmu-steward's `constants.ts`. The endpoint validates the component name and rejects unsupported values.

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Verified on LMU 1.5.0.2:** `POST /rest/hud/toggle/speedo` with body `{}` returned `200 OK` and hid the speedometer; a second identical call brought it back — both confirmed visually. The endpoint is a toggle: sending it twice restores the initial state.
- The state of components can be read back programmatically via `GET /rest/hud` (e.g. `speedo` flips to `false`/`true` with each toggle call — verified on LMU 1.5.0.2).
- **Also verified on LMU 1.5.0.2:** `POST /rest/hud/toggle/trackMap` with body `{}` toggles the track map. Observed sequence: first call returned `200 OK` with no immediate visible change, second call hid the map, third call brought it back — all confirmed visually. Allow for a possible delay before the first call's effect becomes visible.
- lmu-steward does **not** send `all` to this endpoint: a payload `{ all: boolean }` is routed to `POST /rest/sessions/setHudOnWatchScreen` + `POST /rest/watch/replay/setReplayUIVisible` instead. This matches the game behavior: `POST /rest/hud/toggle/all` is rejected with `400 Invalid request` (observed on LMU 1.5.0.2) — the global toggle is done through those two other endpoints.
- The `component` values above are the ones declared in lmu-steward's constants; `speedo` and `trackMap` are accepted and verified, while `hud`, `replayUI`, and `all` are rejected with `400 Invalid request` (observed on LMU 1.5.0.2).

- Shared field definitions, enum values, units, sentinels, and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
