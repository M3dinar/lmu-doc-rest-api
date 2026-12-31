# `GET /rest/replay/CameraController/getCameraInfo`

Returns the active camera name and camera group.

---

## `GET /rest/replay/CameraController/getCameraInfo`

Returns information about the currently active camera in live sessions or replays.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session / Replay
- **Source:** Live LMU REST API & [NeoPedal](https://github.com/Keenny38/NeoPedal) (`neopedal/process/game_info.py`, `neopedal/ui/quick/game_camera.py`, `neopedal/ui/quick/replays_common.py`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

```json
{
  "cameraName": "TRACKING001",
  "currentCameraGroup": "TracksideCycle",
  "selectableCameraName": "TracksideCycle"
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `cameraName` | `string` | Active camera identifier | e.g. `"ONBOARD03"`, `"TRACKING001"` |
| `currentCameraGroup` | `string` | Active camera group | e.g. `"Onboard"`, `"TracksideCycle"` |
| `selectableCameraName` | `string` | Selectable camera group/name | e.g. `"TracksideCycle"`, `"RoofCam"`, `"CockpitSide"` (observed on LMU 1.5.0.2) |

### Notes & Edge Cases

- Answers in both live sessions and replays.
- Note: `"TracksideCycle"` is mapped to `"Trackside"` when calling `setCamera` in NeoPedal.
- `cameraName` changes by itself as the trackside director cycles through its angles (lmu-steward); don't key UI state on it.

### Observed camera inventory (LMU 1.5.0.2, Imola replay)

Enumerated by stepping `setCamera` with `direction: 1` and reading this endpoint after each call.

| Group (`currentCameraGroup`) | `cameraName` | `selectableCameraName` |
| :--- | :--- | :--- |
| `Driving` | `COCKPIT` | `Cockpit` |
| `Driving` | `TVCOCKPIT` | `BonnetCamera` |
| `Driving` | `SWINGMAN` | `Swingman` |
| `Driving` | `NOSECAM` | `NoseCamera` |
| `TracksideCycle` | `TRACKING006` (varies) | `TracksideCycle` |
| `Trackside` | `TRACKING007` (varies) | `CycleGroup1` |
| `Trackside` | `TRACKING022` (varies) | `CycleGroup2` |
| `Trackside` | `TRACKING034` (varies) | `CycleGroup3` |
| `Trackside` | `TRACKING039` (varies) | `CycleGroup4` |
| `Onboard` | `ONBOARD00` | `RoofCam` |
| `Onboard` | `ONBOARD01` | `CockpitSide` |
| `Onboard` | `ONBOARD02` | `Dashcam` |
| `Onboard` | `ONBOARD03` | `Mirror` |
| `Onboard` | `ONBOARD04` | `FrontBumper` |
| `Onboard` | `ONBOARD05` | `RearBumper` |
| `Onboard` | `ONBOARD06` | `ReverseRoofCamera` |
| `Onboard` | `ONBOARD07` | *(empty string observed)* |

- Shared field definitions, enum values, units, sentinels, and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
