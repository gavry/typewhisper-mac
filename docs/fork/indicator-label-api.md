# Indicator label API (fork feature)

Branch `feature/indicator-label-api`, based on the `v1.8.3` tag. This is a fork-only change and will not be filed upstream.

## What it does

A local app can show a short label in TypeWhisper's own dictation indicator. The label uses the indicator's style (notch, overlay or minimal) and its theme:

| Indicator state | What the label looks like |
|---|---|
| Idle (also prompt selection or processing) | The indicator stays up and shows only the label: the text as a small capsule chip, with the detail on the right. In notch style on a screen without a notch, this is the regular black 200×32 tab at the top centre. |
| Recording (microphone ready) | The text appears as one more chip after the left-side content, e.g. `● 0:07 [Talk] … waveform`. The timer and waveform stay where they are, and the cap or pill grows wider when it needs to. |
| Preparing microphone, processing, inserting, error | The label is hidden. These states are short and already fill the indicator. It comes back when the indicator is idle again. |
| Appearance settings preview | The label is never shown. |

The text uses the type of the Workflow content (9 pt in notch style), and the detail uses the timer's type (secondary opacity). VoiceOver reads them as "Talk, your turn".

## API

The label routes use the local HTTP API's normal authentication: if the API token is on, send `Authorization: Bearer <token>` or `X-TypeWhisper-API-Token`. Remote Link's allowlist does not include these routes, so paired iPhones can't reach them.

### `PUT /v1/indicator/label`

```json
{"text": "Talk", "detail": "your turn", "ttl": 30, "client_id": "underspeech"}
```

| Field | Rules |
|---|---|
| `text` | Required. Line breaks, tabs and runs of spaces are folded into single spaces. At most 24 characters. |
| `detail` | Optional, at most 40 characters. A blank detail counts as none. |
| `ttl` | Seconds until the label expires, 1 to 3600 (default 30). Send the same PUT again before it runs out to keep the label up (a heartbeat). |
| `client_id` | Optional, 1 to 128 characters. Names the label's owner so that `DELETE` from another client can't remove it. |

The last PUT wins. If a renewal changes only the lifetime, nothing is redrawn.

Response `200`: `{"status":"shown","visible":true,"text":"Talk","detail":"your turn","client_id":"underspeech","expires_in":30}`.
Response `400`: `{"error":{"code":"bad_request","message":"'text' is longer than 24 characters"}}` (and similar for each rule).

### `DELETE /v1/indicator/label[?client_id=underspeech]`

* `200 {"status":"cleared","visible":false}`: the label was removed.
* `200 {"status":"not_shown","visible":false}`: no label was up.
* `409 {"error":{"code":"label_owned_by_another_client",…}}`: the label belongs to a different `client_id`. A `DELETE` without `client_id` always clears the label.

### `GET /v1/indicator/label`

Returns `{"status":"ok","visible":true,"text":…,"detail":…,"client_id":…,"expires_in":12.3}`, or `{"status":"ok","visible":false}` when no label is up.

## Design

* **Only in memory, always with a lifetime.** `IndicatorExternalLabelStore` (`TypeWhisper/Services/IndicatorCoordinator.swift`) keeps one label and its expiry. If a client stops sending heartbeats, its label disappears within `ttl` seconds. Quitting TypeWhisper also drops it, and nothing is written to settings.
* **Visibility.** `IndicatorPresentationState.resolve(…, hasExternalLabel:)` marks the idle state as `showsExternalLabel`.
  * With *Only during activity* (the default), `shouldShow` treats a label as activity.
  * *Always* shows the label in place of the empty idle cap.
  * *Never* keeps the indicator hidden: the user's choice wins over an app's label.
* **Panels.** All three panels observe `$label.map { $0 != nil }`, so they show and hide like they do for a recording. They don't take the mouse, so clicks pass through to the app underneath.
* **Views.** `IndicatorPresentationData` carries `externalLabel`, with the computed properties `idleExternalLabel` and `recordingExternalLabelText`. The shared views `IndicatorExternalLabelChip` and `IndicatorExternalLabelDetail` live in `SharedIndicatorComponents.swift`.
* **Notch width.** The two sides of the cap each get half the width beside the notch. The width with a label therefore comes from the wider side: `NotchIndicatorLayout.externalLabelClosedWidth` and `recordingClosedWidth(…, externalLabelText:)`. Without a label, the existing width functions give exactly what they gave before.
* **No new files in the Xcode project.** The code is added to existing source and test files, so `project.pbxproj` is unchanged and rebasing onto upstream stays simple.

Files changed: `APIHandlers.swift` (`IndicatorLabelAPI`, registered from `APIHandlers.register`), `IndicatorCoordinator.swift`, `NotchIndicatorLayout.swift`, `SharedIndicatorComponents.swift`, the three `*IndicatorPanel.swift` files and the three `*IndicatorView.swift` files.

## Test plan

### Automated

* `TypeWhisperTests/DictationViewModelIndicatorSettingsTests.swift` → `IndicatorExternalLabelTests`:
  * request normalisation and validation;
  * expiry, renewal without a redraw, and a stale expiry being ignored;
  * `client_id` ownership;
  * visibility under each setting;
  * which states show the label;
  * PUT, GET and DELETE handlers, including 400 and 409 responses;
  * the routes are registered and not on Remote Link's allowlist.
* `TypeWhisperTests/NotchIndicatorLayoutTests.swift` → `NotchIndicatorExternalLabelLayoutTests`: the idle cap stays 200 pt without a notch, both sides fit beside a notch, a recording without a label keeps its width, and the chip fits next to the timer and waveform.

Run:

```bash
xcodebuild test -project TypeWhisper.xcodeproj -scheme TypeWhisper -destination 'platform=macOS' \
  -only-testing:TypeWhisperTests/IndicatorExternalLabelTests \
  -only-testing:TypeWhisperTests/NotchIndicatorExternalLabelLayoutTests \
  -only-testing:TypeWhisperTests/NotchIndicatorLayoutTests \
  -only-testing:TypeWhisperTests/DictationViewModelIndicatorSettingsTests \
  CODE_SIGN_IDENTITY="-" CODE_SIGNING_REQUIRED=NO CODE_SIGNING_ALLOWED=NO
```

### Manual (Debug build, upstream TypeWhisper quit first so port 8978 is free)

Use these settings: Appearance → Indicator Style = Notch, Visibility = Only during activity, Left Side = Timer, Right Side = Waveform. Then run:

```bash
TW_DIR="$HOME/Library/Application Support/TypeWhisper-Dev"   # the Debug build's folder
TW_TOKEN=$(python3 -I -c 'import json,sys;print(json.load(open(sys.argv[1]+"/api-discovery.json"))["token"])' "$TW_DIR")
tw() { curl -s -H "Authorization: Bearer $TW_TOKEN" -H 'Content-Type: application/json' "$@"; echo; }
tw -X PUT http://127.0.0.1:8978/v1/indicator/label -d '{"text":"Talk","detail":"your turn","ttl":15,"client_id":"test"}'
```

1. **Idle tab.** A black tab appears at the top centre showing `[Talk] … your turn`. On a screen without a notch it is 200×32. Clicks under it reach the app below.
2. **Expiry.** Wait 15 s without sending anything: the tab retracts on its own.
3. **Heartbeat.** Send the PUT again every 10 s for a minute: the tab stays up and doesn't flicker or redraw.
4. **Recording.** Start a dictation. The cap shows `● 0:03 [Talk]` on the left and the waveform on the right, the timer keeps counting, and nothing overlaps. Stop: processing and insertion look as they do upstream, and the idle tab returns afterwards.
5. **Ownership.** `tw -X DELETE 'http://127.0.0.1:8978/v1/indicator/label?client_id=other'` returns 409 and the tab stays. `…?client_id=test` returns 200 and the tab retracts.
6. **Errors.** A body with 25 characters of text, `ttl` 0, or no `text` returns 400, and nothing shows.
7. **Styles.** Repeat 1 and 4 with Overlay (top and bottom), Minimal, each theme (Classic, Light, Glass), and on a MacBook's built-in notch screen (chip in the left ear, detail in the right).
8. **Visibility.** With *Never*, a PUT returns 200 but nothing shows. With *Always*, the label replaces the empty idle cap.
9. **Auth.** Without the token header, every route returns 401.

## Running the fork: costs and recommendation

The **Debug** configuration has its own identity:

* bundle ID `com.typewhisper.mac.dev`;
* data folder `~/Library/Application Support/TypeWhisper-Dev`;
* keychain prefix `com.typewhisper.mac.dev.apikey.`.

This means a Debug build never touches the installed app's settings, history, API keys or permissions. It also starts empty: it asks for microphone and Accessibility permission for itself, and it has no Scribe key or workflows until they are set up in it. It uses API port 8978 by default, so only one of the two apps can run at a time.

Replacing `/Applications/TypeWhisper.app` (`com.typewhisper.mac`, team `2D8ALY3LCL`) with a **Release** build of the fork costs the following:

* **Permissions.** A new code signature means macOS asks again for microphone, Accessibility and any other privacy permissions.
* **Keychain.** Keychain items for provider API keys can be tied to the old signature. Expect access prompts, or having to enter the keys again.
* **Updates.** Sparkle checks `typewhisper.github.io/…/appcast.xml` with upstream's EdDSA key. It would offer upstream updates and overwrite the fork, so the fork's `Info.plist` needs `SUEnableAutomaticChecks` set to false (or the feed removed) before switching.
* **Shared containers.** `APP_GROUP_ID` is `$(DEVELOPMENT_TEAM).com.typewhisper.mac`. A build signed with a different team, or ad hoc, gets a different app group container, so widgets and data shared through the group don't follow. Settings in the `com.typewhisper.mac` defaults domain and `~/Library/Application Support/TypeWhisper` *are* shared with the upstream app, because the bundle ID is the same.
* **Maintenance.** Each upstream release has to be rebased and rebuilt by hand. Building also needs Xcode, which this Mac currently doesn't have (only Command Line Tools).

**Recommendation.** Don't switch the daily app yet.

1. Once Xcode is installed, build the Debug configuration into a scratch DerivedData folder. Quit upstream TypeWhisper and run the Debug build for the manual test plan. Nothing in the installed app changes.
2. Switch only if the result is clearly better than the current workaround (a "Talk" workflow on the left side plus the listener's look-alike tab):
   * build Release signed with your own Apple Development certificate, with Sparkle checks off;
   * keep the original app as a backup (move it to the Trash, don't delete it);
   * re-grant the permissions once.
3. Otherwise stay on upstream. The listener keeps working unchanged either way.
