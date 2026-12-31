# `POST /rest/replay/CameraController/setCamera`

Sets the active camera group/angle.

---

## `POST /rest/replay/CameraController/setCamera`

Switches the active camera group and steps the camera angle. Works in both replays and live sessions.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** In Session / Replay (also works live, per lmu-steward)
- **Source:** Direct observation (LMU 1.5.0.2) and [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/main/api/camera.ts`), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `body` | body | `object` | Yes | JSON body: `{"cameraGroup": "Driving" \| "Trackside" \| "Onboard", "direction": -1 \| 1}` with `Content-Type: application/json`. |

### Response (`200 OK`)

Empty response body (`Content-Length: 0`).

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- **Verified on LMU 1.5.0.2:** `{"cameraGroup":"Onboard","direction":1}` switched the group from `TracksideCycle` to `Onboard` (`cameraName` became `ONBOARD00`), and a second call stepped to `ONBOARD01` — both confirmed by `GET /rest/replay/CameraController/getCameraInfo`. Restoring with `{"cameraGroup":"Trackside","direction":1}` brought back `TracksideCycle`.
- **Direction semantics** (measured by lmu-steward): `-1` steps back, `1` steps forward; `0` does **not** step back — it advances.
- The endpoint answers `200` to any well-formed body — a bogus `cameraGroup` and `{}` both do — so a success reply means the request was accepted, never that the camera moved. Check `getCameraInfo` to confirm the effect.
- `TracksideCycle` (the group reported by `getCameraInfo`) is called `Trackside` in this request body (NeoPedal mapping).
- Despite its `/rest/replay/` prefix, this endpoint also works during live sessions.
- The full camera inventory per group (names and selectable names) is listed in `getCameraInfo`.

- Shared field definitions, enum values, units, sentinels, and response conventions: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
