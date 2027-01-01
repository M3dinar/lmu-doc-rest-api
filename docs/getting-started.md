# Getting Started

## Prerequisites

- **Le Mans Ultimate (LMU)** installed and running.
- **Target LMU Version**: `1.5.x`

## Base URL

The REST API is served by LMU’s built‑in WebUI.  The host and port are
configured in `UserData/player/Settings.JSON`.

With the default settings the WebUI is reachable at:

```text
http://localhost:6397
```

Append the endpoint path exactly as shown in the Swagger specification. For
example, `GET /navigation/state` is available at
`http://localhost:6397/navigation/state`.

If you modify the configuration (for example, change the bind address to
`0.0.0.0` or a custom IP), the base URL will update accordingly.  See
the [Accessing the API](access.md) page for details on how to change
these values.

## Exploring Endpoints

1. Check the raw Swagger specification in `swagger/` (if available) or via the game's local Swagger UI.
2. Test endpoints while the game is in the relevant state (e.g., main menu, garage, active session), as some endpoints return empty or default payloads outside a session.
3. Document observed responses using the [Endpoint Template](endpoints/_template.md).
