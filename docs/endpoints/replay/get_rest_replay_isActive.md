# `GET /rest/replay/isActive`

Returns whether the game is currently in replay mode.

---

## `GET /rest/replay/isActive`

Returns a boolean indicating if replay playback is active.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Main menu, replay loading, live session, and active replay (tested states)
- **Source:** Live LMU REST API, including the replay-loading transition on LMU `1.5.0.2` & [NeoPedal](https://github.com/Keenny38/NeoPedal) (`tests/test_replay_map_motion.py`, `tests/test_perf_director.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

```json
false
```

### Error Responses

In the observed main-menu and replay-loading states, the API responds with **400 Bad Request** and a string body explaining the issue:

```text
Cannot check replay status when not in a session
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| *(root)* | `boolean` | Whether replay mode is currently active | `true` / `false` |

### Notes & Edge Cases

- Returns `false` during live sessions.
- Returns `true` during replay sessions.
- During the observed replay load, it returned `400` while loading and returned
  `true` only after the navigation state reached `GSTATE_DYN` and session
  information was populated. It does not expose loading progress.
- See [Edge cases](../../reference/edge-cases.md) for the observed transition.
