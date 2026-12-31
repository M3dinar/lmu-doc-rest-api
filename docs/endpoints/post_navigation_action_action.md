# `POST /navigation/action/{action}`

Triggers a navigation action in the game.

---

## `POST /navigation/action/{action}`

Performs a navigation action. Empty request body.

- **Verified on LMU version:** `TBD`
- **Game state required:** Any
- **Source:** [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/replay.ts`, `postCloseReplay`; `src/main/api/lmu-api.live.test.ts`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `action` | `path` | `string` | Yes | Navigation action name. Known values from lmu-steward: `NAV_TO_MAIN_MENU`, `NAV_EXIT`. |

### Response (`200 OK`)

No response payload is read by the only known client (lmu-steward): it checks only the status code (`response.ok`).

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **`NAV_TO_MAIN_MENU`**: used by lmu-steward (`postCloseReplay`) to leave the replay and return to the main menu. lmu-steward's live API tests note that it **abandons the running session**.
- **`NAV_EXIT`**: **quits the game** (per lmu-steward's live API test classifications) — to be used with caution.
