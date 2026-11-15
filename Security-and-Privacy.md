[Home](Home)

# Security and privacy

**Contents:** [Accounts and permissions](#accounts-and-permissions) · [PIN and token](#pin-and-token) · [Network exposure](#network-exposure) · [What leaves your Homey](#what-leaves-your-homey) · [Safe diagnostics](#safe-diagnostics)


## Accounts and permissions

Use your normal Homey account with access to manage apps, Flows, settings, and pairing on each Homey. Homesh does not ask for your Homey account password, an OAuth login, or a Homey Web API token. Runtime authorisation between the pair is the Satellite's own token.

Controller's manifest requests **no permissions**. Satellite requests:

| Permission | Why it is present |
| --- | --- |
| `homey:app:com.athom.soundboard` | List and play sounds using the Soundboard app on Satellite. |
| `homey:app:openmindnl.ledcollection` | List and select LED-Ring Collection screensavers on Satellite. |
| `homey:manager:speech-output` | Speak text through Athom speech on Satellite. |


These permissions do not make unavailable hardware work. Optional Soundboard and LED apps must be installed on the **receiving** Homey for their direct cards.

## PIN and token

Satellite generates a **four-digit PIN**, using a random number, and a **256-bit random token** exported as hex. The PIN is used only to obtain the token during pairing or repair. It is not the token itself.

Controller stores the token in its paired device's store and sends it with subsequent requests. Satellite compares the supplied token with its own token. One Satellite token is shared across its paired Controllers; it is not a separate credential per device.

Changing the PIN does not revoke an already issued token. Generating a new token invalidates existing Controllers: repair every paired device afterwards. Keep both values private and never paste them into a forum post, source file, Flow title, screenshot, or example script.

## Network exposure

**Use Homesh only on a trusted LAN.** Pairing and command requests use unencrypted HTTP. The random token authenticates a request; it does not encrypt the connection. Anyone who can observe that traffic may learn the token.

Satellite's app endpoints are declared public at the Homey API layer. Most commands check the Homesh token inside the handler. The online check does not require a token; PIN authorisation necessarily happens before a Controller has one. There is no app-level PIN attempt limit in the checked source.

Do not port-forward these endpoints, publish them through a reverse proxy, or assume a short PIN makes an untrusted shared network safe. Prefer trusted, isolated devices on your home network while still allowing the local discovery traffic the pair needs.

## What leaves your Homey

Named-event values travel to the selected Satellite. They may contain occupancy or sensor data if you choose those tokens.

**Google speech** sends text/language to Google's text-to-speech service through a generated audio URL; no separate Google Services app is needed. Athom speech uses Homey's speech output service. These are not guaranteed offline speech engines.

Satellite downloads the audio URL you supply, so that server sees a request from Satellite. Avoid private download links, access tokens in URLs, or arbitrary untrusted URLs. Local Micro Web Server playback lets you keep the file on your network, but Homesh's file URL is plain HTTP.

## Safe diagnostics

The source logs an authorisation response on Controller and incoming event bodies on Satellite. An event body includes the token and values. Failed PIN attempts can also be logged. Treat diagnostics as sensitive: review/redact logs before sharing publicly; prefer Homey's private diagnostic-report mechanism when requested by the maintainer.

Share app/firmware versions, models, event size/name, direction, and the exact error message. Replace addresses and names where they identify your home. Never send a real token or PIN.

Next: [App Settings](App-Settings) for rotation and [Troubleshooting](Troubleshooting) for repair.
