# API_LEVEL and devices

`API_LEVEL` is the compatibility contract. Target it, not a watch model. A package installs only on firmware whose API_LEVEL is greater than or equal to `app.json.runtime.apiVersion.minVersion`.

```json
"runtime": { "apiVersion": { "minVersion": "3.6", "compatible": "3.6", "target": "3.6" } }
```

- `minVersion` is the install floor. It is the only field that changes device eligibility.
- `compatible` and `target` are build metadata. Keep them at the same level unless the SDK tells you otherwise.
- Compare API_LEVEL as two integers, not as a float. `4.10` is greater than `4.4`, and `3.10` is greater than `3.6`.
- APIs are additive. An API marked 4.2 does not exist on 4.0 firmware. Guard it or raise `minVersion`.
- Choose the lowest floor that covers the features you use. A higher floor removes older watches from the listing for no benefit.

## Feature floors

| API_LEVEL | What it unlocks |
|---|---|
| 2.0 | `App` / `Page`, `createWidget`, core widgets, `@zos/router`, `@zos/ble`, `setTimeout` / `setInterval`, `createModal`, `showToast`, `getDeviceInfo`, `QRCODE`, SecondaryWidget / Shortcut Cards |
| 3.0 | `LocalStorage`, `Recorder` (`@zos/media`), `TransferFile`, `requestPermission` / `queryPermission`, App Service, System Events, `ShareLocalStorage`, `@zos/display.getSettings` |
| 3.5 | Workout Extension, button custom fonts, extended `createModal`, `scrollTo` animation, `setScrollMode` bounce, widget animation callbacks, `Screen.getLight`, `Buzzer`, `Vibrator` scenes, `SystemSounds`, `Time.onPerHourEnd`, BLE scan timeout |
| 3.6 | Workout Extension quick-start floor, `createModal` title/subtitle/text/icon fields, ZML 0.0.28+ |
| 4.0 | Flex layout (`VIRTUAL_CONTAINER` and layout properties), widget getter/setter, `SYSTEM_KEYBOARD`, filled CHECKBOX / RADIO, Compass frequency, Geolocation privacy status, `getPerformance`, `bufferToString` / `stringToBuffer`, `createSysTimer` |
| 4.2 | Custom Keyboard Widget, `Player.seek`, Workout track navigation and HR zones, `getDeviceInfo().uuid` |
| 5.0 | `LIST_VIEW`, `valueToBuffer` / `bufferToValue`, `cborEncode` / `cborDecode`, `getRandomValues`, `getDataDiskInfo` |

The docs pages:

- 4.0: https://docs.zepp.com/docs/guides/version-info/new-features-40/
- 4.2: https://docs.zepp.com/docs/guides/version-info/new-features-42/
- 5.0: https://docs.zepp.com/docs/guides/version-info/new-features-50/
- Compatibility rules: https://docs.zepp.com/docs/guides/framework/device/compatibility/

## Current devices

The official table is the source of truth: https://docs.zepp.com/docs/reference/related-resources/device-list/

As of late 2026, the current tiers look like this:

| Device | API_LEVEL | Zepp OS | Screen | Notes |
|---|---|---|---|---|
| Amazfit Balance 3 | 4.4 | 5.0 | Round 480 x 480 | |
| Amazfit Balance Ultra | 4.4 | 5.0 | Round 480 x 480 | |
| Amazfit Bip Max | 4.4 | 5.0 | Square 432 x 514 | Special `w432-s` adaptation, see `device-app.md` |
| Amazfit Cheetah 2 Ultra | 4.3 | 5.0 | Round 480 x 480 | |
| Amazfit Cheetah 2 Pro | 4.3 | 5.0 | Round 466 x 466 | |
| Amazfit Bip 6 | 4.2 | 5.0 | Square 390 x 450 | SecondaryWidget supported |
| Amazfit Active 2 (Square) | 4.2 | 5.0 | Square 390 x 450 | SecondaryWidget supported |
| Amazfit Active 2 (Round) | 4.2 | 5.0 | Round 466 x 466 | SecondaryWidget supported |
| Amazfit Balance 2 | 4.2 | 5.0 | Round 480 x 480 | SecondaryWidget supported |
| Amazfit T-Rex 3 Pro | 4.2 | 5.0 | Round 466 / 480 | |
| Amazfit T-Rex Ultra 2 | 4.2 | 5.0 | Round 480 x 480 | |
| Amazfit Active Max | 4.2 | 5.0 | Round 480 x 480 | |
| Amazfit Active 3 Premium | 4.2 | 5.0 | Round 466 x 466 | |
| Amazfit T-Rex 3 | 4.0 | 4.5 | Round 480 x 480 | |
| Amazfit Active | 3.6 | 4.0 | Square 390 x 450 | SecondaryWidget supported |
| Amazfit Balance | 3.7 | 4.0 | Round 480 x 480 | SecondaryWidget supported |
| Amazfit GTR 4 | 3.6 | 3.5 | Round 466 x 466 | SecondaryWidget supported |
| Amazfit GTS 4 | 3.6 | 3.5 | Square 390 x 450 | SecondaryWidget supported |
| Amazfit Active Edge | 3.5 | 3.5 | Round 360 x 360 | |
| Amazfit Bip 5 Unity | 3.0 | 3.0 | Square 320 x 380 | SecondaryWidget supported |
| Amazfit Bip 5 | 2.1 | 2.1 | Square 320 x 380 | SecondaryWidget supported |

Older devices still appear in the official table. Check it before promising support. `secondary-widget` and `app-widget` support is not universal.

## Reading the device

- `getDeviceInfo()` from `@zos/device` returns `width`, `height`, `screenShape`, `deviceName`, `keyNumber`, `deviceSource`, `keyType`, `deviceColor`, and `uuid` (4.2+). It needs `data:os.device.info`.
- `deviceSource` is the numeric device identifier used by v2 `platforms` configs and by the console. The official device table lists it per model.
- To check a real watch's API_LEVEL, open Zepp app developer mode, then Device information. The same screen shows logs, screenshots, and Bridge mode.
- The simulator lists models by API_LEVEL and screen shape. Install the model you actually intend to support.

## Choosing a floor

- Basic app with pages, local storage, and phone messaging: 3.0. Use 3.6 if you depend on ZML 0.0.28+ or Workout Extension.
- Flex layout, system timers, system keyboard: 4.0.
- Custom Keyboard Widget: 4.2.
- `LIST_VIEW`, CBOR, hardware random, data-partition disk info: 5.0.
- Do not raise `minVersion` to the newest device just because that is the watch on your desk. Test on the oldest device you claim to support.

## Screen shapes

| `st` | Shape | Design baseline | Notes |
|---|---|---|---|
| `r` | Round | 480 x 480 | Full area is drawable. |
| `s` | Square | 390 x 450 | The system draws a 64 px status bar at the top. Content starts below it unless you hide it. |
| `b` | Band | 194 x 368 | Very limited area. Verify every widget. |

Square screens use a status bar by default. Use `setStatusBarVisible(false)` from `@zos/ui` to hide it, or `updateStatusBarTitle(text)` to change the left label. For RTL layouts, `getRtlLayout()` / `relayoutRtl()` are available.

## `minVersion` and store behavior

- The App Marketplace does not offer a package to devices below its `minVersion`.
- A package built for API_LEVEL 3.6 runs on 4.2 and 5.0 firmware. You do not need to rebuild for each device tier.
- Optional newer APIs can be guarded with `typeof api === 'function'` or tried in `try/catch`, but the cleanest path is to set the floor to the feature you cannot avoid.
