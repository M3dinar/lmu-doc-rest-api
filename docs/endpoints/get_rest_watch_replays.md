# `GET /rest/watch/replays`

Returns the list of replay files in the game's replay folder.

---

## `GET /rest/watch/replays`

Returns an array of available replay file entries with metadata.

- **Verified on LMU version:** `TBD`
- **Game state required:** Any
- **Source:** [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/process/game_info.py`, `neopedal/ui/quick/replay_files.py`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

*(Full payload not yet captured; fields below are those observed in NeoPedal.)*

```json
[
  {
    "id": 0,
    "replayName": "Example Replay",
    "size": 123456,
    "timestamp": 0,
    "replayDirectory": "UserData/Replays",
    "metadata": {}
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `[].id` | `integer` / `string` | Replay identifier (used with `POST /rest/watch/play/{id}`) | — |
| `[].replayName` | `string` | Replay file name | `string` |
| `[].size` | `integer` | File size | Bytes (`int`) |
| `[].timestamp` | `integer` | Replay timestamp | `int` |
| `[].replayDirectory` | `string` | Directory containing the replay | `string` |
| `[].metadata` | `object` | Replay metadata | `object` |

### Notes & Edge Cases

- Lists every replay file in the game's replay folder without requiring any game command.
