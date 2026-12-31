# AGENTS.md

Rules and conventions for contributing to and maintaining this documentation repository.

## Language
- All documentation, templates, commit messages, and notes must be written in **English**.

## Documentation Standards
- **Source of truth**: Only document endpoints, fields, types, and values that have been directly observed from the running Le Mans Ultimate (LMU) REST API, its Swagger specification, or verified open-source/community LMU projects that use the API. Never guess or invent response fields, enum values, or behaviors.
- **Attribution**: When information is sourced from a community project, always cite the project in the endpoint's `Source` field and list the project in `docs/sources.md`.
- **Endpoint format**: Every endpoint document under `docs/endpoints/` must follow the structure defined in `docs/endpoints/_template.md`.
- **LMU Version**: Always track the LMU game version the documentation is based on (in `README.md`, and per-endpoint if behavior differs across patches).
- **Examples**: Include real, sanitized JSON response payloads observed from the API whenever possible.
- **Shared types & enums**: Document recurring enums, units, and status codes in `docs/reference/enums.md` and link to them rather than duplicating definitions.
- **Reference section**: When documenting an endpoint, also fill in the reference files — add new shared field definitions to `docs/reference/fields.md` and new enums, units, or status codes to `docs/reference/enums.md`, and link to them from the endpoint document.

## Endpoint Index
- After adding or updating any endpoint document under `docs/endpoints/`, regenerate the index **before committing**:

  ```bash
  python3 scripts/generate_endpoints_index.py
  ```

- This rebuilds `docs/endpoints/README.md` (descriptions, doc links, LMU versions, verification status) from the endpoint documents. Never edit this file manually; always regenerate it with the script.
