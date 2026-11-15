[Home](Home)

# Community and verified sources

**Contents:** [Current source](#current-source) · [Shared Homesh topic](#shared-homesh-topic) · [Useful outside discussions](#useful-outside-discussions) · [Integration links](#integration-links) · [What is not verified](#what-is-not-verified)


## Current source

Reviewed on **15 November 2026**, against the checked-in 1.0.0 app:

- [Controller manifest](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/.homeycompose/app.json) and [Satellite manifest](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/blob/49c2fd0/.homeycompose/app.json): compatibility, permissions, endpoint declarations.
- [Satellite device definition](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/drivers/satellite/driver.compose.json): pairing, repair, Language and available controls.
- [Controller driver](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/drivers/satellite/driver.js): action listeners, requests, name pickers, repair and timeout handling.
- [Controller device](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/drivers/satellite/device.js): address and token storage.
- [Satellite app](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/blob/49c2fd0/app.js): credential generation, saved events and trigger matching.
- [Satellite API handlers](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/blob/49c2fd0/api.js): authorisation and receiving requests.
- [Satellite audio converter](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/blob/49c2fd0/lib/MusicUrlConverter.js): actual media size/content-type checks.
- [Controller settings UI](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/blob/3ef947b/settings/index.html) and [Satellite settings UI](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/blob/49c2fd0/settings/index.html): visible app settings and save controls.
- Flow inventories are verified against each app's Compose Flow JSON and composed root manifest, not the old six-card forum screenshot.

## Shared Homesh topic

[Topic 70369](https://community.homey.app/t/70369) is the shared Controller/Satellite discussion. Arie J. Godschalk's introduction explains the original speaker/LED use case and using a receiving Flow for other apps. Johan Bendz is credited for the app imagery.

- [Discovery advice](https://community.homey.app/t/70369/9) mentions `_homey._tcp`; the Compose discovery strategy uses this service.
- [Two-way role example](https://community.homey.app/t/70369/115) fits the current source: pair independently in each direction.
- [Wrong-trigger discussion](https://community.homey.app/t/70369/142) is useful: an Advanced Triggers card is not a Homesh Satellite event.
- [Historical reverse-direction fix](https://community.homey.app/t/70369/166) shows why old version reports must not be treated as current restrictions.
- [Restart repair issue](https://community.homey.app/t/70369/315), [SHS port discussion](https://community.homey.app/t/70369/324), and [recent restart report](https://community.homey.app/t/70369/339) inform troubleshooting, not guaranteed fixes.
- [GitHub move announcement](https://community.homey.app/t/70369/338) preserves the current shared issue destination.

## Useful outside discussions

| Discussion | What to take from it |
| --- | --- |
| [Splitting work across two Homeys](https://community.homey.app/t/109110/4) | Peter Kawa explains installing both roles for two-way Flow calls. The thread distinguishes this from device sharing; Homesh does not mirror devices. |
| [Zigbee value in another building](https://community.homey.app/t/74457/4) | The maintainer confirms remote Flow control on the same LAN. Send values through events; do not mistake this for joining radio meshes. |
| [2019 speech from 2023](https://community.homey.app/t/145377/2) | A practical local speech/Flow use case. The listed HomeyLink/webhook alternatives are separate integrations, not Homesh settings. |
| [Mi.Light Flow exchange example](https://community.homey.app/t/68981/77) | Robinjo describes sending on/off and brightness to a working local Mi.Light installation. Its imported Flows and SDK2 claims are historical; the Wiki examples use current Homesh cards and your own working device actions. |
| [Discovery ENODATA report](https://community.homey.app/t/80024/2) | The maintainer reported a fix in May 2023; check versions before following old network workarounds. |
| [LED-Ring Collection topic](https://community.homey.app/t/44946) | Explicitly excludes Homey Pro 2023; an available Homesh card cannot override this hardware/app limitation. |


Forum searches covered the app name, both app IDs, and related speaker usage. Public search rate-limited part of the ID/feature follow-up; useful outside-topic references were also followed from topic 70369's incoming links. No claim of an exhaustive forum search is made.

## Integration links

- [Soundboard](https://homey.app/nl-nl/app/com.athom.soundboard/Soundboard/) for the Satellite's direct sound picker.
- [LED-Ring Collection](https://homey.app/nl-nl/app/openmindnl.ledcollection/LED-Ring-collectie/) for supported older rings.
- [Google Services discussion](https://community.homey.app/t/43257) explains audio-URL workflows. Homesh's built-in Google speech does not require that app.
- [Music URL Converter discussion](https://community.homey.app/t/43546) supplies background and distinguishes large MP3 playback from the 900 KB WAV limit. Homesh embeds a converter with its own current checks; don't copy the Homesh introduction's broader “large WAV” wording.
- [FTP Client discussion](https://community.homey.app/t/70876) and [Universal Media Player discussion](https://community.homey.app/t/43450) are useful audio-workflow background, not additional Homesh cards.
- [Homey's webhook guide](https://support.homey.app/hc/en-us/articles/18292876827548-Using-Webhooks-with-Homey) describes an alternative to named Homesh events, not an endpoint you need to call for this setup.

## What is not verified

No live devices, credentials, accounts, or hardware settings were used for this documentation. Software declarations and behavior are source-verified, while model-specific playback, App Store installation, and SHS recovery need testing on your own systems. The old thread's roadmap (future tile controls, radio sharing, or model filtering) is not implemented functionality.

See [Features and limitations](Features-and-Limitations) for source-visible caveats.
