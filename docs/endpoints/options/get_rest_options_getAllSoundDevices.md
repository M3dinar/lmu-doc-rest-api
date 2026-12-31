# `GET /rest/options/getAllSoundDevices`

Returns available and selected sound devices.

---

## `GET /rest/options/getAllSoundDevices`

Returns available and selected sound devices.

- **Verified on LMU version:** `1.5.x (exact patch not exposed)`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`; non-default device names redacted):

```json
{
  "Available": [
    {
      "HardwareDevice": "",
      "Name": "Default",
      "OutputOnDevice": "",
      "Renderer": ""
    },
    {
      "HardwareDevice": "<audio-device>",
      "Name": "<audio-device-name>",
      "OutputOnDevice": "<output-device>",
      "Renderer": "OpenAL Soft"
    }
  ],
  "Selected": {
    "HardwareDevice": "",
    "Name": "Default",
    "OutputOnDevice": "",
    "Renderer": "OpenAL Soft"
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `Available` | `array` | Available sound device entries | Two entries observed |
| `Selected` | `object` | Currently selected sound device entry | Observed as `Default` with `OpenAL Soft` renderer |
| `HardwareDevice`, `Name`, `OutputOnDevice`, `Renderer` | `string` | Device metadata | Empty strings observed for the default entry |

### Notes & Edge Cases

- Non-default device names were replaced with placeholders for anonymization.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared option structures and value types: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
