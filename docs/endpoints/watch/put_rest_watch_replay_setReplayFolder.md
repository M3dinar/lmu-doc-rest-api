# `PUT /rest/watch/replay/setReplayFolder`

Sets the replay folder.

---

## `PUT /rest/watch/replay/setReplayFolder`

Sets the folder used for replays.

- **Verified on LMU version:** `TBD`
- **Game state required:** `TBD`
- **Source:** *(not yet documented — endpoint not successfully tested)*

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | --- |
| `body` | body | `unknown` | Yes | Body format **not determined**. |

### Response (`200 OK`)

*Not observed.*

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **WARNING — crash observed on LMU 1.5.0.2:** a `PUT` with a JSON string body containing the current replay folder path caused the REST server to stop responding (request hung until timeout, then the API became unreachable and the game crashed). Do **not** test this endpoint with unverified body formats.
- `GET /rest/watch/replay/getReplayFolder` returns `{"custom": "...", "default": "..."}`; on the observed system both paths were identical (`D:\SteamLibrary\steamapps\common\Le Mans Ultimate\UserData\Replays\`).
- This endpoint remains undocumented pending a safe, verified test.
