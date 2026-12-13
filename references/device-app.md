# Device App API (watch side)

Everything here runs in the Mini Program on the watch. Source pages:
- Framework: https://docs.zepp.com/docs/guides/framework/device/intro/
- Lifecycle: https://docs.zepp.com/docs/guides/framework/device/life-cycle/
- Router: https://docs.zepp.com/docs/guides/framework/device/router/
- UI reference: https://docs.zepp.com/docs/reference/device-app-api/newAPI/ui/createWidget/

The full module index, including display, page scroll, interaction, app/permissions, storage variants, and crypto, is in `device-api-map.md`. This file covers the lifecycle, common UI, screen adaptation, storage, fs, timers, sensors, App Service, System Events, and Recorder.

## App entry (`app.js`)

```js
import { log as Logger } from '@zos/utils'

const logger = Logger.getLogger('my-app')

App({
  globalData: { token: null },
  onCreate(params) {
    // params come from launchApp({ params })
    logger.log('app created')
  },
  onDestroy() {
    logger.log('app destroyed')
  }
})
```

- `App()` registers the single app instance.
- `globalData` is mounted on the instance; read it elsewhere with `getApp()._options.globalData`.
- Do not draw UI in `onCreate`; no page exists yet.

## Page lifecycle

```js
Page({
  state: { text: 'hello' },
  onInit(params) {
    // params from push({ params }) / replace({ params })
  },
  build() {
    // create widgets here
  },
  onDestroy() {
    // cleanup: timers, sensors, file handles
  }
})
```

Order: App `onCreate` → Page `onInit` → Page `build` → Page `onDestroy` → App `onDestroy`.

Navigation re-runs page lifecycles:

- `push` to page B: A `onDestroy` → B `onInit` → B `build`.
- `back` to A: B `onDestroy` → A `onInit` → A `build`.

Because the previous page is destroyed, persist state (LocalStorage/file) before navigating away if you need it on return. `getCurrentPage()` returns the active page instance.

SecondaryWidget and Shortcut Cards extend this lifecycle with `onResume` / `onPause`.

### State at build time

The framework owns the `state` property. Treat `state` as the initial data object. Assigning a new object to `this.state` in `onInit` can silently fail on some firmware, leaving it `null` in `build()`, which produces "cannot read property ... of null" or a black screen.

Keep runtime page data on a normal page property instead:

```js
Page({
  model: null,
  onInit(params) {
    this.model = makeState(params)
  },
  build() {
    if (!this.model) this.model = makeState(fallback())
    // create widgets
  }
})
```

Do not rely on `this.state` for data that `build()` must read.

Widget options are passed through a native bridge. Use integers (round the result of `px()`), omit undefined event handlers such as `click_down`, `move`, and `click_up`, and avoid empty text or zero `char_space` until tested. A rejected option can abort the whole page build.

Image `src` paths are relative to the flattened asset root. A file at `assets/default.s/khmer/bg.png` is referenced as `src: 'khmer/bg.png'`.

## Router

```js
import { push, replace, back, home, exit, launchApp } from '@zos/router'

push({ url: 'page/detail/index.page', params: { id: 1 } })
replace({ url: 'page/home/index.page' })
back()
home()
exit()
```

- `push({ url, params })`: `params` may be a string or a JSON object; delivered to `onInit`.
- `replace`: replace current page.
- `back`: return to previous page.
- `home`: go to the app home.
- `exit`: exit the app.
- `launchApp`, `checkSystemApp`, `getAppIdByName`, `setLaunchAppTimeout`, `clearLaunchAppTimeout` also live in `@zos/router`.
- The URL must match a page configured in `app.json.module.page.pages`.

## UI basics

```js
import * as hmUI from '@zos/ui'
import { px } from '@zos/utils'

const text = hmUI.createWidget(hmUI.widget.TEXT, {
  x: px(24),
  y: px(80),
  w: px(280),
  h: px(48),
  color: 0xffffff,
  text_size: px(32),
  align_h: hmUI.align.CENTER_H,
  align_v: hmUI.align.CENTER_V,
  text_style: hmUI.text_style.WRAP,
  text: 'Hello Zepp OS'
})

text.setProperty(hmUI.prop.VISIBLE, false)
```

- `createWidget(widgetId, option)` returns a widget instance. Available from API_LEVEL 2.0.
- Coordinates are absolute from the screen origin; `x`, `y`, `w`, `h` are required for most widgets.
- `setProperty(prop, value)` updates a live widget. Constants live under `hmUI.prop` (e.g. `VISIBLE`, `TEXT`, `UPDATE_DATA`, `DELETE_ITEM`). `getProperty` reads.
- `deleteWidget(widget)` removes a widget. `hmUI.redraw()` forces a redraw.
- Toasts are not in `@zos/ui`. Use `import { showToast } from '@zos/interaction'` and `showToast({ content: 'Saved' })`.

### Widget events

```js
import { createWidget, widget, event } from '@zos/ui'

const img = createWidget(widget.IMG, { x: 0, y: 0, w: 100, h: 100, src: 'icon.png' })

img.addEventListener(event.CLICK_DOWN, (info) => {
  console.log(info.x, info.y)
})
```

Event IDs: `event.MOVE`, `event.CLICK_DOWN`, `event.CLICK_UP`, `event.MOVE_IN`, `event.MOVE_OUT`.

Buttons also accept `click_func` directly:

```js
hmUI.createWidget(hmUI.widget.BUTTON, {
  x: px(40), y: px(300), w: px(250), h: px(60),
  text: 'Record',
  color: 0xffffff,
  text_size: px(28),
  click_func: () => startRecording()
})
```

### Common widgets

`TEXT`, `IMG`, `IMG_ANIM`, `BUTTON`, `FILL_RECT`, `STROKE_RECT`, `CIRCLE`, `ARC`, `QRCODE`, `DIALOG`, `HISTOGRAM`, `GRADIENT_POLYLINE`, `CANVAS`, `PAGE_INDICATOR`, `PAGE_SCROLLBAR`, `SPORT_DATA`, `GROUP`, `SCROLL_LIST`, `LIST_VIEW`, `CYCLE_LIST`, `CYCLE_IMAGE_TEXT_LIST`, `VIEW_CONTAINER`, `VIRTUAL_CONTAINER`, `RADIO_GROUP`, `CHECKBOX_GROUP`, `SLIDE_SWITCH`, `PICKER`, `PICK_DATE`, `TIME_PICKER`, `KEYBOARD`, `SYSTEM_KEYBOARD`.

Per-widget property lists: https://docs.zepp.com/docs/reference/device-app-api/newAPI/ui/widget/TEXT/

TEXT notable properties: `text` or `text_i18n` (not both), `color`, `text_size`, `font`, `line_space`, `char_space`, `align_h`, `align_v`, `text_style` (`ELLIPSIS`, `NONE`, `WRAP`).

QRCODE props: `content`, `x`, `y`, `w`, `h`, and optional `bg_x`, `bg_y`, `bg_w`, `bg_h`, `bg_radius` (2.1+). The widget draws its own white background; do not add a separate white rectangle. The QR needs a quiet zone, so make `bg_*` larger than the code area.

LIST_VIEW (5.0) is a list of GROUP items. Create each item with `listView.createWidget(widget.GROUP, ...)`, add child widgets with `item.createWidget(...)`, then call `listView.init()`. The item `x` is forced to `0`. Use it for rows with buttons or switches. SCROLL_LIST remains the template-based list for text and image rows.

### Flex layout (API_LEVEL 4.0+)

```js
const root = hmUI.createWidget(hmUI.widget.VIRTUAL_CONTAINER, {
  layout: {
    display: 'flex',
    x: '100px',
    y: '100px',
    width: '60vw',
    height: '60vh',
    'justify-content': 'space-between',
    'align-items': 'center'
  }
})
```

- `display: 'flex'`; `grid` not supported yet.
- `flex-flow`, `justify-content`, `align-items`, `align-content`, `flex-grow`.
- Sizes accept `px`, `%`, `vw`, `vh`, `vmin`, `vmax`, `auto`; spacing: `padding-*`, `row-gap`, `column-gap`; offsets `left`/`top`/`right`/`bottom`; also `min-width`/`max-width`/`min-height`/`max-height`, `font-size`, `corner-radius`, `line-clamp`.
- Node operations: `setLayoutParent`, `addLayoutChild`, `removeLayoutChild`, `updateLayoutStyle`, `updateLayout`, `openInspector`.
- Removing a child from the layout tree does not delete the widget; call `deleteWidget` too.

## Screen adaptation

Screens are round (`r`), square (`s`), or band (`b`). Write one codebase, one layout file per qualifier.

```js
// index.page.js
import { LAYOUT } from 'zosLoader:./index.page.[pf].layout.js'
```

At build time `[pf]` resolves to the device qualifier, e.g. `r`, `s`, `w320-s`. Layout files sit beside the page: `index.page.r.layout.js`, `index.page.s.layout.js`.

```js
// index.page.s.layout.js
import { px } from '@zos/utils'
import { getDeviceInfo } from '@zos/device'

const { width, height } = getDeviceInfo()

export const LAYOUT = {
  title: { x: px(24), y: px(60), w: width - px(48), h: px(48), text_size: px(30) }
}
```

- Wrap design values in `px()` from `@zos/utils`; it scales from `designWidth` to the real screen.
- Values from `getDeviceInfo()` are already device pixels — do **not** wrap them.
- Defaults when `designWidth` is omitted: 480 round, 390 square, 194 band.
- Square screens reserve a **64 px status bar** at the top. Content drawn at `y: 0` sits under it. Use `setStatusBarVisible(false)` if the design needs the full area, or `updateStatusBarTitle(text)` to change its label.
- For RTL locales, `getRtlLayout()` reads the current direction and `relayoutRtl()` flips widget positions.
- Images in `assets/<target>.<st>/` scale automatically by `designWidth`.
- Special case Bip Max: see the docs page; it needs `_pikeCompatibled: 1`, `sr: "w432"`, `dw: 432`, and matching `w432-s` / `w450-s` resources.

`getDeviceInfo()` requires `data:os.device.info`:

```js
import { getDeviceInfo, SCREEN_SHAPE_SQUARE, SCREEN_SHAPE_ROUND } from '@zos/device'

const { width, height, screenShape, deviceName, keyNumber, deviceSource, keyType, uuid } = getDeviceInfo()
```

`uuid` is API_LEVEL 4.2+.

## Local storage

```js
import { LocalStorage } from '@zos/storage'

const storage = new LocalStorage()

storage.setItem('notes', [{ id: 1, text: 'hello' }])
const notes = storage.getItem('notes', [])
storage.removeItem('notes')
storage.clear()
```

- API_LEVEL 3.0+, permission `device:os.local_storage`.
- Synchronous key-value storage; cleared when the Mini Program is uninstalled.
- One instance caches loaded data in memory.
- `ShareLocalStorage` (also `@zos/storage`, permission `device:os.local_storage`) shares JSON across apps. Consumer side uses `LocalStorage` from `@zos/share-storage` with the provider's appId and the same file path.
- `SessionStorage` is scoped to the current app session and is useful for passing data between pages. `TypedStorage` stores primitive values (bool, int, int64, double, string) backed by system properties. `ShareTypedStorage` shares those primitives across apps.

## File system

Two roots:

- `/assets` — read-only packaged resources. `raw/` in the project is copied into the package. Used by `openAssetsSync` / `statAssetsSync`.
- `/data` — per-app writable data directory. All other FS APIs are rooted here.

Path prefixes (Zepp OS 3.0+): `assets://images/hello.png`, `data://download/world.png`.

Common functions in `@zos/fs`: `openSync`, `readSync`, `writeSync`, `closeSync`, `readFileSync`, `writeFileSync`, `statSync`, `mkdirSync`, `readdirSync`, `rmSync`, `renameSync`, `openAssetsSync`, `statAssetsSync`.

```js
import { openSync, readSync, closeSync } from '@zos/fs'

const fd = openSync({ path: 'data://note.opus', flag: 0 })
// readSync({ fd, buffer, offset, length })
closeSync(fd)
```

The docs use `hmFS` in one older example (`hmFS.open_asset`). Prefer the `@zos/fs` module in current code.

## Timers

Globals work as usual:

```js
const id = setTimeout(() => {}, 500)
clearTimeout(id)
const interval = setInterval(() => {}, 1000)
clearInterval(interval)
```

Background/system timers (API_LEVEL 4.0+, usable in App Service):

```js
import { createSysTimer } from '@zos/timer'

const timerId = createSysTimer(false, 5000, (arg) => console.log(arg), 'customParam')
const intervalId = createSysTimer(true, 10000, () => console.log('tick'))
// stopTimer(timerId) from @zos/timer
```

## Sensors (brief)

Modules under `@zos/sensor`: `Accelerometer`, `Gyroscope`, `Compass`, `Barometer`, `HeartRate`, `BloodOxygen`, `Stress`, `Sleep`, `Step`, `Calorie`, `Distance`, `FatBurning`, `Stand`, `Pai`, `Battery`, `Time`, `Wear`, `Weather`, `Geolocation`, `Vibrator`, `Buzzer`, `Workout`, `WorldClock`, `Screen`, `SystemSounds`, `BodyTemperature`. Check each reference page for API_LEVEL and permission.

## App Service (background work)

```js
import { Time } from '@zos/sensor'

AppService({
  onInit(e) {
    const time = new Time()
    time.onPerMinute(() => console.log(time.getHours(), time.getMinutes()))
  },
  onDestroy() {}
})
```

`app.json`:

```json
{
  "permissions": ["device:os.bg_service"],
  "module": {
    "app-service": { "services": ["app-service/worker"] }
  }
}
```

- **Single execution**: triggered by an alarm, notification, or System Event; exits when done; ≤ 600 ms.
- **Continuous**: started with `@zos/app-service` `start`, stopped with `stop`, self-terminated with `exit`; survives reboot; requires user grant.
- Only one continuous service runs at a time.
- No UI, no `setTimeout`, no high-power sensors (`Accelerometer`, `Geolocation`, `Gyroscope`), no `mst*` BLE APIs.
- `@zos/fs` writes only work when the screen is off or in AOD.
- Good for: periodic sensor logging, reacting to alarms/events, keeping work alive after the UI closes.
- Continuous service permission check:

```js
import { queryPermission, requestPermission } from '@zos/app'

const granted = queryPermission({ permissions: ['device:os.bg_service'] })
requestPermission({
  permissions: ['device:os.bg_service'],
  callback: (result) => console.log(result)
})
```

Return codes: `0` interaction started, result via callback; `1` cannot request; `2` already authorized.

## System Events

System Events wake an App Service. Declare the event name in `permissions` and point `app-event.path` at the service:

```json
{
  "permissions": ["event:os.weather.sun_rise"],
  "module": {
    "app-service": { "services": ["app-service/worker"] },
    "app-event": { "path": "app-service/worker" }
  }
}
```

```js
AppService({
  onInit(options) {
    // options is a query-string-like payload, e.g.
    // "event=event:os.system.sleep_mode&status=enter"
  }
})
```

Events include sleep status, abnormal heart rate, stress reminder, wear status, sleep mode enter/exit, sunrise/sunset, moonrise/moonset. Note the docs' typo `event:os.helath.stress_remind` — use the exact published name. Custom events can be emitted with `emitCustomSystemEvent` from `@zos/app`.

## Recorder (`@zos/media`, API_LEVEL 3.0+)

```js
import { codec, create, id } from '@zos/media'

const recorder = create(id.RECORDER)

recorder.addEventListener(recorder.event.START, (result) => {
  if (result) console.log('recording started')
})
recorder.addEventListener(recorder.event.STOP, () => {
  console.log('recording stopped')
})

recorder.setFormat(codec.OPUS, { target_file: 'data://record.opus' })
recorder.start()
console.log(recorder.getStatus())
recorder.stop()
```

- Only `codec.OPUS` is supported.
- States: `IDLE`, `PREPARING`, `STARTING`, `RECORDING`.
- Events: `START`, `STOP`.
- Files land in the app's `data` directory.
- No pause/resume documented.
- Recorded audio: 16 kHz, mono, 16-bit little-endian PCM in Opus packets.
- The `.opus` file is a **custom container**, not Ogg: each packet is a 4-byte big-endian payload length, a 4-byte header, then the payload. `ffmpeg -i` cannot read it directly.
- Read the finished file with `readFileSync({ path })`, which returns an `ArrayBuffer` (API_LEVEL 2.0). Use `statSync({ path }).size` for the byte count.
- `TransferFile` can deliver the file to the phone, but the Side Service has no fs API, so it cannot read the bytes. To upload audio, chunk the `ArrayBuffer` and send it over BLE messaging; see `recipes.md`.

## i18n

```js
import { getText } from '@zos/i18n'

const label = getText('record')
```

- Device pages read `<page>/i18n/<locale>.po`; settings app reads its own `i18n/`.
- In the Settings App use `gettext` (global) rather than `@zos/i18n`.
- TEXT also supports `text_i18n` for localized widget text; `en-US` must be present, and it disables `text`.

## Interaction helpers

```js
import { createModal, showToast, MODAL_CONFIRM } from '@zos/interaction'

const modal = createModal({
  content: 'Delete this note?',
  autoHide: false,
  onClick: (key) => {
    modal.show(false)
    if (key.type === MODAL_CONFIRM) deleteNote()
  }
})

showToast({ content: 'Saved' })
```

- `createModal` uses `content` for the main text, optional `title` / `subtitle` / `text` (3.6+), and `autoHide` (not `autoCancel`). `onClick` receives `{ type }`, compared with `MODAL_CONFIRM` / `MODAL_CANCEL`.
- `showToast` uses `content` (not `text`).
- Physical input: `onKey` / `offKey`, `onGesture` / `offGesture`, `onDigitalCrown` / `offDigitalCrown`, and `onWristMotion`. Unregister callbacks in `onDestroy`.

Reference: https://docs.zepp.com/docs/reference/device-app-api/newAPI/interaction/createModal/
