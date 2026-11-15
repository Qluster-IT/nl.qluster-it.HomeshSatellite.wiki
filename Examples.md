[Home](Home)

# Practical examples

**Contents:** [Start with the small test](#start-with-the-small-test) · [Control a local lamp remotely](#control-a-local-lamp-remotely) · [Speech on an older Homey](#speech-on-an-older-homey) · [Local file playback](#local-file-playback) · [Send sensor values back](#send-sensor-values-back) · [Trade-offs and safe testing](#trade-offs-and-safe-testing)


## Start with the small test

[Receive your first event](Examples-Receive-Event) and [build the sending Flow](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/wiki/Examples-Send-Event). Confirm one changed text value arrives before adding device actions.

## Control a local lamp remotely

This adapts [Robinjo's Mi.Light example](https://community.homey.app/t/68981/77) without importing old app/card identifiers. **Before you start:** your lamp app and its on/off/brightness actions must already work on the receiving Homey; Homesh does not guarantee today's Mi.Light model/app availability.

1. On Satellite, create a 1/1/1 **This Flowcard started** event named `OfficeLamp`.
2. Use the trigger's **Yes/No 1** in a boolean/Logic condition. On the Yes route, execute the local lamp **turn on** action; on the No route, **turn off**.
3. On the Yes route, connect **Number 1** to that lamp's dim/brightness action. If its dim argument is 0–1, send `0.4` for 40%. If it is 0–100, use `40`; follow your lamp card's actual range.
4. On Controller, send event `OfficeLamp` with Text 1 `Office`, Number 1 `0.4` (for the 0–1 example), and Yes/No 1 **Yes**.
5. Expect the **receiving** lamp to turn on at 40%. Send **No** and expect it to turn off.

For a standard Flow, create two receiving Flows with the same event name, one gated by Yes/No 1 true and one by false. For Advanced Flow, use a true/false branch. Order turn-on before dim if your lamp requires it.

This does not update a virtual tile on Controller when someone changes the lamp locally. Do not echo brightness updates in both directions without a loop guard. The historical example's SDK2/import tooling and colour restrictions were properties of that installation, not current Homesh features.

## Speech on an older Homey

**Before you start:** the receiving Homey must support speech and its local speech action must already work. Follow [Compatibility](Compatibility). You have two approaches:

- **Direct Controller card:** select the paired device and **Start TTS (Athom)**, text `Please check the front door`. Expect speech on Satellite, but inspect it directly: the sending listener does not await remote completion.
- **Receiving Flow:** create `SpeakNotice` as a Satellite 1/1/1 event and connect **Text 1** to the receiving Homey's own speech action. Send the message with Controller's matching Start Flowcard. This separates transport testing from the local speech engine.

For Google speech, use Controller's **Start TTS (Google)** and set the device's **Language** first. Use a short, non-sensitive text under 200 characters. Google needs internet access and receives that text. You do not need to install the separate Google Services app.

**Expected result:** the selected receiving speaker speaks the new message. Do not expect Pro 2023 or a server to acquire a built-in speaker.

## Local file playback

**Before you start:** run Micro Web Server on the **Controller Homey**, with an audio-capable Satellite that can reach it. Put a short known-good MP3 (advertised size at most 15 MB) or WAV (at most 900,000 bytes) on that server. Check it returns an accepted [audio content type](Features-and-Limitations#audio-and-screensavers).

1. Leave Controller **Ftp Port** at `5081`, unless your server's FTP browse port differs.
2. Use **Play Controller's Micro Web Server sound**, choose the paired Satellite and select an actual file in the browser.
3. The listener requests the file from Controller's **HTTP port 5080** on Satellite. Changing FTP does not change that HTTP URL.
4. Run once and confirm the selected file plays on the receiving Homey.

There is no username/password/host override in Homesh's browser. If your server setup requires credentials, or runs HTTP on a different port, this direct file card is not a configurable workaround. Use a receiving Flow with your own working local media app instead.

The generic **Play URL** card has a source-visible missing-method limitation; do not use it as proof that the file or URL server is broken. See [the card reference](Flows) and [troubleshooting](Troubleshooting#url-playback-fails).

## Send sensor values back

**Before you start:** for B → A after establishing A → B, install **Controller on B** and **Satellite on A**, then pair B's new **Homey (Satellite)** target for A.

1. On A, create a Satellite **1/1/1** receiving event `FromOfficeSensor`.
2. On B, use a local sensor's temperature-changed trigger.
3. Connect its numeric temperature token to **Number 1** of B's Controller **Start Flowcard** action for A. Set the name `FromOfficeSensor`, Text 1 `Office`, and Yes/No 1 **Yes**.
4. On A, connect receiving **Number 1** to a local numeric Logic variable and **Text 1** to a notification.
5. Expect a new sensor reading on B to update A's variable. A does not gain a mirrored sensor device.

Do not trigger a return event from that same variable update, or you can create a loop. Independent role pairs and directional names are easier to diagnose.

## Trade-offs and safe testing

Named events let the receiving Homey use any working local app without Homesh implementing that app. Direct speech/sound/LED cards are quicker to configure but depend on specific receiving APIs and hardware. Sending both roles doubles pairing/maintenance and requires deliberate loop avoidance.

Audio downloads use memory on Satellite and may need internet access; local file hosting keeps the file on the LAN but still uses HTTP. A request success is not a remote-action result. Test with notifications or a harmless lamp, not alarms, locks, destructive actions or safety-critical equipment.

Next: [Flows](Flows), [features and limits](Features-and-Limitations), or [troubleshooting](Troubleshooting).
