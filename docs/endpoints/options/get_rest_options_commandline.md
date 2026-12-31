# `GET /rest/options/commandline`

Returns the command line used to launch the game.

---

## `GET /rest/options/commandline`

Returns the command line used to launch the game.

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
  "commandLine": "\"D:\\SteamLibrary\\steamapps\\common\\Le Mans Ultimate\\Le Mans Ultimate.exe\""
}
```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| `commandLine` | `string` | Game executable command line | Observed as a quoted Windows executable path |

### Notes & Edge Cases

- The executable path is specific to the tested installation.
- The response uses `Content-Type: text/plain` despite containing JSON.

Shared option structures and value types: see [fields.md](../../reference/fields.md) and [enums.md](../../reference/enums.md).
