# `PUT /rest/watch/focus/{cameraType}/{trackSideGroup}/{shouldAdvance}`

Sets the camera focus with camera type, trackside group, and advance flag.

---

## `PUT /rest/watch/focus/{cameraType}/{trackSideGroup}/{shouldAdvance}`

Changes the active camera. All path parameters are integers / boolean; an explicit JSON body (`{}`) is sent with `Content-Type: application/json`.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session / Replay
- **Source:** Direct observation (LMU 1.5.0.2), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `cameraType` | `path` | `integer` | Yes | Camera type / index. Observed values 0–14 all accepted (`200`). |
| `trackSideGroup` | `path` | `integer` | Yes | Trackside group. Observed values 0–5 all accepted (`200`); no observable effect in the tested configurations. |
| `shouldAdvance` | `path` | `boolean` | Yes | Advance flag. `true` appeared to advance the camera (observed `COCKPIT` → `TVCOCKPIT`); `false` was used for selection calls. |
| `body` | body | `object` | Yes | An explicit JSON body is required in practice: send `{}` with `Content-Type: application/json`. |

### Response (`200 OK`)

Empty response body (`Content-Length: 0`).

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Verified on LMU 1.5.0.2:** all tested calls returned `200 OK` with an empty body and changed the active camera, observable via `GET /rest/replay/CameraController/getCameraInfo`. The focused car slot (`GET /rest/watch/focus`) was unchanged.
- Observed results by `cameraType` (in sequence): `0` → `TVCOCKPIT`/`Driving`, `1` → `COCKPIT`/`Driving`, `2` → `NOSECAM`/`Driving`, `3` → `SWINGMAN`/`Driving`, `4` → `TracksideCycle`, `5` → `Trackside`/`CycleGroup1`, `6`–`13` → `ONBOARD00`–`ONBOARD07`, `14` → `ONBOARD00` (wrap).
- **The behavior is stateful, not a simple absolute index:** a discriminating call with `cameraType=8` from `ONBOARD00` resulted in `ONBOARD01` (advance by one) instead of `ONBOARD02`. Results appear to depend on the previous camera state.
- `trackSideGroup` had no observable effect in the tested configurations (values 0–5 with `cameraType=1`; values 1–4 with `cameraType=5` all stayed in `CycleGroup1`, though `cameraName` incremented `TRACKING010`–`TRACKING013`).
- The exact semantics of the three parameters are **not fully determined**; treat this endpoint as experimental. For deterministic camera control, prefer `POST /rest/replay/CameraController/setCamera` and `setCameraByName`.
