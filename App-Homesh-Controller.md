# Homesh Controller integration

[Home](Home) · [Getting started](Getting-Started)

Homesh Controller is the sending partner for the documented connection.
Satellite runs on the receiving Homey and exposes received values to Flows;
it does not add the Controller's sending device.

## Set up and test

1. Prepare [the receiving Homey](Getting-Started).
2. Install and configure [Homesh Controller on the sending Homey](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/wiki/Getting-Started).
3. Follow [Receive your first event](Examples-Receive-Event).
4. Match the event name in the receiving trigger and use its test token in a
   harmless notification. Confirm the value from the Controller arrives.

Check [compatibility and roles](Compatibility) before choosing which Homey
runs each app. Network reachability and matching authentication settings are
required. Keep credentials private; a local connection is not an automatic
internet relay.
