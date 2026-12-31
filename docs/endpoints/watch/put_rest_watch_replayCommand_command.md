# `PUT /rest/watch/replayCommand/{command}`

Sends a replay playback/VCR command to the game.

---

## `PUT /rest/watch/replayCommand/{command}`

Controls replay playback (play, stop, slow, fast-forward/reverse scan, etc.).

- **Verified on LMU version:** `1.5.0.2` (`VCRCOMMAND_STOP`, `VCRCOMMAND_PLAY`)
- **Game state required:** Replay
- **Source:** Direct observation (LMU 1.5.0.2) and [lmu-steward](https://github.com/misirlu13/lmu-steward) (`constants.ts`, `src/main/api/replay.ts`), [NeoPedal](https://github.com/Keenny38/NeoPedal), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `command` | `path` | `string` | Yes | VCR command name — see [Replay Commands (`REPLAY_COMMANDS`)](../../reference/enums.md#replay-commands-replay_commands) (`VCRCOMMAND_PLAY`, `VCRCOMMAND_STOP`, `VCRCOMMAND_SLOW`, `VCRCOMMAND_FORWARDSCAN`, `VCRCOMMAND_REVERSESCAN`, `VCRCOMMAND_PLAYBACKWARDS`, `VCRCOMMAND_SLOWBACKWARDS`) |
| `body` | body | `object` | Yes | An explicit JSON body is required in practice: send `{}` with `Content-Type: application/json`. Requests sent **without a body** are refused with `400 Bad Request` or left hanging (observed on other mutating endpoints on LMU 1.5.0.2). |

### Response (`200 OK`)

Empty response body (`Content-Length: 0`).

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Verified on LMU 1.5.0.2:** `VCRCOMMAND_STOP` pauses playback and `VCRCOMMAND_PLAY` resumes it — both returned `200 OK` with an empty body when sent with `{}`, and the effects were confirmed visually on the game.
- **Speed commands verified on LMU 1.5.0.2:** `VCRCOMMAND_SLOW` sets the playback readout to slow (`0.5x`) and `VCRCOMMAND_FORWARDSCAN` to `2x`; both returned `200 OK` with an empty body when sent with `{}`, confirmed visually on the game readout. `VCRCOMMAND_PLAY` returns to `1x`.
- **Reverse playback verified on LMU 1.5.0.2:** `VCRCOMMAND_REVERSESCAN` sets reverse playback at `-2x` (readout `-x2`); returned `200 OK` with an empty body when sent with `{}`, confirmed visually. `VCRCOMMAND_PLAY` resumes forward playback.
- **Reverse speed commands verified on LMU 1.5.0.2:** `VCRCOMMAND_PLAYBACKWARDS` sets reverse playback at `1x` and `VCRCOMMAND_SLOWBACKWARDS` at slow reverse (`0.5x`); both returned `200 OK` with an empty body when sent with `{}`, confirmed visually on the game readout. With these, the full `VCRCOMMAND_*` family is verified on LMU 1.5.0.2.
- **Empty body warning:** always send an explicit body such as `{}`; body-less requests can be refused (`400`) or make the REST server stop responding.
- See [Enums & Reference Values](../../reference/enums.md#replay-commands-replay_commands) for the full list of `VCRCOMMAND_*` values.
- **Speed ladder** (measured live by lmu-steward on 2026-08-08, `src/renderer/hooks/useReplayPlaybackControls.ts`): `VCRCOMMAND_SLOW` → `0.5x`, `VCRCOMMAND_PLAY` → `1x`, `VCRCOMMAND_FORWARDSCAN` → `2x`; reverse row: `VCRCOMMAND_SLOWBACKWARDS` → `0.5x`, `VCRCOMMAND_PLAYBACKWARDS` → `1x`, `VCRCOMMAND_REVERSESCAN` → `2x`. Commands are **not cumulative** — three `SLOW`s in a row still read `0.5x`.
- LMU resets playback speed to `1x` whenever the picture returns to the live edge (lmu-steward).
