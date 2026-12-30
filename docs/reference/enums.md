# Enums & Reference Values

Shared enums, status codes, and units observed across the LMU REST API.

> [!NOTE]
> Only add values that have been directly observed in API responses.

## Connection & Rates

*(Observed in [lmu-steward](https://github.com/misirlu13/lmu-steward) `constants.ts`)*

- **Default Base URL:** `http://localhost:6397`
- **Standings / Scoring Update Rate:** `~5 Hz` (`/rest/watch/standings` updates `carPosition` at ~5 Hz)

## Units

- **Distances** (e.g., `PitEntryDist`, brake thickness): meters (`m`)
- **Durations / Lap Times** (e.g., `total`, `damage`, `lapStartET`, `timeIntoLap`, `estimatedLapTime`): seconds (`s`)
- **Probabilities** (e.g., `WNV_RAIN_CHANCE`): percentage (`0`–`100` %)

## Enums

*(To be documented as endpoints are explored.)*
