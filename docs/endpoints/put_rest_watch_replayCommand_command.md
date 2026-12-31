# `PUT /rest/watch/replayCommand/{command}`

Sends a replay playback/VCR command to the game.

---

## `PUT /rest/watch/replayCommand/{command}`

Controls replay playback (play, stop, slow, fast-forward/reverse scan, etc.).

- **Verified on LMU version:** `TBD`
- **Game state required:** Replay
- **Source:** [lmu-steward](https://github.com/misirlu13/lmu-steward) (`constants.ts`), [NeoPedal](https://github.com/Keenny38/NeoPedal), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `command` | `path` | `string` | Yes | VCR command name — see [Replay Commands (`REPLAY_COMMANDS`)](../reference/enums.md#replay-commands-replay_commands) (`VCRCOMMAND_PLAY`, `VCRCOMMAND_STOP`, `VCRCOMMAND_SLOW`, `VCRCOMMAND_FORWARDSCAN`, `VCRCOMMAND_REVERSESCAN`, `VCRCOMMAND_PLAYBACKWARDS`, `VCRCOMMAND_SLOWBACKWARDS`) |

### Response (`200 OK`)

*(Empty or status response; no payload fields documented.)*

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- See [Enums & Reference Values](../reference/enums.md#replay-commands-replay_commands) for the full list of `VCRCOMMAND_*` values.
- **Speed ladder** (measured live by lmu-steward on 2026-08-08, `src/renderer/hooks/useReplayPlaybackControls.ts`): `VCRCOMMAND_SLOW` → `0.5x`, `VCRCOMMAND_PLAY` → `1x`, `VCRCOMMAND_FORWARDSCAN` → `2x`; reverse row: `VCRCOMMAND_SLOWBACKWARDS` → `0.5x`, `VCRCOMMAND_PLAYBACKWARDS` → `1x`, `VCRCOMMAND_REVERSESCAN` → `2x`. Commands are **not cumulative** — three `SLOW`s in a row still read `0.5x`.
- LMU resets playback speed to `1x` whenever the picture returns to the live edge (lmu-steward).
