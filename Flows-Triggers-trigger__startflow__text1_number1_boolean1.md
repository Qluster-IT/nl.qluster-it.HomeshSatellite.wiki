[Home](Home) → [Flows](Flows) → [Triggers](Flows-Triggers)

# This Flowcard started (1 text, 1 number, 1 yes/no value)

**Contents:** [Before you start](#before-you-start) · [Arguments](#arguments) · [Outputs](#outputs) · [Behavior](#behavior) · [Example](#example) · [Limits and troubleshooting](#limits-and-troubleshooting) · [Source identity](#source-identity)


Receive a named event with 1 text, 1 number and 1 yes/no value.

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
| `number1` — Number 1 | number: value from Controller's matching `number1` input. Connect to a receiving numeric argument. |
| `boolean1` — Yes/No 1 | boolean: value from Controller's matching `boolean1` input. Connect to a receiving yes/no value or condition. |


## Behavior

Receives the matching Controller **1/1/1** event. The handler invokes this card with the request values as tokens and state; its listener checks exact `name` and size. All receiving Flows with the same saved name and matching size can run. Tokens belong to this trigger, not global variables.

## Example

On this Homey, create this size's receiving trigger named `WikiCheck1`. Connect **Text 1** to a notification message. On the sending Controller, use matching **Start Flowcard 1/1/1**, name `WikiCheck1`, Text 1 `Hello office`, Number 1 `42`, Yes/No 1 **Yes**. Leave other optional values unused. Save both Flows and run the sender. Expect the receiving notification **Hello office**. Change Text 1 and confirm the next notification changes.

Connect Number 1 to a numeric receiving action and Yes/No 1 to a boolean value/condition when you need them.

For the full setup/error path, see [Receive your first event](Examples-Receive-Event).

## Limits and troubleshooting

Use exact case and the same size on both ends. The name picker contains saved Homesh events of this size, not every Homey Flow. Current cards expose no debounce, overload, wait-option or return-value argument. Errors can occur after a request has started: avoid automatic retries for tasks that must not run twice.

[Troubleshooting](Troubleshooting) · [Security and privacy](Security-and-Privacy) · [Features and limitations](Features-and-Limitations)

## Source identity

Card ID: <code>trigger_<wbr>_<wbr>startflow_<wbr>_<wbr>text1_<wbr>number1_<wbr>boolean1</code>. Scope: **app trigger**. Display title: **This Flowcard started**.

[Card definition](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/blob/49c2fd0/.homeycompose/flow/triggers/01_trigger__startflow__text1_number1_boolean1.json) · [Execution handler](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/blob/49c2fd0/app.js).
