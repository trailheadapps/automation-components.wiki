These extensions deal with User Interface (navigation, flow screen components...).

**Table of content**

- [Minimize Utility Item](#minimize-utility-item)
- [Navigate](#navigate)
- [Quick Choice](#quick-choice)

---

## Minimize Utility Item

Minimizes the utility bar (only if the flow is running in a utility bar).

**Type:** Local Action

---

## Navigate

Redirects the user at the end of a Flow.

**Type:** Local Action

<p>This component uses <code>lightning:navigation</code> to navigate to one these destination types:</p>
<table>
  <tr>
    <th>Destination Type</th>
    <th>Description</th>
    <th>Required Parameters</th>
  </tr>
  <tr>
    <td>record</td>
    <td>Record page in edit, clone or view mode</td>
    <td>
      <ul>
        <li><code>destinationName</code>, the object API name.</li>
        <li><code>destinationRecordId</code>, the record Id.</li>
        <li><code>destinationAction</code>, the record page mode. One of clone, edit, view.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>object</td>
    <td>New record form or list view</td>
    <td>
      <ul>
        <li><code>destinationName</code>, the object API name.</li>
        <li><code>destinationAction</code>, the object page mode. One of home, list, new.</li>
        <li><code>destinationActionFilter</code>, the list view name when displaying a list.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>app</td>
    <td>App page</td>
    <td><code>destinationName</code>, the app API name.</td>
  </tr>
  <tr>
    <td>url</td>
    <td>Web page</td>
    <td><code>destinationUrl</code>, the web page's URL.</td>
  </tr>
  <tr>
    <td>tab</td>
    <td>Custom Tab page</td>
    <td><code>destinationName</code>, the tab API name.</td>
  </tr>
  <tr>
    <td>knowledge</td>
    <td>Knowledge page</td>
    <td>
      <ul>
        <li><code>destinationName</code>, the article type.</li>
        <li><code>destinationUrl</code>, the article URL.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>namedPage</td>
    <td>Named page (examples include ”home”, “today”, “chatter” and a variety of community named pages)</td>
    <td><code>destinationName</code>, the page API name.</td>
  </tr>
  <tr>
    <td>relatedList</td>
    <td>Related object list view</td>
    <td>
      <ul>
        <li><code>destinationName</code>, the object API name.</li>
        <li><code>destinationRecordId</code>, the record Id.</li>
        <li><code>relationshipName</code>, the relationship API name.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Quick Choice

Displays a list of choices to the user in a variety of formats (picklist, radio, cards).

_Derived from [Eric Smith](https://ericsplayground.wordpress.com/)'s work_

**Type:** Flow Screen Component

| Label                         | Type       | Description                                                                                                                                                                                                                                                                                                                                         |
| ----------------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Display Mode                  | `String`   | The format used to display the component. Either `cards`, `picklist` or `radio`.                                                                                                                                                                                                                                                                    |
| Input Source                  | `String`   | The data source used for loading choices. Either:<ul><li><code>list</code> for using choices passed as parameters (Choice Values, Choice Labels and Choice Icons)</li><li><code>picklist</code> for loading choices from metadata of a picklist field. This requires the "Record Type Id" and "Qualified Picklist Field Name" parameters.</li></ul> |
| Value                         | `String`   | Current selection value                                                                                                                                                                                                                                                                                                                             |
| Choice Values                 | `String[]` | A list of strings that represent choice values.<br/>This parameter is only used for the `list` input source.                                                                                                                                                                                                                                        |
| Choice Labels                 | `String[]` | A list of strings that represent choice labels.<br/>This parameter is only used for the `list` input source.                                                                                                                                                                                                                                        |
| Card Mode - Choice Icons      | `String[]` | A list of strings that represent choice icons.<br>This parameter is only used for the `cards` display mode and icons must be from [SLDS icons](https://lightningdesignsystem.com/icons/).<br/>Examples: `action:close`, `utility:activity`                                                                                                          |
| Card Mode - Number of Columns | `String`   | Whether cards are displayed in `1` or `2` columns.<br/>This parameter is only used for the `cards` display mode.                                                                                                                                                                                                                                    |
| Required                      | `String`   | Whether a selection is required.                                                                                                                                                                                                                                                                                                                    |
| Record Type Id                | `String`   | An optional record type Id. If not provided the default record type is used.<br/>This parameter is only used for the `picklist` input source.                                                                                                                                                                                                       |
| Qualified Picklist Field Name | `String`   | Qualified Picklist Field Name. Example: `Opportunity.StageName`<br/>This parameter is only used for the `picklist` input source.                                                                                                                                                                                                                    |
