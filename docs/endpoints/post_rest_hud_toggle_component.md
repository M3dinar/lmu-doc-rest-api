# `POST /rest/hud/toggle/{component}`

Toggles an individual HUD component.

---

## `POST /rest/hud/toggle/{component}`

Toggles the visibility of one HUD element.

- **Verified on LMU version:** `1.5.0.2` (`speedo`)
- **Game state required:** `TBD`
- **Source:** Direct observation (LMU 1.5.0.2) and [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `postToggleUIElement`; `constants.ts`, `REPLAY_COMMANDS.UI`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `component` | `path` | `string` | Yes | HUD element to toggle. Known values (lmu-steward `constants.ts`): `speedo`, `trackMap`, `hud`, `replayUI`. See [Enums & Reference Values](../reference/enums.md#replay-commands-replay_commands). |
| `body` | body | `object` | Yes | An explicit JSON body is required in practice: send `{}` with `Content-Type: application/json`. |

### Response (`200 OK`)

Empty response body (`Content-Length: 0`).

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Verified on LMU 1.5.0.2:** `POST /rest/hud/toggle/speedo` with body `{}` returned `200 OK` and hid the speedometer; a second identical call brought it back — both confirmed visually. The endpoint is a toggle: sending it twice restores the initial state.
- **Observed on LMU 1.5.0.2:** `POST /rest/hud/toggle/trackMap` with body `{}` also returned `200 OK` but produced **no visible change** on the track map in the replay view — a `200` does not guarantee a visible effect.
- lmu-steward does **not** send `all` to this endpoint: a payload `{ all: boolean }` is routed to `POST /rest/sessions/setHudOnWatchScreen` + `POST /rest/watch/replay/setReplayUIVisible` instead.
- The `component` values above are the ones declared in lmu-steward's constants; only `speedo` and `trackMap` have been exercised so far.
