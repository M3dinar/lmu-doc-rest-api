# Getting Started

## Prerequisites

- **Le Mans Ultimate (LMU)** installed and running.
- **Target LMU Version**: `1.5.x`

## Base URL

```text
http://localhost:<PORT>/rest
```

> Replace `<PORT>` with the port exposed by your LMU instance (to be documented once confirmed).

## Exploring Endpoints

1. Check the raw Swagger specification in `swagger/` (if available) or via the game's local Swagger UI.
2. Test endpoints while the game is in the relevant state (e.g., main menu, garage, active session), as some endpoints return empty or default payloads outside a session.
3. Document observed responses using the [Endpoint Template](endpoints/_template.md).
