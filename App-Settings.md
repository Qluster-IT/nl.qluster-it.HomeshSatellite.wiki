[Home](Home)

# App Settings

**Contents:** [Open settings](#open-settings) · [Pincode](#pincode) · [Token](#token) · [Rotate safely](#rotate-safely) · [No device settings](#no-device-settings)


## Open settings

On the **receiving Homey**, open Homey's app management, select **Homesh Satellite**, and open settings. Use your normal account access to that Homey. You do not need a separate Homesh account.

## Pincode

| Control | Purpose and default |
| --- | --- |
| **Pincode** (`pincode`) | A random **four-digit string** is created at startup if missing/empty. Keep all four digits, including leading zeros. Used for Controller pairing and repair only. |
| **Update pincode** | Saves the edited four-digit value. The app picks up the new PIN on the settings change; no restart is required. |


Enter exactly four digits before using **Update pincode**. Do not copy any example PIN from a forum; use your own current value. Pairing compares the PIN string exactly.

Changing the PIN affects future pairing/repair. **It does not revoke a token already held by a Controller.**

## Token

| Control | Purpose and default |
| --- | --- |
| **Token** (`token`) | Displayed authorisation token. If absent/empty, Satellite generates a random 256-bit key and exports it as hex. There is no fixed default to type. Keep it private. |
| **Generate a new Token** | Sets the stored token to null; the app generates a replacement and the settings view reloads the displayed value. Existing Controllers must be repaired. |


This is an app-specific token, not a Homey account/API token. You do not paste it into Flow cards; normal pairing passes it to Controller automatically.

## Rotate safely

**Warning:** generating a new token breaks existing authorisation for every Controller that targets this Satellite.

1. Note which paired Controller devices use this Homey.
2. Generate a new token only when you intend to revoke old authorisation or troubleshoot a confirmed credential issue.
3. Keep the new value private. Read the current PIN privately.
4. Use **Repair** on each existing Controller **Homey (Satellite)** device and enter this PIN.
5. Run [the receiving test](Examples-Receive-Event) after repair, including the reverse direction if you use both roles.

Changing a single PIN is not token rotation. Restarting is not supposed to generate a new token while a valid stored token exists.

## No device settings

Satellite has no device drivers/settings. Controller's Language and FTP browsing controls are not configured here. See [Devices](Devices) and [Security and privacy](Security-and-Privacy).

Next: [Prepare a receiving Flow](Getting-Started#create-the-receiving-flow).
