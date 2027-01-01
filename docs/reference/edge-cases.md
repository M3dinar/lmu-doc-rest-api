# Edge Cases

## Loading and game-state transitions

### `GET /navigation/state`

- **LMU version:** `1.5.0.2`
- **Observed behavior:** During loading, this endpoint may not return a usable
  navigation state.
- **Response body:** Not captured during the loading observation.
- **Client guidance:** Treat loading-related failures as transient and retry
  with a delay. Do not interpret them alone as a permanent loss of connectivity
  to the LMU REST API.

Source: Direct observation during loading on LMU `1.5.0.2`. The response body
was not captured, so this note does not describe its contents.
