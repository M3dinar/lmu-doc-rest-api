# `POST /navigation/action/{action}`

Triggers a navigation action in the game.

---

## `POST /navigation/action/{action}`

Performs a navigation action.

- **Verified on LMU version:** `1.5.0.2` (`NAV_TO_MAIN_MENU`)
- **Game state required:** Any
- **Source:** Direct observation (LMU 1.5.0.2) and [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `postCloseReplay`; `src/main/api/lmu-api.live.test.ts`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `action` | `path` | `string` | Yes | Navigation action name. Known values from lmu-steward: `NAV_TO_MAIN_MENU`, `NAV_EXIT`. |
| `body` | body | `object` | Yes | An explicit JSON body is required in practice: send `{}` with `Content-Type: application/json`. Requests sent **without a body** were refused with `400 Bad Request` (empty response body) or left the request hanging, on LMU 1.5.0.2. |

### Response (`200 OK`)

Empty response body (`Content-Length: 0`).

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **`NAV_TO_MAIN_MENU`** (verified on LMU 1.5.0.2): returns `200 OK` with an empty body when sent with `{}`. The game leaves the current replay/session and returns to the main menu. Afterwards, `GET /rest/replay/isActive` answers `400` with `Cannot check replay status when not in a session`. lmu-steward notes that this action **abandons the running session**.
- **`NAV_EXIT`**: **quits the game** (per lmu-steward's live API test classifications) — not tested, use with caution.
- **Empty body warning:** a `POST` without a body can make the REST server stop responding (observed once as a hang, and associated with a game crash on a previous session). Always send an explicit body such as `{}`.
