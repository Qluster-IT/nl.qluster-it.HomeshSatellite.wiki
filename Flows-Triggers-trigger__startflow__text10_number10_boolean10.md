[Home](Home) → [Flows](Flows) → [Triggers](Flows-Triggers)

# This Flowcard started (10 texts, 10 numbers, 10 yes/no values)

**Contents:** [Before you start](#before-you-start) · [Arguments](#arguments) · [Outputs](#outputs) · [Behavior](#behavior) · [Example](#example) · [Limits and troubleshooting](#limits-and-troubleshooting) · [Source identity](#source-identity)


Receive a named event with 10 texts, 10 numbers and 10 yes/no values.

## Before you start

Install Satellite here. The sender must have Homesh Controller and a paired device targeting this Homey. Save and enable this receiving Flow first.

## Arguments

| Argument | How to fill it |
| --- | --- |
| `name` | **Required** text, labelled **Triggername**. Your saved event name, exact case; not the Flow title. Example: `WikiCheck`. |


## Outputs

| Token | Meaning |
| --- | --- |
| `text1` — Text 1 | string: value from Controller's matching `text1` input. Connect to a receiving text argument. |
| `text2` — Text 2 | string: value from Controller's matching `text2` input. Connect to a receiving text argument. |
| `text3` — Text 3 | string: value from Controller's matching `text3` input. Connect to a receiving text argument. |
| `text4` — Text 4 | string: value from Controller's matching `text4` input. Connect to a receiving text argument. |
| `text5` — Text 5 | string: value from Controller's matching `text5` input. Connect to a receiving text argument. |
| `text6` — Text 6 | string: value from Controller's matching `text6` input. Connect to a receiving text argument. |
| `text7` — Text 7 | string: value from Controller's matching `text7` input. Connect to a receiving text argument. |
| `text8` — Text 8 | string: value from Controller's matching `text8` input. Connect to a receiving text argument. |
| `text9` — Text 9 | string: value from Controller's matching `text9` input. Connect to a receiving text argument. |
| `text10` — Text 10 | string: value from Controller's matching `text10` input. Connect to a receiving text argument. |
| `number1` — Number 1 | number: value from Controller's matching `number1` input. Connect to a receiving numeric argument. |
| `number2` — Number 2 | number: value from Controller's matching `number2` input. Connect to a receiving numeric argument. |
| `number3` — Number 3 | number: value from Controller's matching `number3` input. Connect to a receiving numeric argument. |
| `number4` — Number 4 | number: value from Controller's matching `number4` input. Connect to a receiving numeric argument. |
| `number5` — Number 5 | number: value from Controller's matching `number5` input. Connect to a receiving numeric argument. |
| `number6` — Number 6 | number: value from Controller's matching `number6` input. Connect to a receiving numeric argument. |
| `number7` — Number 7 | number: value from Controller's matching `number7` input. Connect to a receiving numeric argument. |
| `number8` — Number 8 | number: value from Controller's matching `number8` input. Connect to a receiving numeric argument. |
| `number9` — Number 9 | number: value from Controller's matching `number9` input. Connect to a receiving numeric argument. |
| `number10` — Number 10 | number: value from Controller's matching `number10` input. Connect to a receiving numeric argument. |
| `boolean1` — Yes/No 1 | boolean: value from Controller's matching `boolean1` input. Connect to a receiving yes/no value or condition. |
| `boolean2` — Yes/No 2 | boolean: value from Controller's matching `boolean2` input. Connect to a receiving yes/no value or condition. |
| `boolean3` — Yes/No 3 | boolean: value from Controller's matching `boolean3` input. Connect to a receiving yes/no value or condition. |
| `boolean4` — Yes/No 4 | boolean: value from Controller's matching `boolean4` input. Connect to a receiving yes/no value or condition. |
| `boolean5` — Yes/No 5 | boolean: value from Controller's matching `boolean5` input. Connect to a receiving yes/no value or condition. |
| `boolean6` — Yes/No 6 | boolean: value from Controller's matching `boolean6` input. Connect to a receiving yes/no value or condition. |
| `boolean7` — Yes/No 7 | boolean: value from Controller's matching `boolean7` input. Connect to a receiving yes/no value or condition. |
| `boolean8` — Yes/No 8 | boolean: value from Controller's matching `boolean8` input. Connect to a receiving yes/no value or condition. |
| `boolean9` — Yes/No 9 | boolean: value from Controller's matching `boolean9` input. Connect to a receiving yes/no value or condition. |
| `boolean10` — Yes/No 10 | boolean: value from Controller's matching `boolean10` input. Connect to a receiving yes/no value or condition. |


## Behavior

Receives the matching Controller **10/10/10** event. The handler invokes this card with the request values as tokens and state; its listener checks exact `name` and size. All receiving Flows with the same saved name and matching size can run. Tokens belong to this trigger, not global variables.

## Example

On this Homey, create this size's receiving trigger named `WikiCheck10`. Connect **Text 1** to a notification message. On the sending Controller, use matching **Start Flowcard 10/10/10**, name `WikiCheck10`, Text 1 `Hello office`, Number 1 `42`, Yes/No 1 **Yes**. Leave other optional values unused. Save both Flows and run the sender. Expect the receiving notification **Hello office**. Change Text 1 and confirm the next notification changes.

To use every position, connect Text 2 through Text 10, Number 2 through Number 10, and Yes/No 2 through Yes/No 10 to separate receiving actions/values of the matching type. Sending position k becomes receiving position k; sizes do not auto-expand.

For the full setup/error path, see [Receive your first event](Examples-Receive-Event).

## Limits and troubleshooting

Use exact case and the same size on both ends. The name picker contains saved Homesh events of this size, not every Homey Flow. Current cards expose no debounce, overload, wait-option or return-value argument. Errors can occur after a request has started: avoid automatic retries for tasks that must not run twice.

[Troubleshooting](Troubleshooting) · [Security and privacy](Security-and-Privacy) · [Features and limitations](Features-and-Limitations)

## Source identity

Card ID: <code>trigger_<wbr>_<wbr>startflow_<wbr>_<wbr>text10_<wbr>number10_<wbr>boolean10</code>. Scope: **app trigger**. Display title: **This Flowcard started**.

[Card definition](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/blob/49c2fd0/.homeycompose/flow/triggers/10_trigger__startflow__text10_number10_boolean10.json) · [Execution handler](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/blob/49c2fd0/app.js).
