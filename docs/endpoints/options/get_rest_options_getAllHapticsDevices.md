# `GET /rest/options/getAllHapticsDevices`

Returns available and selected haptics devices.

---

## `GET /rest/options/getAllHapticsDevices`

Returns available and selected haptics devices.

- **Verified on LMU version:** `1.5.x (exact patch not exposed)`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response (`Content-Type: text/plain`):

```json
{
  "Available": [
    {
      "HardwareDevice": "",
      "Name": "Disabled",
      "OutputOnDevice": "",
      "Renderer": ""
    }
  ],
  "Selected": {
    "HardwareDevice": "",
    "Name": "Disabled",
    "OutputOnDevice": "",
    "Renderer": ""
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `Available` | `array` | Available haptics device entries | One entry observed |
| `Selected` | `object` | Currently selected haptics device entry | Observed as the `Disabled` entry |
| `HardwareDevice`, `Name`, `OutputOnDevice`, `Renderer` | `string` | Device metadata | Empty strings and `"Disabled"` observed |

### Notes & Edge Cases

- Only the `Disabled` entry was present in the observed `Available` array; this is not a complete list of possible devices.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared option structures and value types: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
