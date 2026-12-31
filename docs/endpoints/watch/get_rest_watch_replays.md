# `GET /rest/watch/replays`

Returns the list of replay files in the game's replay folder.

---

## `GET /rest/watch/replays`

Returns an array of available replay file entries with metadata.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Any
- **Source:** Live LMU REST API & [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/process/game_info.py`, `neopedal/ui/quick/replay_files.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

```json
[
  {
    "id": 0,
    "metadata": {
      "eventId": "27da3407-3937-4c45-8c73-3612405ffb77",
      "eventTitle": "ELMS Super 60",
      "eventType": "daily",
      "sceneDesc": "IMOLAELMS",
      "seriesId": "0ed93027-0fa9-4353-8db1-e9eb8923f362",
      "session": "PRACTICE"
    },
    "replayDirectory": "<LMU_INSTALL_DIR>\\UserData\\Replays\\",
    "replayName": "Autodromo Enzo e Dino Ferrari P1 30",
    "size": 10902483,
    "timestamp": 1798645921
  }
]
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `[].id` | `integer` | Replay identifier (used with `POST /rest/watch/play/{id}`) | `0`, `1`, ... |
| `[].replayName` | `string` | Replay file name (without extension) | `string` |
| `[].size` | `integer` | File size | Bytes (`int`) |
| `[].timestamp` | `integer` | Replay creation/modification timestamp | Unix timestamp (seconds) |
| `[].replayDirectory` | `string` | Directory containing the replay | Windows filesystem path |
| `[].metadata` | `object` | Replay session metadata | `object` |
| `[].metadata.eventId` | `string` | Event UUID | UUID `string` |
| `[].metadata.eventTitle` | `string` | Human-readable event title | `string` |
| `[].metadata.eventType` | `string` | Event type | e.g. `"daily"` |
| `[].metadata.sceneDesc` | `string` | Track/scene identifier | e.g. `"IMOLAELMS"` |
| `[].metadata.seriesId` | `string` | Series UUID | UUID `string` |
| `[].metadata.session` | `string` | Session type | e.g. `"PRACTICE"` |

### Notes & Edge Cases

- Lists every replay file in the game's replay folder without requiring any game command.
