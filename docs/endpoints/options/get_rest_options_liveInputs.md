# `GET /rest/options/liveInputs`

Returns a live snapshot of raw, processed, and per-device input values.

---

## `GET /rest/options/liveInputs`

Returns a live snapshot of raw, processed, and per-device input values.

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
  "liveInputs": {
    "di": [
      {
        "minmax": {
          "brakes": {
            "max": 0.0,
            "min": 0.0
          },
          "clutch": {
            "max": 0.0,
            "min": 0.0
          },
          "handbrake": {
            "max": 0.0,
            "min": 0.0
          },
          "handfrontbrake": {
            "max": 0.0,
            "min": 0.0
          },
          "steerLeft": {
            "max": 0.0,
            "min": 0.0
          },
          "steerRight": {
            "max": 0.0,
            "min": 0.0
          },
          "throttle": {
            "max": 0.0,
            "min": 0.0
          }
        },
        "raw inputs": {
          "brakes": 0.0,
          "clutch": 0.0,
          "directManualShift": 0,
          "handbrake": 0.0,
          "handfrontbrake": 0.0,
          "launchControl": false,
          "shiftDown": false,
          "shiftToNeutral": false,
          "shiftUp": false,
          "steerLeft": 0.0,
          "steerRight": 0.0,
          "tcOverride": false,
          "throttle": 0.0
        }
      },
      {
        "minmax": {
          "brakes": {
            "max": 0.0,
            "min": 0.0
          },
          "clutch": {
            "max": 0.0,
            "min": 0.0
          },
          "handbrake": {
            "max": 0.0,
            "min": 0.0
          },
          "handfrontbrake": {
            "max": 0.0,
            "min": 0.0
          },
          "steerLeft": {
            "max": 0.0,
            "min": 0.0
          },
          "steerRight": {
            "max": 0.0,
            "min": 0.0
          },
          "throttle": {
            "max": 0.0,
            "min": 0.0
          }
        },
        "raw inputs": {
          "brakes": 0.0,
          "clutch": 0.0,
          "directManualShift": 0,
          "handbrake": 0.0,
          "handfrontbrake": 0.0,
          "launchControl": false,
          "shiftDown": false,
          "shiftToNeutral": false,
          "shiftUp": false,
          "steerLeft": 0.0,
          "steerRight": 0.0,
          "tcOverride": false,
          "throttle": 0.0
        }
      }
    ],
    "gamepad": {
      "minmax": {
        "brakes": {
          "max": 1.0,
          "min": 0.11764699965715408
        },
        "clutch": {
          "max": 1.0,
          "min": 0.0
        },
        "handbrake": {
          "max": 0.0,
          "min": 0.0
        },
        "handfrontbrake": {
          "max": 0.0,
          "min": 0.0
        },
        "steerLeft": {
          "max": -0.0,
          "min": 0.38023000955581665
        },
        "steerRight": {
          "max": 1.0,
          "min": 0.6197699904441833
        },
        "throttle": {
          "max": 1.0,
          "min": 0.11764699965715408
        }
      },
      "raw inputs": {
        "brakes": 0.0,
        "clutch": 0.0,
        "directManualShift": 0,
        "handbrake": 0.0,
        "handfrontbrake": 0.0,
        "launchControl": false,
        "shiftDown": false,
        "shiftToNeutral": false,
        "shiftUp": false,
        "steerLeft": 0.5,
        "steerRight": 0.5,
        "tcOverride": false,
        "throttle": 0.0
      }
    },
    "keyboard": {
      "minmax": {
        "brakes": {
          "max": 1.0,
          "min": 0.0
        },
        "clutch": {
          "max": 0.0,
          "min": 0.0
        },
        "handbrake": {
          "max": 0.0,
          "min": 0.0
        },
        "handfrontbrake": {
          "max": 0.0,
          "min": 0.0
        },
        "steerLeft": {
          "max": 1.0,
          "min": 0.0
        },
        "steerRight": {
          "max": 1.0,
          "min": 0.0
        },
        "throttle": {
          "max": 0.0,
          "min": 0.0
        }
      },
      "raw inputs": {
        "brakes": 0.0,
        "clutch": 0.0,
        "directManualShift": 0,
        "handbrake": 0.0,
        "handfrontbrake": 0.0,
        "launchControl": false,
        "shiftDown": false,
        "shiftToNeutral": false,
        "shiftUp": false,
        "steerLeft": 0.0,
        "steerRight": 0.0,
        "tcOverride": false,
        "throttle": 0.0
      }
    },
    "processed inputs": {
      "brakes": 0.0,
      "clutch": 0.0,
      "directManualShift": -2,
      "handbrake": 0.0,
      "handfrontbrake": 0.0,
      "launchControl": false,
      "shiftDown": false,
      "shiftToNeutral": false,
      "shiftUp": false,
      "steerLeft": -0.0,
      "steerRight": 0.0,
      "tcOverride": false,
      "throttle": 0.0
    }
  }
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `liveInputs.di` | `array` | DirectInput entries | Two entries observed |
| `liveInputs.gamepad` / `liveInputs.keyboard` | `object` | Per-device `minmax` and `raw inputs` | Observed in the snapshot |
| `liveInputs.processed inputs` | `object` | Processed input values | Includes analog values, button booleans, and `directManualShift` |
| `minmax` | `object` | Per-control `min` and `max` numbers | Values are snapshot observations, not fixed limits |

### Notes & Edge Cases

- Input values are live and will change; the included payload is a point-in-time snapshot.
- The observed `processed inputs.directManualShift` value was `-2`; its meaning was not established.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared option structures and value types: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
