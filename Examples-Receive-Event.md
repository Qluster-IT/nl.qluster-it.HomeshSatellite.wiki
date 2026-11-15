[Home](Home)

# Receive your first event

**Contents:** [Before you start](#before-you-start) · [Receiving Flow](#receiving-flow) · [Sending values](#sending-values) · [Expected result](#expected-result) · [Use the other tokens](#use-the-other-tokens) · [Errors and next steps](#errors-and-next-steps)


## Before you start

Install Satellite on this receiving Homey, with access to Flows and app settings. The sending Homey needs Homesh Controller and a paired **Homey (Satellite)** device pointing here. Use the same trusted LAN. No audio hardware or optional app is required for this test.

## Receiving Flow

1. Create a Flow named `Homesh test` here.
2. Add **Homesh Satellite → This Flowcard started (1 text, 1 number, 1 yes/no)** to **When**.
3. Set **Triggername** to `WikiCheck`.
4. Add Homey's notification action addressed to yourself in **Then**.
5. Connect the trigger's **Text 1** token to the notification's message. Do not type the token label as literal text.
6. Save and enable the Flow before opening the Controller name picker.

## Sending values

On the sending Homey, use the **Start Flowcard (1/1/1)** action for the paired device:

| Field | Test value |
| --- | --- |
| Triggername | `WikiCheck` (selected saved event) |
| Tag/namebytag | Leave empty when a name is selected. |
| Text 1 | `Hello office` |
| Number 1 | `42` |
| Yes/No 1 | **Yes** |


These are safe example values, not credentials. Keep the event name/case and size the same on both sides.

## Expected result

Run the sending Flow manually. The receiving Flow should run and notify you with **Hello office**. Change Text 1 to `Second check`, run it again, and expect that changed text. This verifies the connection and token, and that you connected the event token rather than hardcoded a message.

`Text 1` on the sending action becomes `Text 1` on this trigger; the same positional mapping applies to the number and boolean.

## Use the other tokens

You can separately add a Homey numeric Logic variable `Homesh test number` and a yes/no variable `Homesh test flag` on this receiving Homey.

1. Connect **Number 1** from the trigger to the local Logic action that sets `Homesh test number`.
2. Connect **Yes/No 1** to the local Logic action that sets `Homesh test flag`.
3. Run the send action with **42/Yes**, then **7/No**.
4. Expect the variables to become **42/Yes**, then **7/No**. You created these variables locally; Homesh did not share global variables automatically.

In Advanced Flow, draw execution connections from the trigger to each action, and use the tokens from that trigger instance. In a standard Flow, use the Then actions offered by your Homey editor.

## Errors and next steps

If nothing arrives, first check exact Triggername, saved/enabled state, size and selected target. If the sending action fails with Unauthorized, repair the existing device using this Satellite's PIN. Put any available sending error output on a notification/error path rather than silently retrying repeatedly.

There is no remote-action return token. Observe the receiving Flow/history; a sending success alone is not a guarantee that later local actions finished.

Next: [all receiving triggers](Flows-Triggers), [practical examples](Examples), or [troubleshooting](Troubleshooting).
