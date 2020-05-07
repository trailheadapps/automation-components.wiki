These extensions deal with string operations.

**Table of content**

- [Format String List as CSV](#format-string-list-as-csv)
- [Parse CSV as String List](#parse-csv-as-string-list)

---

## Format String List as CSV

Formats a list of strings into a CSV string.

**Type:** Invocable Action

**Inputs:**

| Name      | Type           | Description                                   |
| --------- | -------------- | --------------------------------------------- |
| strings   | `List<String>` | List of strings                               |
| separator | `String`       | Optional list separator. Defaults to a comma. |

**Outputs:**

| Name      | Type     | Description |
| --------- | -------- | ----------- |
| csvString | `String` | CSV string  |

---

## Parse CSV as String List

Parses a CSV string into a list of strings.

**Type:** Invocable Action

**Inputs:**

| Name       | Type      | Description                                                         |
| ---------- | --------- | ------------------------------------------------------------------- |
| csvString  | `String`  | CSV string                                                          |
| separator  | `String`  | Optional list separator. Defaults to a comma.                       |
| trimValues | `Boolean` | Whether values should be trimmed from whitespace. Defaults to true. |

**Outputs:**

| Name    | Type           | Description    |
| ------- | -------------- | -------------- |
| strings | `List<String>` | Parsed strings |
