[Home](Home)

# Local protocol and safe payload example

**Contents:** [Use pairing first](#use-pairing-first) · [Request sequence](#request-sequence) · [Receiving endpoints](#receiving-endpoints) · [Named-event payload](#named-event-payload) · [Offline JavaScript example](#offline-javascript-example) · [Response and diagnostic limits](#response-and-diagnostic-limits)


## Use pairing first

You do not need an API script for normal use. [Pairing](Getting-Started) and [Flow cards](Flows) are the supported reader journey. This advanced reference explains what travels between the apps so you can recognise a mismatch in a private diagnostic report.

These are **Satellite app endpoints**, not Homey account API calls. They are public routes at the Homey layer, with Homesh's PIN/token checks inside the handlers. Do not expose them outside your trusted network.

## Request sequence

1. Controller reads Homey's `_homey._tcp` mDNS discovery results and uses the announced Homey name, ID and address.
2. It probes the Satellite online route over HTTP.
3. Pairing sends the four-digit PIN string to `getAuthorization`. If it matches, Satellite returns its token; Controller stores it privately with the device.
4. A card sends a JSON body with that token to the receiving operation.
5. Satellite validates the token, invokes the local operation and returns its response. Name pickers fetch saved Homesh events for one size, not all local Flows.

No cloud relay, Homey Web API personal token, or cross-account password exchange is in this path. Homesh's handlers have no same-owner-account comparison; you still need legitimate management access to each Homey for installation and setup.

## Receiving endpoints

The manifest declares these **POST** paths beneath `/api/app/nl.qluster-it.HomeshSatellite`. Routes other than authorisation/online require the current Satellite token in the JSON body.

| Path | Purpose and body fields |
| --- | --- |
| `/getauthorization/` | `pincode` string → `{ token }` when correct; false when it does not match. |
| `/isOnline/` | Online probe; returns true without a token. Controller spells the request `/isonline/`; preserve the implementation spelling when diagnosing a route error. |
| `/startflow/` | `token`, `name`, `targetName`, counts and positional text/number/boolean values → invokes the matching trigger card. |
| `/getFlowEventNames/` | `token`, `query`, `targetName` → matching saved event-name objects for that size. |
| `/playUrl/` | `token`, `url` → download/convert/play via the receiving audio converter. |
| `/sayAthom/` | `token`, `text` → receiving Homey speech output. |
| `/getSoundboards/` | `token` → Soundboard items from the receiving app. |
| `/playSoundboard/` | `token`, `file` object with `id` → Soundboard play operation. |
| `/getScreensavers/` | `token` → LED-Ring Collection selection objects. |
| `/setScreensaver/` | `token`, `screensaver` object with `id` and supported `uri` → LED-Ring Collection effect. |


The Controller uses operation names such as `startFlow` in its request URL while the manifest declares `/startflow/`. The Wiki records both rather than assuming case/port behavior in a different server environment.

## Named-event payload

This is a **redacted illustration**, not a paste-ready credential or a command to execute. A normal 1/1/1 Controller card builds the size/count fields and adds the stored token automatically:

```json
{
  "token": "<REDACTED_SATELLITE_TOKEN>",
  "name": "WikiCheck",
  "targetName": "text1_number1_boolean1",
  "textCount": 1,
  "numberCount": 1,
  "booleanCount": 1,
  "text1": "Hello office",
  "number1": 42,
  "boolean1": true
}
```

For 5/5/5 and 10/10/10, the suffix/counts and positional values must match the receiving trigger size. Numbers are numbers and boolean values are `true`/`false`, not text such as `"Yes"`.

## Offline JavaScript example

Run this **standalone Node.js** snippet locally if you want to inspect a safe example body. It needs no package install, no Homey connection and no credentials. Save it as a local JavaScript file and run `node your-file.js`. It does not send a request.

```javascript
const name = 'WikiCheck';
const text1 = 'Hello office';
const number1 = 42;
const boolean1 = true;

if (!name || !Number.isFinite(number1)) {
  throw new Error('Check the event name and number');
}

const body = {
  name,
  targetName: 'text1_number1_boolean1',
  textCount: 1,
  numberCount: 1,
  booleanCount: 1,
  text1,
  number1,
  boolean1,
};

console.log(JSON.stringify(body, null, 2));
```

**Expected result:** printed JSON with `WikiCheck`, `Hello office`, numeric `42` and boolean `true`. There is deliberately no token. Use these values in [the Flow example](Examples), not a manually constructed request; pairing supplies private authorisation.

## Response and diagnostic limits

Most receiving command handlers catch errors and return an object with `__error__`; Controller converts that into a failed action request. The online endpoint is not a credential check. The HTTP helper has a 10-second timeout and can parse an empty successful response as true.

Speech listeners do not wait for their remote request. Start Flowcard waits for the trigger API response, not for a return value from all receiving Flow actions. Current media conversion can swallow playback failures.

Inspect models, addresses/service ports, endpoint operation, name/size and value types privately. Never post a captured raw event body or authorisation response: the source can log credentials. See [safe diagnostics](Security-and-Privacy#safe-diagnostics) and [current source](Community-and-Sources).
