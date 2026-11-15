[Home](Home)

# Prepare the receiving Homey

**Contents:** [Before you start](#before-you-start) · [Install and check credentials](#install-and-check-credentials) · [Create the receiving Flow](#create-the-receiving-flow) · [Let Controller connect](#let-controller-connect) · [Check the result](#check-the-result)


## Before you start

You need two accessible Homey systems on the same trusted LAN. Decide which sends requests and which receives them. Check [Compatibility](Compatibility), especially before planning audio or LED effects.

Use a Homey account with access to install apps and edit settings/Flows on the receiver. Homesh does not need your account password, a personal API key, or a Google login.

## Install and check credentials

Install [Homesh Satellite](https://homey.app/a/nl.qluster-it.HomeshSatellite/) on the receiver. Open its app settings from Homey's app management screen. Installation generates a PIN and token if missing.

[App Settings](App-Settings) explains what each control does. Read the PIN privately and enter it only into Controller's pairing/repair screen. Do not copy the displayed token into a Flow or script.

## Create the receiving Flow

1. Open Flows on this Homey and create a Flow called `Homesh test`.
2. In **When**, choose **Homesh Satellite → This Flowcard started** with **1 text, 1 number, 1 yes/no**.
3. In **Triggername**, type `WikiCheck`. This field, not the Flow title, is the address Controller uses.
4. Add a Homey notification action addressed to yourself and connect this When card's **Text 1** token to its message.
5. Save and enable the Flow.

No new device needs pairing on Satellite. Your receiving actions use the apps/devices already installed here.

## Let Controller connect

On the sending Homey, install Homesh Controller and add **Homey (Satellite)**. Select this receiving Homey and enter the PIN shown here. For the exact sending journey, see [Controller setup](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/wiki/Getting-Started) and [the paired device reference](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/wiki/Device-Satellite).

## Check the result

Use [the receiving test](Examples-Receive-Event). Controller sends `Hello office`, `42`, and **Yes** using the matching size. You should receive the notification with that exact text on the selected Homey.

Then connect **Number 1** and **Yes/No 1** to numeric and boolean receiving actions/conditions if needed. These are event tokens; they do not automatically become global tags on another Homey.

Next: [App trigger reference](Flows-Triggers), [practical examples](Examples), or [troubleshooting](Troubleshooting).
