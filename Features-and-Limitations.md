[Home](Home)

# Features and limitations

**Contents:** [Named events](#named-events) · [Device and network boundaries](#device-and-network-boundaries) · [Audio and screensavers](#audio-and-screensavers) · [Success is not confirmation](#success-is-not-confirmation) · [Current source limitations](#current-source-limitations)


## Named events

You create a **This Flowcard started** trigger on Satellite. The **Triggername** field is your event name, not the Flow's display name. Controller's matching **Start Flowcard** action sends that name and values. Saved Satellite cards populate the name picker.

There are three sizes: **1, 5, or 10 texts**, the same count of numbers, and the same count of yes/no values. Each pair carries 3, 15, or 30 positional values. Match sizes exactly. The current UI has no mixed-size, overload, or debounce option.

Name matching at execution is exact and case-sensitive. Name search in the picker is case-insensitive. A selected name takes priority over the optional **Tag** (`namebytag`) name. For a dynamic name, leave the name picker empty and fill Tag. Undefined values are filled by Controller with empty text, zero, and false.

Multiple saved receiving Flows with the same name and size can all match the event. Use a unique name if you want one destination. An empty destination list is not a list of all Homey's Flows: only saved Homesh Satellite triggers of the requested size are exposed. Advanced Triggers is a different app and does not populate this list.

## Device and network boundaries

Controller adds one device type, **Homey (Satellite)**, with no on/off, sensor, or speaker-control capabilities. Satellite adds no devices. The tile is a request target, not a mirror of all remote devices.

Each Homey keeps its own apps, settings, tokens, and radio networks. Homesh does not share Zigbee networks, extend radio range by itself, migrate installations, or synchronise device states. You may send a sensor token as an event value and use it in a receiving Flow, but that does not create a remote sensor tile.

If you are splitting an existing installation, follow Homey's migration/network guidance first. Homesh pairing does not make duplicate restored Zigbee identities safe.

## Audio and screensavers

Controller offers Google speech, Athom speech, Soundboard sounds, URL audio, Micro Web Server audio, and LED-Ring Collection screensavers. Check [Compatibility](Compatibility) and the individual [card references](Flows) before using them.

Satellite's URL converter accepts exact audio content types and buffers the download:

| Media | Current checks |
| --- | --- |
| WAV | `audio/wave`, `audio/wav`, `audio/x-wav`, or `audio/x-wave`; advertised size and downloaded buffer must be at most **900,000 bytes**. |
| MP3 | `audio/mpeg` or `audio/mp3`; advertised Content-Length must be at most **15,000,000 bytes**. Larger-than-900,000-byte buffers are split for playback. |


Missing or inaccurate Content-Length is not a dependable way to bypass limits. The server must return a real audio file, not a login page, HTML player, or unsupported media type. There is no generic streaming-radio support or stop/volume Flow card. Segments are scheduled using estimated duration; a new URL request clears the existing segment timer, not a guaranteed clean stop of current playback.

## Success is not confirmation

Controller **Start Flowcard** waits for the Satellite trigger API response. That is not a return-value channel from the remote Flow's actions and is not proof that the lamp, speaker, or appliance completed a task.

Google and Athom speech listeners start their network request without awaiting its completion. A successful sending card may precede a remote error. Inspect the receiving Homey and its Flow history when testing.

## Current source limitations

This Wiki documents the checked-in **1.0.0** source, not promises from the 2022 development thread:

- Controller's **Play URL** listener calls `this.playUrl(args)`, but its driver defines no such method. This path can fail before reaching Satellite. A receiving Flow using its own supported audio app is a practical alternative.
- Google speech checks for at most 200 characters, but its overlength branch returns an Error object rather than rejecting normally. Keep text under that limit and confirm audio on Satellite.
- Some MP3 playback errors are caught without being rethrown. Download/conversion success does not guarantee audible output.
- The converter calls `global.gc()`. Availability depends on the Homey runtime; a garbage-collection error in logs is a runtime/source issue, not a pairing-PIN problem.
- Controller has a 10-second HTTP request timeout, not an automatic retry/queue or recovery Flow card.
- Its HTTP helper uses JavaScript string length for Content-Length instead of UTF-8 byte length. Non-ASCII payloads may expose a transport defect; if plain ASCII succeeds but accented text fails, report that distinction.
- Discovery address changes update the stored address, but the device callbacks do not perform a connection test or automatically prove the target is available.

No runtime fixes were made as part of writing this Wiki. Report a reproducible problem through [the shared issue tracker](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/issues).
