# Device API map

Quick index of the `@zos/*` modules used by Device Apps. The full reference is at https://docs.zepp.com/docs/reference/device-app-api/newAPI/.

## Module map

| Module | Key APIs | Notes |
|---|---|---|
| `@zos/ui` | `createWidget`, `widget`, `prop`, `align`, `text_style`, `createDialog`, `setStatusBarVisible`, `updateStatusBarTitle`, `relayoutRtl` | Widgets, dialogs, status bar, RTL |
| `@zos/router` | `push`, `replace`, `back`, `home`, `exit`, `launchApp`, `checkSystemApp`, `getAppIdByName` | Page navigation |
| `@zos/page` | `scrollTo`, `getScrollTop`, `setScrollMode`, `setScrollLock`, `swipeToIndex`, `getSwiperIndex` | Page scrolling and swipe state |
| `@zos/display` | brightness and auto-brightness get/set, `setPageBrightTime`, `resetPageBrightTime`, `setScreenOff`, `setWakeUpRelaunch`, `getSettings` | Screen behavior |
| `@zos/interaction` | `onKey`, `offKey`, `onGesture`, `offGesture`, `onDigitalCrown`, `offDigitalCrown`, `onWristMotion`, `createModal`, `showToast` | Physical input and transient UI |
| `@zos/app` | `getPackageInfo`, `getPackageInfoById`, `getScene`, `getPerformance`, `queryPermission`, `requestPermission`, `emitCustomSystemEvent` | App metadata, permissions, custom events |
| `@zos/storage` | `LocalStorage`, `SessionStorage`, `TypedStorage`, `ShareLocalStorage`, `ShareTypedStorage` | Key-value storage |
| `@zos/share-storage` | `LocalStorage`, `TypedStorage`, `FileSystem` | Read storage published by another app |
| `@zos/fs` | `openSync`, `readSync`, `writeSync`, `closeSync`, `readFileSync`, `writeFileSync`, `statSync`, `mkdirSync`, `readdirSync`, `rmSync`, `renameSync`, `openAssetsSync`, `statAssetsSync` | `assets://` read-only, `data://` writable |
| `@zos/utils` | `px`, `log`, `EventBus`, `bufferToString`, `stringToBuffer`, `valueToBuffer`, `bufferToValue`, `cborEncode`, `cborDecode`, `assets` | Scaling, logging, serialization |
| `@zos/device` | `getDeviceInfo`, `getDiskInfo`, `getDataDiskInfo` | Device and storage capacity |
| `@zos/settings` | `getLanguage`, `getSystemInfo`, `getSystemMode`, `getDateFormat`, `getTimeFormat`, `getDistanceUnit`, `getWeightUnit`, `getWeightTarget`, `getSleepTarget`, `getTemperatureUnit` | System settings, read only |
| `@zos/sensor` | `Time`, `HeartRate`, `Step`, `Calorie`, `Distance`, `Sleep`, `Stress`, `Battery`, `Accelerometer`, `Gyroscope`, `Compass`, `Barometer`, `Geolocation`, `Vibrator`, `Buzzer`, `Workout`, `Weather`, `WorldClock`, `Screen`, `SystemSounds`, `BodyTemperature`, `BloodOxygen`, `FatBurning`, `Stand`, `Pai`, `Wear` | Permissions vary per sensor |
| `@zos/media` | `create(id.RECORDER)`, `create(id.PLAYER)`, `codec`, `Player`, `Recorder` | Opus recording, playback |
| `@zos/ble` | `send`, `addListener`, `removeListener`, `createConnect`, `mstConnect`, `mstStartScan`, `mstReadCharacteristic`, `mstWriteCharacteristic` | Peripheral messaging and BLE central mode |
| `@zos/ble/TransferFile` | `TransferFile` | Watch to phone file transfer |
| `@zos/notification` | `notify`, `cancel`, `getAllNotifications` | Notifications and App Service triggers |
| `@zos/alarm` | `set`, `cancel`, `getAllAlarms` | Alarm and App Service triggers |
| `@zos/app-service` | `start`, `stop`, `exit`, `getAllAppServices` | Background services |
| `@zos/crypto` | `AESCrypto`, `CRCCrypto`, `DigestCrypto`, `ECDSACrypto`, `encryptKey`, `getRandomValues` | Crypto helpers |
| `@zos/i18n` | `getText` | Page translations |
| `@zos/user` | `getProfile`, `addHealthData` | Profile and health data |

## UI and layout

```js
import { createWidget, widget, prop, align, text_style } from '@zos/ui'

const label = createWidget(widget.TEXT, {
  x: 24, y: 24, w: 342, h: 40,
  text: 'Hello',
  text_size: 26,
  color: 0xffffff,
  align_h: align.CENTER_H,
  align_v: align.CENTER_V,
  text_style: text_style.WRAP
})

label.setProperty(prop.TEXT, 'Updated')
```

- `createWidget` returns a live instance. `setProperty` / `getProperty` use constants under `prop`.
- API_LEVEL 4.0 adds widget getters and setters: `label.text = 'Updated'`, `label.color = 0xff0000`, `label.x = 120`. Check each widget's documentation for which properties support this.
- `deleteWidget(widget)` removes a widget. `redraw()` forces a redraw.
- `GROUP` creates a coordinate space. `group.createWidget(...)` uses coordinates relative to the group origin. Events on the group cover the full group rectangle, which is a good way to enlarge a click target.
- `LIST_VIEW` (5.0) is a list of `GROUP` items. Create each item with `listView.createWidget(widget.GROUP, ...)`, add child widgets with `item.createWidget(...)`, then call `listView.init()`. The item `x` is forced to `0`. Use it for rows with buttons or switches.
- `SCROLL_LIST` remains the template-based list. It is cheaper for text and image rows.
- `QRCODE` needs `content`, `x`, `y`, `w`, `h`. Optional `bg_x`, `bg_y`, `bg_w`, `bg_h`, and `bg_radius` (2.1+) draw the white backing. The widget draws its own background; do not add a separate white rectangle.

## Router and page

```js
import { push, replace, back, home, exit } from '@zos/router'
import { scrollTo, getScrollTop, setScrollMode } from '@zos/page'

push({ url: 'page/detail/index.page', params: { id: 1 } })
replace({ url: 'page/gallery/index.page' })
back()
home()
exit()
```

- `push` destroys the current page after the new page is built. Persist data before navigating.
- `onInit(params)` receives the `params` value. If it arrives as a string, parse it.
- `replace` is useful after a full-screen or modal page.
- `@zos/page`: `scrollTo({ y })` scrolls the page; `getScrollTop()` reads it; `setScrollMode` controls bounce; `swipeToIndex` / `getSwiperIndex` work with swipe pages. `scrollTo` supports `animConfig` (3.6+).

## Display

```js
import {
  getAutoBrightness, getBrightness, setAutoBrightness, setBrightness,
  setPageBrightTime, resetPageBrightTime, setScreenOff, setWakeUpRelaunch
} from '@zos/display'

const auto = getAutoBrightness()
const level = getBrightness()
setAutoBrightness(false)
setBrightness(100)
setPageBrightTime({ brightTime: 120000 })
// ... restore
setBrightness(level)
setAutoBrightness(auto)
resetPageBrightTime()
```

- `setPageBrightTime({ brightTime: ms })` keeps the page lit for a fixed time. `resetPageBrightTime()` restores the system behavior.
- `setWakeUpRelaunch({ relaunch: true })` reopens the Mini Program after the watch wakes from screen-off.
- `getSettings()` (3.0+) reports screen status, wrist gesture settings, and standby settings.
- Always restore brightness in `onDestroy` after changing it.

## Interaction

```js
import {
  createModal, showToast, MODAL_CONFIRM, MODAL_CANCEL,
  onKey, offKey, onGesture, offGesture, onDigitalCrown, offDigitalCrown
} from '@zos/interaction'

showToast({ content: 'Saved' })

const modal = createModal({
  content: 'Delete this code?',
  autoHide: false,
  onClick: (key) => {
    modal.show(false)
    if (key.type === MODAL_CONFIRM) removeCode()
  }
})
```

- `showToast` takes `content`, not `text`. `@zos/ui` does not expose a 2.0 toast helper.
- `createModal` takes `content` (required), optional `title`, `subtitle`, `text`, `src`, `textColor`, `textAlpha`, `okButton`, `cancelButton`, `capsuleButton`, `show`, `autoHide`, and `onClick`.
- `onClick` receives a `{ type }` object. Compare with `MODAL_CONFIRM` / `MODAL_CANCEL`, not with an index.
- `onKey`, `onGesture`, and `onDigitalCrown` register callbacks and return nothing useful. Always call the matching `off*` in `onDestroy`.
- `onWristMotion` is available for wrist gestures. Check the docs for the exact callback shape.

## App, permissions, and performance

```js
import { getPackageInfo, getScene, getPerformance, queryPermission, requestPermission } from '@zos/app'

const { appId, appName, version } = getPackageInfo()
const status = queryPermission({ permissions: ['device:os.bg_service'] })
if (status[0] !== 2) {
  requestPermission({
    permissions: ['device:os.bg_service'],
    callback: (result) => console.log(result)
  })
}
```

- `queryPermission` returns an array of numbers, one per requested permission: `0` not authorized, `1` unknown, `2` authorized. It does not return a boolean, so `if (!queryPermission(...))` is always false.
- `requestPermission` returns `0` user interaction started (result in callback), `1` cannot request, `2` already granted.
- `getPerformance()` (4.0+) reports memory and load metrics.
- `emitCustomSystemEvent` dispatches a custom event to an App Service.

Common permission codes:

| Feature | Permission |
|---|---|
| `getDeviceInfo()` | `data:os.device.info` |
| `LocalStorage`, `ShareLocalStorage` | `device:os.local_storage` |
| Continuous App Service | `device:os.bg_service` |
| `getProfile()` | `data:user.info` |
| `Step` | `data:user.hd.step` |
| `HeartRate` | `data:user.hd.heart_rate` |
| `Accelerometer` | `device:os.accelerometer` |
| `Geolocation` | `device:os.geolocation` |
| System Event | the event name, e.g. `event:os.weather.sun_rise` |

## Storage

```js
import { LocalStorage, SessionStorage, TypedStorage } from '@zos/storage'

const local = new LocalStorage()
local.setItem('codes', [{ label: 'ABA' }])
const codes = local.getItem('codes', [])

const session = new SessionStorage()
session.setItem('draft', 'value')

const typed = new TypedStorage()
typed.putBool('enabled', true)
const enabled = typed.getBool('enabled', false)
```

- `LocalStorage` persists until the Mini Program is uninstalled. One instance caches data in memory.
- `SessionStorage` is scoped to the app session and is useful for passing data between pages.
- `TypedStorage` is backed by system properties and is best for primitive values.
- `ShareLocalStorage` publishes JSON for other apps. The consumer uses `LocalStorage` from `@zos/share-storage` with the provider's appId and the same file path.
- Cross-page data can also use `getApp()._options.globalData`, but `sessionStorage` is cleaner for transient values.

## File system and serialization

- Roots: `/assets` is read-only packaged content; `/data` is the app's writable directory. Path prefixes are `assets://` and `data://`.
- `@zos/fs` functions are synchronous. Open a file, read or write into a buffer, then close it.
- `@zos/utils` serialization:
  - `bufferToString` / `stringToBuffer` convert text and buffers.
  - `valueToBuffer` / `bufferToValue` (5.0) serialize JS values to binary and back. Use it for app-local persistence.
  - `cborEncode` / `cborDecode` (5.0) use CBOR for data exchange.
- `TransferFile` moves files between the watch and the Side Service. The watch never reads the phone's storage directly.

## BLE central

Zepp OS 3.0+ can act as a BLE central (master) and connect to peripherals. The flow is:

1. `mstStartScan` and its callback, then `mstConnect`.
2. `mstBuildProfile` to declare the services and characteristics you need.
3. `mstReadCharacteristic` / `mstWriteCharacteristic` and the `mstOn*` callbacks.
4. `mstDisconnect` and `mstDestroyProfileInstance` when finished.

The peripheral's GATT profile comes from the device vendor. `easy-ble` is an official community wrapper if you do not want to manage the raw profile objects.

## Notifications and alarms

- `@zos/notification.notify` posts a notification. Notifications can wake an App Service for a single execution.
- `@zos/alarm.set` schedules an alarm. Alarms can also wake an App Service.
- Both are low-power alternatives to a continuously running service. Prefer them when the work is periodic or event-driven.

## Crypto

`@zos/crypto` provides AES, CRC, digest, ECDSA, and `getRandomValues` (5.0). Use `getRandomValues` for nonces and keys; do not use `Math.random()` for security-sensitive values.

## Related references

- App Service, System Events, Recorder: `device-app.md`
- SecondaryWidget, custom keyboard, workout extension: `extensions.md`
- Build errors and platform problems: `troubleshooting.md`
- API_LEVEL and device support: `api-levels-and-devices.md`
