# `POST /rest/replay/CameraController/setCamera`

Sets the active camera group/angle.

---

## `POST /rest/replay/CameraController/setCamera`

Switches the active camera in both replays and live sessions.

- **Verified on LMU version:** `TBD`
- **Game state required:** In Session / Replay
- **Source:** [lmu-steward](https://github.com/misirlu13/lmu-steward) (`src/renderer/components/Live/LiveCameraControls.tsx`), see [Sources & Acknowledgments](../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | Camera group / direction payload (see Notes) |

### Response (`200 OK`)

*(Empty or status response; no payload fields documented.)*

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| — | — | — | — |

### Notes & Edge Cases

- Despite its `/rest/replay/` prefix, this endpoint also works during live sessions (verified in `lmu-steward` when `/rest/replay/isActive` is `false`).
