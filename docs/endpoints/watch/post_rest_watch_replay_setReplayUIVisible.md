# `POST /rest/watch/replay/setReplayUIVisible`

Sets the visibility of the game's own replay UI overlay.

---

## `POST /rest/watch/replay/setReplayUIVisible`

Shows or hides the game's own overlay while watching a replay.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Replay (`GET /rest/replay/isActive` returned `true`)
- **Source:** Direct observation (LMU 1.5.0.2) and [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `postToggleUIElement`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `body` | body | `boolean` | Yes | `true` shows the replay UI overlay, `false` hides it. Sent as raw text (`true` / `false`) with `Content-Type: application/json`. |

### Response (`200 OK`)

```
```

Empty response body (`Content-Length: 0`) for both `true` and `false` request bodies.

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **WARNING — empty body can crash the game (LMU 1.5.0.2):** A `POST` sent **without a body**, or with `Content-Length: 0`, causes the REST server to stop responding (request hangs until timeout, zero bytes returned). After such a request the game's REST API became unreachable and the game had to be restarted. Always send an explicit `true` or `false` body.
- `GET` on this path returns `404 Not Found` with an empty body — only `POST` is supported.
- lmu-steward sends this request **together with** `POST /rest/sessions/setHudOnWatchScreen`, using the same boolean value for both. Both responses must be OK for the toggle to be reported as successful.
- The request captured in lmu-steward originates from the game's own CEF browser (`User-Agent: RF2CefBrowser/75.0.3770.100`, `Origin: http://localhost:6397`, `Referer: http://localhost:6397/start/index.html`). The captured `Content-Length: 5` corresponds to a `false` body.
- In lmu-steward, this endpoint is only called when the UI element payload is `{ all: boolean }`. Individual HUD elements instead go through `POST /rest/hud/toggle/{element}`.
- lmu-steward's live API tests classify this endpoint as mutating: "changes the game's own overlay" (`src/main/api/lmu-api.live.test.ts`).
