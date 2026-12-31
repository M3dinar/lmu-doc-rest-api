# `GET /rest/watch/getBookmarkedTimestamps`

Returns the bookmarked timestamps of the current replay.

---

## `GET /rest/watch/getBookmarkedTimestamps`

Returns the list of timestamps the user has bookmarked in the replay.

- **Verified on LMU version:** `1.5.0.2`
- **Game state required:** Replay
- **Source:** Direct observation (LMU 1.5.0.2), see [Sources & Acknowledgments](../../sources.md)

### Parameters

| Name | Location | Type | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| — | — | — | — | No parameters |

### Response (`200 OK`)

```json
[]
```

Observed on LMU 1.5.0.2: empty array on a replay without bookmarks. The element type of non-empty arrays has not been observed yet.

### Fields & Exploitable Values

| Field | Type | Description | Possible Values / Units |
| :--- | :--- | :--- | :--- |
| *(root)* | `array` | Bookmarked timestamps | empty array `[]` observed; element schema unknown |

### Notes & Edge Cases

- Returned `200 OK` with an empty array on a replay that has no bookmarks — an empty result is not an error.
