# `GET /rest/options/UIScreen/Controls`

Returns the game control configuration for DirectInput, gamepad, keyboard, and global controls.

---

## `GET /rest/options/UIScreen/Controls`

Returns the game control configuration for DirectInput, gamepad, keyboard, and global controls.

- **Verified on LMU version:** `1.5.x (exact patch not exposed)`
- **Game state required:** Menu / Setup (tested state; `GetGameState` reported `Setup`)
- **Source:** Direct observation against `http://192.168.1.150:6397`; endpoint listed in the game Swagger specification

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

Observed response excerpt (`Content-Type: text/plain`; device identifiers redacted):

```json
{
  "allControls": {
    "directInput": {
      "Alternative Input": {},
      "Devices": {
        "<device-id>": {
          "Force Feedback": {
            "Enabled": true,
            "FFB Fallback": false,
            "Invert Force Feedback": false,
            "Jolt magnitude": 1.0,
            "Steering bump stop degrees": 40.0,
            "Steering effects strength": 10000.0,
            "Steering torque minimum": 0.0,
            "Steering torque sensitivity": 1.0,
            "Use vendor specific Force Feedback": true,
            "Vibrotactile effects strength": 0.0
          },
          "Type": "Wheel",
          "input axis properties": {
            "X+": {
              "center": 0.0,
              "max": 1.0,
              "min": 0.0
            }
          },
          "layout": {
            "axes": 4,
            "buttons": 0,
            "povs": 0
          }
        }
      },
      "Input": {
        "Brake": {
          "device": "<device-id>",
          "id": 2
        }
      },
      "Type": "Direct Input"
    },
    "gamepad": {
      "Device": {
        "Connected": false,
        "Force Feedback": {
          "Enabled": true
        },
        "Input Names": [
          "Left Trigger",
          "Right Trigger"
        ],
        "input axis properties": {
          "Left Trigger": {
            "center": 0.0,
            "max": 1.0,
            "min": 0.11764699965715408
          }
        },
        "options": {
          "Brake Sensitivity": 0.5
        }
      },
      "Input": {
        "Brake": 0
      },
      "Type": "Gamepad"
    },
    "global": {
      "Auto Reverse": false,
      "Range From Vehicle": true,
      "Resampler Buffer Size": 1,
      "Steering Wheel Range": 520,
      "Use Custom Keyboard": true
    },
    "keyboard": {
      "Device": {
        "Input Names": [
          "PAUSE",
          "ESC"
        ],
        "options": {
          "Brake Sensitivity": 1.0
        }
      },
      "Input": {
        "Adjust Seat Aft": 208
      },
      "Type": "Keyboard"
    }
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `allControls` | `object` | Top-level control configuration | Contains `directInput`, `gamepad`, `keyboard`, and `global` |
| `allControls.directInput.Devices` | `object` | Device entries keyed by device identifier | Device identifiers redacted in the example |
| `allControls.*.Input` | `object` | Action names mapped to device-specific input identifiers | Observed identifiers are numbers or `{ "device": string, "id": number }` objects |
| `input axis properties` | `object` | Axis calibration values | Each axis has `center`, `max`, and `min` numbers |
| `allControls.global` | `object` | Global control settings | Includes boolean, integer, and nested camera/force-feedback values |

### Notes & Edge Cases

- The example is an excerpt of the observed 16,703-byte response; omitted fields are not exhaustive.
- Device names and persistent device identifiers were replaced with `<device-id>` for anonymization.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared option structures and value types: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
