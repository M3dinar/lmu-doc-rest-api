# Contributing

Thank you for helping document the Le Mans Ultimate (LMU) REST API!

Before creating a branch or committing changes, read our [Git Workflow & Rules](docs/git-workflow.md).

## How to Contribute

- **Language**: All documentation and commit messages must be in **English**.
- **Documenting an endpoint**:
  1. Use [docs/endpoints/_template.md](docs/endpoints/_template.md) as a base.
  2. Only document endpoints, fields, and values that you have directly observed (or verified from a community project).
  3. Include a real, sanitized JSON response payload whenever possible.
  4. Specify the **LMU version** and the **game state** required (e.g., Menu, Garage, In Session).
- **Shared enums & units**: Add recurring enums, status codes, or units to [docs/reference/enums.md](docs/reference/enums.md) and link to them.
- **Anonymized examples**: All JSON examples must contain **anonymized data** — replace driver/player names with placeholders (e.g., `"Driver Name"`) and remove or redact personal identifiers such as Steam IDs. Mention the anonymization in the endpoint's `Notes & Edge Cases`.
- **Crediting sources**: If your documentation is based on another LMU project, cite it in the endpoint's `Source` field and add the project to [docs/sources.md](docs/sources.md).
- **Reporting issues**: If an endpoint changed in a new LMU patch or a field is inaccurate, open an issue or pull request mentioning the LMU version.

