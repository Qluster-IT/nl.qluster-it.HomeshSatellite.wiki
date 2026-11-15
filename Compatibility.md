[Home](Home)

# Compatibility and roles

**Contents:** [Software and platform](#software-and-platform) · [Speaker and LED support](#speaker-and-led-support) · [Local network](#local-network) · [Self-Hosted Server](#self-hosted-server) · [Two-way control](#two-way-control)


## Software and platform

The current source declares **SDK 3**, **compatibility >=5.0.0**, and **platforms: local** in both apps. Homey Cloud is not a declared target. A Homey Bridge cannot run these apps independently. Check the current [Controller store listing](https://homey.app/a/nl.qluster-it.HomeshController/) and [Satellite store listing](https://homey.app/a/nl.qluster-it.HomeshSatellite/) for installation on your specific system.

Homesh's name does not imply Homey Bridge's built-in Satellite Mode. You keep two independent Homey systems and join their automation using local requests.

## Speaker and LED support

- Named Flow events do not need a speaker or LED ring.
- Audio needs a receiving Homey with a supported built-in speaker/audio manager. A newer Homey without a speaker will not gain one by installing Satellite.
- **Homey Pro Early 2023 has no built-in speaker**, and its ring is not an app-controlled replacement for the older ring. Direct sound/speech/screensaver requests are not a reliable test of a connection to that model.
- Screensavers use **LED-Ring Collection** on the receiving Homey. [Its community topic](https://community.homey.app/t/44946) explicitly excludes Pro 2023.
- Controller does **not** inspect the remote model and hide unsupported audio/LED cards in this source. Seeing a card is not proof that your remote Homey supports it.

The familiar setup is a newer Pro sending requests to an older Pro that still has its speaker and app-controlled ring. Older-to-newer named Flows can work too; the role is not restricted to the hardware generation.

## Local network

Keep both Homeys on the same trusted local area network (LAN). Discovery uses Homey's **mDNS** service, `_homey._tcp`. mDNS is the local announcement system used to find a Homey without typing its address. Control requests use local **HTTP**, not an internet relay.

Guest Wi-Fi isolation, separate network segments, or multicast filtering can prevent discovery or requests. Homesh has no manual address/port setting in its pairing screen. Do not expose its endpoints to the internet.

## Self-Hosted Server

The source's local-platform declaration is not a tested promise for every Homey Self-Hosted Server (SHS) deployment. SHS is Homey running on your own server. Speaker and physical LED-ring features do not transfer to a server.

[Reports in topic 70369](https://community.homey.app/t/70369/324) describe older Pro → SHS failures with `ECONNREFUSED :80`; [later reports](https://community.homey.app/t/70369/337) say changing the server port did not solve that user's problem. [A separate restart report](https://community.homey.app/t/70369/339) describes SHS → Pro 2019 working only after repair.

The Controller source uses the discovered address in an HTTP URL and does not read a separate discovered service-port field. When that address has no port, HTTP defaults to port 80. There is no connection-port UI. Do not change server ports based on historical examples as a guaranteed fix. Treat SHS as unverified for your environment; use [the first-event test](Examples) and report the exact direction and versions.

## Two-way control

One Controller can pair more than one Satellite. For A → B, A needs Controller and B needs Satellite. For B → A as well, add Controller on B, Satellite on A, and pair a separate device on B. Neither app automatically reverses a connection.

Do not build events that endlessly echo back to each other. Keep event names directional, such as `ToOffice` and `ToKitchen`.

Next: [Get started](Getting-Started).
