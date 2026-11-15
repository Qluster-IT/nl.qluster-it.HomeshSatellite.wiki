[Home](Home)

# Troubleshooting

**Contents:** [No Satellite in the list](#no-satellite-in-the-list) · [PIN rejected or Unauthorized](#pin-rejected-or-unauthorized) · [No Response after a restart](#no-response-after-a-restart) · [Trigger name missing](#trigger-name-missing) · [Wrong Flow or missing tokens](#wrong-flow-or-missing-tokens) · [No sound or LED effect](#no-sound-or-led-effect) · [URL playback fails](#url-playback-fails) · [Self-Hosted Server refuses the connection](#self-hosted-server-refuses-the-connection) · [Text with accents fails](#text-with-accents-fails) · [Ask for help](#ask-for-help)


Start with the [small named-event test](Examples). It separates network/authentication problems from missing speaker hardware or an optional app.

## No Satellite in the list

**Likely causes:** Satellite is stopped, local discovery is blocked, or the HTTP online probe cannot reach it.

1. Check that Homesh Satellite is installed and running on the intended receiving Homey.
2. Confirm both Homeys are on the same LAN and neither is isolated on guest Wi-Fi.
3. Check Homey's network connection before changing Homesh settings. mDNS `_homey._tcp` announcements and the local HTTP route must both work.
4. Reopen pairing after the network is stable; the pairing list is collected when the session starts.
5. If you see historical `query AAAA ENODATA undefined`, compare installed app versions first. [The maintainer reported a fix in 2023](https://community.homey.app/t/80024/2). Do not disable IPv6 globally based on that old symptom.

**Confirm:** the correct Homey name appears and accepts its own Satellite PIN.

## PIN rejected or Unauthorized

**Likely causes:** PIN belongs to the wrong Homey, a leading zero was omitted, or the token changed.

1. Open **Satellite App Settings on the target Homey** and check its current four-digit PIN privately.
2. Enter all four digits. The pairing handler joins them into a string, so keep leading zeros.
3. For `Unauthorized`, use the existing Controller device's **Repair** option and enter that PIN. Do not delete the device first: deletion can break its Flow references.
4. If you rotated the Satellite token, repair every Controller device connected to that Satellite.

**Confirm:** run the named-event test again. Changing only the PIN does not revoke or fix an existing token.

## No Response after a restart

**Likely causes:** stale network/discovery state, a changed address, or the reported restart recovery issue.

1. Check that both Homeys and both apps are back online.
2. Check the router's address leases; a reservation may make addresses more predictable but is not a proven universal fix.
3. Try reopening the Flow picker and retry the small event.
4. Restart the affected app only after noting the symptom. If it still fails, repair with the current target PIN.
5. If repair fixes it until the next reboot, report that repeatable pattern. [Router restart reports](https://community.homey.app/t/70369/315) and [SHS restart reports](https://community.homey.app/t/70369/339) exist; restarting was not sufficient in every report.

**Confirm:** test after another normal restart. There is no Homesh Flow card for automated repair. Avoid repeatedly regenerating tokens as a first response.

## Trigger name missing

**Likely causes:** wrong app trigger, unsaved Flow, wrong card size, or wrong Satellite device.

1. On Satellite, add **Homesh Satellite → This Flowcard started**, not Advanced Triggers.
2. Enter `WikiCheck` in **Triggername** and save/enable the Flow.
3. On Controller, pick the correct Satellite device and **1/1/1** Start Flowcard variant.
4. Reopen its name picker. It fetches saved Homesh events of that same size.
5. If necessary, leave the picker empty and put `WikiCheck` in **Tag**. This bypasses name selection, not authentication or matching.

**Confirm:** the receiving Flow runs. Spaces were reported as problematic historically; current handlers compare strings rather than strip spaces. Use a simple ASCII name for diagnosis, not as a claim that spaces are universally unsupported.

## Wrong Flow or missing tokens

**Likely causes:** duplicate event names, wrong size/case, using a Flow's title rather than Triggername, or picking a global tag instead of a trigger token.

1. Use unique, case-matching Triggernames and matching card sizes.
2. Save the receiving Flow, then inspect tokens attached to that **When** card.
3. Connect **Text 1** to a text argument, **Number 1** to a numeric argument, and **Yes/No 1** to a boolean condition/value. They are local event tokens, not automatically shared global variables.
4. Check whether an unused input became empty text, zero, or false on Controller.
5. If several receiving Flows share a name, each may run. Rename one and retest.

**Confirm:** send a changed value and see that exact new value in the intended receiving action. Advanced Flow licensing/editor behavior is Homey's, not a new Homesh token feature.

## No sound or LED effect

**Likely causes:** unsupported receiving hardware, missing optional app, or a sending speech card that completed before the remote request.

1. Confirm the receiving Homey supports the feature in [Compatibility](Compatibility).
2. Test the sound/speech/screensaver locally on that Homey first.
3. Install/check **Soundboard** or **LED-Ring Collection** on Satellite, not Controller.
4. Select a real autocomplete item; typed display text alone is not a file or screensaver object.
5. For Google, use a short message under 200 characters, check the device's Language setting, and check internet access.

**Confirm:** the receiving Homey actually speaks/plays/changes effect. A green sending card is not an audio confirmation.

## URL playback fails

**Likely causes:** the known Controller missing-method path, inaccessible URL, unsupported content type, oversized file, or a runtime converter error.

1. Check whether Controller logs a missing `playUrl` method before changing the media file.
2. If using a receiving Flow/local audio app or Micro Web Server path, confirm Satellite can reach the audio server.
3. Check the response is audio, not a login page. Use [the current media limits](Features-and-Limitations#audio-and-screensavers).
4. For Micro Web Server, select a **file**, not a directory. Its HTTP delivery port is fixed to **5080**; the Controller app's FTP setting changes browsing only.
5. If an error mentions `global.gc`, or MP3 conversion appears successful but silent, include that in a report instead of endlessly repairing the device.

**Confirm:** play a short known-good file locally, then through the chosen receiving path.

## Self-Hosted Server refuses the connection

**Likely causes:** a discovered address without the correct service port, an unavailable route, or an unverified SHS setup.

If you see `ECONNREFUSED ...:80`, note which machine is Controller. The current app does not offer a control-port setting. **Ftp Port is unrelated.** Do not repurpose it or expose HTTP externally.

[Read the SHS limitations](Compatibility#self-hosted-server). Compare the server's actual listening address/port with the error and report the mismatch. Historical Docker port edits are not a verified fix and are not a required setup step.

**Confirm:** the first named-event test succeeds in the failing direction and after a restart.

## Text with accents fails

**Likely cause:** Controller's HTTP Content-Length calculation does not count UTF-8 bytes.

Retest the same event with short ASCII text. If ASCII works and otherwise identical accented/non-ASCII text does not, preserve that minimal comparison for the issue report. Do not change your Homey language or PIN as a workaround.

**Confirm:** test both payloads after any future app update.

## Ask for help

Use [the shared Homesh issue tracker](https://github.com/Qluster-IT/nl.qluster-it.HomeshController/issues) or [topic 70369](https://community.homey.app/t/70369). Include both models, firmware/app versions, request direction, exact card variant, safe example values, expected/actual result, and whether repair helps. Follow [safe diagnostics](Security-and-Privacy#safe-diagnostics); redact tokens and PINs.
