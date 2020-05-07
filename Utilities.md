Various extensions that don't fit a particular category.

**Table of content**

- [Calculate Business Hours](#calculate-business-hours)
- [Evaluate Formula](#evaluate-formula) ℹ️
- [Get Random Value](#get-random-value)

ℹ️ These components are part of the **Apex Formula Evaluator** package.

---

## Calculate Business Hours

Calculates the duration in terms business hours between two dates.

_Original contribution by [Chris Van Der Merwe](https://trailblazer.me/id/cvandermerwe1)_

**Type:** Invocable Action

**Inputs:**

| Name            | Type       | Description                                                                                                   |
| --------------- | ---------- | ------------------------------------------------------------------------------------------------------------- |
| businessHoursId | `Id`       | The Id of the [Business Hours](https://help.salesforce.com/articleView?id=customize_supporthours.htm&type=5). |
| startDate       | `DateTime` | The start date.                                                                                               |
| endDate         | `DateTime` | The end date.                                                                                                 |

**Outputs:**

Pick one of the output values (do not add them up) to get the duration expressed in the desired time unit.

| Name          | Type   | Description              |
| ------------- | ------ | ------------------------ |
| durationMs    | `Long` | Duration in milliseconds |
| durationSec   | `Long` | Duration in seconds      |
| durationMin   | `Long` | Duration in minutes      |
| durationHours | `Long` | Duration in hours        |
| durationDays  | `Long` | Duration in days         |

---

## Evaluate Formula

**ℹ️ Note:** This action is part of the **[Apex Formula Evaluator](apex-formula-evaluator)** package.

Evaluates a formula.

This action works well in combination with the [Formula Builder](https://unofficialsf.com/formula-builder-expression-builder-and-formula-engine/) community-contributed flow screen component.

_Original contribution by [Enrico Murru](https://enree.co/) and Andrii Kraiev_

**Type:** Invocable Action

**Inputs:**

| Name    | Type     | Description                                                                                                        |
| ------- | -------- | ------------------------------------------------------------------------------------------------------------------ |
| formula | `String` | The formula.<br/>Example: `$Record.Name == "Trailblazer Co."`                                                      |
| context | `String` | The formula context passed as a JSON string.<br/>Example: `[{ "Name": "$Record", "Value": "0015I000003U7ayQAC" }]` |

**Outputs:**

| Name   | Type     | Description        |
| ------ | -------- | ------------------ |
| result | `String` | The formula result |

---

## Get Random Value

Generates a random value.

**Type:** Invocable Action

**Inputs:**

| Name       | Type      | Description                                         |
| ---------- | --------- | --------------------------------------------------- |
| randomType | `String`  | A type of random value: `number` or `boolean`.      |
| minNumber  | `Integer` | An optional minimum value if the type is `number`.  |
| maxNumber  | `Integer` | An optional maximum value if the type is `boolean`. |

**Outputs:**

Only one output value is provided depending on the `randomType` selected.

| Name          | Type      | Description             |
| ------------- | --------- | ----------------------- |
| randomNumber  | `Double`  | A random number.        |
| randomBoolean | `Boolean` | A random boolean value. |
