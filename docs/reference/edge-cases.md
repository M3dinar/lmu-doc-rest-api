# Edge Cases

## Loading and game-state transitions

### Replay loading observed on LMU 1.5.0.2

The following sequence was observed after calling `GET /rest/watch/play/{id}`
for a stored replay. It describes one observed replay load, not a guaranteed
state machine for every replay or LMU patch.

| Phase | `GET /navigation/state` | `GET /rest/replay/isActive` | `GET /rest/watch/sessionInfo` |
| :--- | :--- | :--- | :--- |
| Loading | `200`; `loadingStatus.loading: true`; `percentage` increased from approximately `0.17` to `1.0`; `state.gameState: GSTATE_INIT`; `state.settingMode: SETTING_REPLAY_PLAYBACK` | `400` with `Cannot check replay status when not in a session` | Requests timed out |
| Loading flag cleared | `200`; `loading: false`; `percentage: -1.0`; still `GSTATE_INIT` | `400` | `200` with an empty body |
| Transition | Requests timed out | Requests timed out | Requests timed out |
| Ready | `200`; `loading: false`; `navigationState: NAV_EVENT`; `gameState: GSTATE_DYN`; `settingMode: SETTING_REPLAY_PLAYBACK`; `gameSession: PRACTICE1` | `200` with `true` | `200` with populated session data, including `trackName`, `session`, and `inRealtime: false` |

Additional observations and client guidance:

- The playback request returned `200` with the bare integer `7` before these
  transitions. The meaning of the integer is unknown; HTTP `200` does not establish
  that loading finished.
- At the main menu, `navigation/state` also reported `loading: false` and
  `percentage: -1.0`; `isActive` returned `400`, and `sessionInfo` returned `200`
  with an empty body. Therefore, `loading: false` alone is not a replay-ready
  signal.
- No dedicated replay-loaded endpoint was found in the Swagger specification.
  A client can use `isActive: true`, `gameState: GSTATE_DYN`,
  `settingMode: SETTING_REPLAY_PLAYBACK`, and populated session information as
  a heuristic for readiness, with retries and a timeout. Track-name aliases may
  require separate handling.
- Treat HTTP errors, timeouts, and empty `sessionInfo` responses during a loading
  transition as transient. Retry with a delay rather than declaring a permanent
  loss of connectivity.

Source: Direct observation against the LMU `1.5.0.2` REST API. The timing and
values above are observations from one replay load, not exhaustive enums or a
performance guarantee.
