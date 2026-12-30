# `GET /rest/replay/CameraController/getCameraInfo`

Returns the active camera name and camera group.

---

## `GET /rest/replay/CameraController/getCameraInfo`

Returns information about the currently active camera in live sessions or replays.

- **Verified on LMU version:** `TBD`
- **Game state required:** In Session / Replay
- **Source:** [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/process/game_info.py`, `neopedal/ui/quick/game_camera.py`, `neopedal/ui/quick/replays_common.py`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

```json
{
  "cameraName": "ONBOARD03",
  "currentCameraGroup": "Onboard"
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `cameraName` | `string` | Active camera identifier | e.g. `"ONBOARD03"` |
| `currentCameraGroup` | `string` | Active camera group | e.g. `"Onboard"`, `"TracksideCycle"` |

### Notes & Edge Cases

- Answers in both live sessions and replays.
- Note: `"TracksideCycle"` is mapped to `"Trackside"` when calling `setCamera` in NeoPedal.
