# `GET /rest/multiplayer/join`

Brief description of what this endpoint does.

---

## `GET /rest/multiplayer/join`

Short description of what this endpoint returns or does.

- **Verified on LMU version:** `TBD`
- **Game state required:** *(e.g. Any, In Session, Garage)*
- **Source:** *(e.g. Swagger, or link to a community project listed in [Sources & Acknowledgments](../../sources.md))*

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| host | query | string | No |  |
| port | query | integer | No |  |
| password | path | string | No |  |
| authentication | path | string | No |  |
| teamName | path | string | No |  |
| vehicleNumber | path | string | No |  |
| paintBlobId | path | string | No |  |


### Response (`200 OK`)

```
            {
              "exampleField": "exampleValue"
            }
            ```

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
            | :--- | :--- | :--- | :--- |
            | `exampleField` | `string` | Description of the field | e.g. `"VALUE_A"`, `"VALUE_B"` |

### Notes & Edge Cases

- Document any quirks, nullability conditions, or version-specific differences here.
