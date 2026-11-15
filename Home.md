# Homesh Satellite

Let another Homey start named Flows on this Homey. This is the receiving half of Homesh. It also receives speech, sound, and screensaver requests when this Homey and its installed apps support them.

Install Homesh Controller on the sending Homey. Satellite itself adds no devices: your local devices and apps remain on this Homey.

<img src="https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.HomeshSatellite/49c2fd0/assets/images/large.png" alt="Homesh Satellite app artwork showing white Homeys and a black Homey together" width="300">

*Original app artwork by Johan Bendz. It illustrates the paired-Homey idea, not a settings screenshot or a guarantee that every pictured model supports audio and LED effects.*

**Contents:** [I want to...](#i-want-to) · [How the pair works](#how-the-pair-works) · [Before you install](#before-you-install)


## I want to...

| Task | Start here |
| --- | --- |
| Connect two Homeys | [Getting started](Getting-Started) |
| Check my Homey model | [Compatibility and roles](Compatibility) |
| Find devices and their settings | [Devices](Devices) |
| Change app settings | [App Settings](App-Settings) |
| Find a Flow card | [Complete Flows inventory](Flows) |
| Send a message between Homeys | [Receive your first event](Examples-Receive-Event) |
| Use local devices from another Homey | [Examples](Examples) |
| Fix a missing response | [Troubleshooting](Troubleshooting) |
| Keep the connection private | [Security and privacy](Security-and-Privacy) |


## How the pair works

The **Controller** sends requests. The **Satellite** receives them. These are app roles, not different hardware. For two-way requests, install both apps on both Homeys and pair in each direction. Start with one direction to make testing easier.

The connection uses your local network. Homesh does not merge Zigbee or Z-Wave networks, copy devices, or turn a Homey Pro into a Homey Bridge. A remote Flow operates the devices already paired to its own Homey.

```mermaid
flowchart TD
  C["Sending Homey: Controller"]
  S["Receiving Homey: Satellite"]
  F["Local receiving Flow"]
  C -->|"Named event over local HTTP"| S
  S -->|"Matching name and size"| F
```

*Illustration of one request direction. Install and pair the reverse roles separately for two-way control. This is not a radio-network diagram.*

## Before you install

Both source manifests declare SDK 3, Homey software **5.0.0 or later**, and the **local** platform. Store availability and individual functions still depend on your Homey. Read [Compatibility](Compatibility) before relying on speaker, LED-ring, or Self-Hosted Server behavior.

[Install Homesh Satellite](https://homey.app/a/nl.qluster-it.HomeshSatellite/) · [Community and verified sources](Community-and-Sources) · [Features and limitations](Features-and-Limitations)
