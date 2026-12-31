# `GET /rest/materialeditor/{materialGuid}/{map}`

Brief description of what this endpoint does.

---

## `GET /rest/materialeditor/{materialGuid}/{map}`

Short description of what this endpoint returns or does.

- **Verified on LMU version:** `TBD`
- **Game state required:** *(e.g. Any, In Session, Garage)*
- **Source:** *(e.g. Swagger, or link to a community project listed in [Sources & Acknowledgments](../../sources.md))*

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| materialGuid | path | string | No |  |
| map | path | string | No |  |
| thumbSize | path | integer | No |  |
| R | query | string | No |  |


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
