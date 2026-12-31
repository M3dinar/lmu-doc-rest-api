# `POST /rest/replay/CameraController/setCameraByName/{cameraName}`

Sets the active camera by its selectable name.

---

## `POST /rest/replay/CameraController/setCameraByName/{cameraName}`

Switches the camera to the given selectable camera name.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session / Replay
- **Source:** Direct observation (LMU 1.5.0.2), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `cameraName` | `path` | `string` | Yes | **Selectable camera name** as reported by `getCameraInfo` (`selectableCameraName`), e.g. `RoofCam`, `CockpitSide`, `TracksideCycle`. **Not** the `cameraName` identifiers like `ONBOARD01` — those are rejected. |
| `body` | body | `object` | Yes | An explicit JSON body is required in practice: send `{}` with `Content-Type: application/json`. |

### Response (`200 OK`)

Empty response body (`Content-Length: 0`).

### Error Responses

- **`400 Bad Request`** with a plain-text body `Invalid camera name` (`Content-Type: text/plain`) — observed on LMU 1.5.0.2 for `ONBOARD01`, which *is* a valid `cameraName` in `getCameraInfo` but is not accepted here.

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Verified on LMU 1.5.0.2:** `setCameraByName/CockpitSide` and `setCameraByName/RoofCam` both returned `200 OK` and switched the selectable camera — `getCameraInfo` showed `cameraName` alternating `ONBOARD01` ↔ `ONBOARD00` with `selectableCameraName` alternating `CockpitSide` ↔ `RoofCam`.
- The accepted values are the `selectableCameraName` values, not the `cameraName` values. Observed accepted values on LMU 1.5.0.2: `Cockpit`, `BonnetCamera`, `Swingman`, `NoseCamera`, `TracksideCycle`, `CycleGroup1`–`CycleGroup4`, `RoofCam`, `CockpitSide`, `Dashcam`, `Mirror`, `FrontBumper`, `RearBumper`, `ReverseRoofCamera`. `ONBOARD07` has an empty `selectableCameraName` and was not tested with this endpoint.

- Shared field definitions, enum values, units, sentinels, and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
