# lmu-doc-rest-api

Documentation for the REST API available in **Le Mans Ultimate (LMU)**.

> [!NOTE]
> **Target LMU Version:** `1.5.x`

The official Swagger specification provided by the game lists available endpoints but does not document response payloads, field types, or exploitable values. This repository aims to fill that gap with observed responses, field descriptions, and reference values.

## Documentation Structure

- [Getting Started](docs/getting-started.md) — Prerequisites, base URL, and how to query the API.
- [Endpoint Template](docs/endpoints/_template.md) — Standard format for documenting an endpoint.
- [Enums & Reference Values](docs/reference/enums.md) — Shared types, units, and known enum values.
- [Shared Fields & Conventions](docs/reference/fields.md) — Common field definitions, camera/HUD enums, sentinel values, and response conventions.
- [Sources & Acknowledgments](docs/sources.md) — Community projects and contributors whose work helped document this API.
- [Accessing the API](docs/access.md) — How to reach the REST API and change its host/port.
- [Endpoint Index](docs/endpoints/README.md) — All endpoints grouped by category, with description, doc link, LMU version, and verification status.
- `docs/endpoints/<category>/` — Endpoint documentation files, one per endpoint.
- `scripts/generate_endpoints_index.py` — Regenerates the endpoint index after adding or editing endpoint docs:

  ```bash
  python3 scripts/generate_endpoints_index.py
  ```
- `swagger/` — Raw Swagger/OpenAPI specification files from the game.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [Git Workflow & Rules](docs/git-workflow.md) before opening a branch or committing changes.
