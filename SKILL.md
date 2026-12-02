---
name: zepp-os
description: Build and debug Zepp OS Mini Programs and watchfaces for Amazfit watches — Zeus CLI projects, app.json targets and permissions, @zos device APIs, pages and widgets, side service fetch/messaging, and BLE file transfer. Use when creating or modifying a Zepp OS app, adding watch UI, wiring watch-to-phone communication, recording audio, or troubleshooting API_LEVEL, target, or device compatibility issues.
---

# Zepp OS app development

Zepp OS is Amazfit's wearable OS. Apps are **Mini Programs** written in JavaScript/TypeScript, built with the Zeus CLI, and distributed through the Zepp phone app and App Marketplace. Watchfaces are a separate app type that shares most of the API.

Official docs: https://docs.zepp.com/docs/intro/ (v3+).

## The one mental model to hold

A Mini Program can have three runtime pieces:

| Piece | Runs on | Has UI | Can reach the network | Entry |
|---|---|---|---|---|
| **Device App** | the watch | yes | **no** | `app.js` + pages |
| **Side Service** | inside the Zepp phone app | no | **yes** (`fetch`) | `app-side/index.js` |
| **Settings App** | inside the Zepp phone app | yes | no | `setting/index.js` |

- The Device App and Settings App **cannot talk to each other directly**. Both talk to the Side Service: Device App over BLE, Settings App through `settingsStorage`.
- BLE payloads are **binary only**. Use `@zeppos/zml` (recommended) or the `MessageBuilder` helper from the ToDoList sample instead of hand-rolling buffers.
- The watch never makes HTTP requests. Anything needing a server (API keys, ASR, uploads) lives behind the Side Service or a backend.

## API_LEVEL, not device models

`API_LEVEL` is the compatibility contract. Target it, not a watch model. Declare the floor in `app.json`:

```json
"runtime": { "apiVersion": { "minVersion": "3.0", "compatible": "3.0", "target": "3.0" } }
```

A build installs only on firmware whose API_LEVEL is ≥ `minVersion`. Feature floors you will actually hit:

| Feature | API_LEVEL |
|---|---|
| `createWidget`, app/page lifecycle, router, `@zos/ble` | 2.0 |
| `LocalStorage`, `Recorder` (`@zos/media`), `TransferFile`, `requestPermission` | 3.0 |
| `@zeppos/zml` | 3.0 (v0.0.28 needs 3.6) |
| Flex layout (`VIRTUAL_CONTAINER`), `createSysTimer` | 4.0 |
| API_LEVEL 4.2 devices (Bip 6, Active 2, Balance 2) | 4.2 |
| API_LEVEL 4.4 devices (Balance 3, Bip Max) | 4.4 |

Check the device list before promising a model supports a feature: https://docs.zepp.com/docs/reference/related-resources/device-list/

## Scaffold and run

Requires Node.js ≥ 14.

```bash
npm i @zeppos/zeus-cli -g
zeus login                 # Open Platform account
zeus create my-app         # prompts: template, app type, app-side?, settings?, targets
cd my-app
npm install                # only if package.json has dependencies
zeus dev                   # simulator + recompile on save
zeus preview               # QR code for a real watch
zeus build                 # installer package in dist/
zeus bridge                # Developer Bridge mode
zeus status                # login/simulator state
```

Install on a watch: Zepp app → Profile → Bound Devices → Developer Mode → scan the `zeus preview` QR code. Device logs appear in the Zepp app's developer mode; simulator logs appear in its Console panel.

Templates can be JavaScript or TypeScript. For TypeScript `@zos/*` typings, add `@zeppos/device-types` as a dev dependency (the official samples do).

## Project layout

```
my-app/
├── app.js                    # App() entry
├── app.json                  # configuration
├── page/
│   ├── home/
│   │   ├── index.page.js          # page logic
│   │   └── index.page.r.layout.js # per-screen-type layout (r/s/b)
│   └── i18n/en-US.po             # page translations
├── app-side/index.js         # Side Service
├── setting/index.js          # Settings App (+ setting/i18n/)
├── shared/                   # message helpers shared by watch and phone
├── utils/                    # helpers used by pages
├── assets/
│   └── my-target.s/          # icons/fonts/images for target "my-target", square
└── raw/                      # copied to read-only /assets at build time
```

- One directory per page, `index.page.js` + one or more `<name>.<qualifier>.layout.js`.
- Translation files must be named `<locale>.po` (`en-US.po`).
- `assets/<target>.<st>/` where `<target>` matches a key in `app.json.targets` and `<st>` is `r` (round), `s` (square), or `b` (band). A width qualifier such as `w320-s` is also allowed.

## app.json minimum that works

```json
{
  "configVersion": "v3",
  "app": {
    "appId": 20001,
    "appName": "My App",
    "appType": "app",
    "version": { "code": 1, "name": "1.0.0" },
    "icon": "icon.png",
    "vender": "your-name",
    "description": "What it does"
  },
  "runtime": {
    "apiVersion": { "minVersion": "3.0", "compatible": "3.0", "target": "3.0" }
  },
  "permissions": ["data:os.device.info", "device:os.local_storage"],
  "targets": {
    "my-target": {
      "module": {
        "page": { "pages": ["page/home/index.page"] },
        "app-side": { "path": "app-side/index" },
        "setting": { "path": "setting/index" }
      },
      "platforms": [{ "st": "s", "dw": 390 }]
    }
  },
  "i18n": { "en-US": { "appName": "My App" } },
  "defaultLanguage": "en-US"
}
```

- `module.page.pages[0]` is the entry page; every page must be listed.
- Paths in `pages` include the file basename (`page/home/index.page`), without `.js`.
- `platforms` entries: `st` = screen shape, `sr` = optional width qualifier, `dw` = per-platform design width used by `px()`.
- `assets/<target>.<st>/` must exist for each target/screen shape you support.
- Permissions are static in `app.json`; a missing permission throws at runtime. See `references/app-json.md` for the full schema.

## Device App in two files

`app.js` — app-wide state and lifecycle:

```js
import { log as Logger } from '@zos/utils'

const logger = Logger.getLogger('my-app')

App({
  globalData: { lastNoteId: null },
  onCreate() {
    logger.log('app created')
  },
  onDestroy() {
    logger.log('app destroyed')
  }
})
```

Read it anywhere with `getApp()._options.globalData`.

A page — lifecycle and UI:

```js
import * as hmUI from '@zos/ui'
import { px } from '@zos/utils'
import { getText } from '@zos/i18n'
import { push } from '@zos/router'
import { LAYOUT } from 'zosLoader:./index.page.[pf].layout.js'

Page({
  state: { count: 0, label: null },
  onInit(params) {
    // params come from push({ params })
  },
  build() {
    hmUI.createWidget(hmUI.widget.TEXT, {
      ...LAYOUT.title,
      text: getText('title')
    })
    hmUI.createWidget(hmUI.widget.BUTTON, {
      ...LAYOUT.button,
      text: 'Tap',
      click_func: () => {
        this.state.count += 1
        push({ url: 'page/detail/index.page', params: { count: this.state.count } })
      }
    })
  },
  onDestroy() {}
})
```

- Lifecycle order: App `onCreate` → Page `onInit` → Page `build` → Page `onDestroy` → App `onDestroy`. Pushing to a new page destroys the current page first; returning re-runs `onInit` + `build`. Persist anything you care about before leaving.
- Draw in `build()` only; there is no virtual DOM. Widgets are created imperatively and updated with `widget.setProperty(hmUI.prop.X, value)`.
- Use `px()` for every design measurement; do **not** wrap values that already came from `getDeviceInfo()`.

Detailed API, widgets, flex layout, storage, file system, sensors, background services: `references/device-app.md`.

## Side Service

Preferred: ZML. Install `@zeppos/zml`, then:

```js
// app-side/index.js
import { BaseSideService } from '@zeppos/zml/base-side'

AppSideService(
  BaseSideService({
    onInit() {},
    onRequest(req, res) {
      if (req.method === 'TRANSCRIBE') {
        fetch({
          url: 'https://api.example.com/transcribe',
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ noteId: req.params.noteId })
        })
          .then((r) => {
            const data = typeof r.body === 'string' ? JSON.parse(r.body) : r.body
            res(null, { text: data.text })
          })
          .catch((e) => res(String(e)))
      } else {
        res('unknown method')
      }
    },
    onCall(data) {},
    onSettingsChange({ key, newValue }) {},
    onRun() {},
    onDestroy() {}
  })
)
```

Key points:

- `onRequest(req, res)` must reply with a node-style callback: `res(null, data)` on success, `res(error)` on failure.
- `this.call(data)` sends a one-way message to the page; the page implements `onCall(data)`.
- `fetch` supports two forms: `fetch(url)` (GET) and `fetch({ url, method, headers, body })`. Only those four options are documented.
- **`res.body` is a string of JSON on some models.** Always guard with `typeof res.body === 'string' ? JSON.parse(res.body) : res.body`.
- Side Service host globals include `fetch`, `settings`, `messaging`, `Buffer`, and `console`. `Buffer` is a polyfill; use it for binary payloads.
- No HTTP on the watch means the phone must be connected by Bluetooth for any network operation.

Raw messaging, `settingsStorage`, file transfer, and download APIs: `references/side-service.md`.

## Watch ↔ phone communication

Use ZML on both sides when possible:

```js
// page
import { BasePage } from '@zeppos/zml/base-page'

Page(
  BasePage({
    build() {
      this.request({ method: 'GET_NOTES', params: { limit: 20 } })
        .then((data) => { /* data is the side's res(null, data) */ })
        .catch((err) => { /* err is the side's res(err) */ })
    },
    onCall(data) { /* one-way message from side service */ },
    onRequest(req, res) { res(null, { ok: true }) }
  })
)
```

Message types:

| Direction | Page API | Side API | Reply |
|---|---|---|---|
| page → side | `this.request(msg)` | `onRequest(req, res)` | required: `res(null, data)` |
| side → page | `this.call(msg)` | `onCall(msg)` | none |
| page → side, one-way | `this.call(msg)` | `onCall(msg)` | none |
| side → page, request | `this.request(msg)` | `onRequest(req, res)` | required |

Raw BLE is binary-only. If not using ZML, copy the `shared/message.js` / `shared/message-side.js` helpers from the ToDoList sample and wrap `@zos/ble`; do not pass objects directly. See `references/communication.md`.

## Recording audio (voice notes pattern)

```js
import { codec, create, id } from '@zos/media'

const recorder = create(id.RECORDER)

recorder.setFormat(codec.OPUS, { target_file: 'data://note.opus' })

recorder.addEventListener(recorder.event.START, (ok) => {
  if (!ok) console.log('start failed')
})
recorder.addEventListener(recorder.event.STOP, () => {
  console.log('saved data://note.opus')
})

recorder.start()
// ...
recorder.stop()
```

- Only Opus is supported; recordings land in the app's `data://` directory.
- Opus output is 16 kHz, mono, 16-bit little-endian PCM inside Opus packets.
- To move the file to the phone, use `TransferFile` from the Device App (`@zos/ble/TransferFile`, API_LEVEL 3.0) and receive it in the Side Service. See `references/recipes.md` for the full record → transfer → transcribe flow, including conversion notes.

## Debug and deploy checklist

1. `zeus dev` → simulator. Device logs via `log.getLogger(name)` from `@zos/utils`; side/settings use `console.log`.
2. `zeus preview` → install on real hardware. Real logs via Zepp app developer mode.
3. If install fails, check `minVersion` vs the device's API_LEVEL, the target key vs `assets/` folder name, and that every page is listed.
4. If an API throws "authorization not obtained", add the permission code named in the error to `app.json.permissions`.
5. BLE calls fail when the phone disconnects, the side service is not installed, or iOS suspends the app in the background. Design an offline queue.

## Common pitfalls

- **Do not put secrets on the watch or in the Side Service bundle.** Proxy through your backend.
- **Do not use Node or browser APIs** in the Mini Program; only ES2015 syntax and Zepp OS APIs. npm packages must be Zepp OS-compatible (`"zeppos": true`).
- **Do not assume `res.body` is an object.** Normalize it.
- **Do not send JS objects over raw BLE.** Encode/JSON and convert to `ArrayBuffer`.
- **Do not draw outside `build()`** or keep widget references across page destruction.
- **Do not expect the page to survive navigation.** `push` destroys the previous page.
- **Do not hardcode screen coordinates** for one watch; use `px()`, per-shape layouts, and `getDeviceInfo()`.
- **App Service limits:** single execution ≤ 600 ms, no `setTimeout`/`@zos/ui`/high-power sensors there, one continuous service at a time.

## Watchfaces

A watchface is the same project machinery with `appType: "watchface"` and `module.watchface.path` instead of `module.page`. The watchface docs still use global `hmUI` / `hmSensor` APIs rather than `@zos/ui`. Details and a manifest skeleton: `references/watchfaces.md`.

## References

Read only what the task needs:

| File | Contents |
|---|---|
| `references/app-json.md` | Full `app.json` schema: app, runtime, targets, module, permissions, i18n, watchface fields |
| `references/device-app.md` | Lifecycle, widgets, events, router, flex layout, screen adaptation, storage, fs, timers, sensors, app services, system events, recorder |
| `references/side-service.md` | ZML vs raw messaging, `fetch`, `settingsStorage`, `TransferFile`, `downloadFile`, `imageConvert` |
| `references/communication.md` | Device↔side message patterns, MessageBuilder, binary/JSON handling, connection lifecycle |
| `references/recipes.md` | End-to-end voice-note flow, permissions, debugging, deployment, known doc inconsistencies |
| `references/watchfaces.md` | Watchface app.json, drawing with `hmUI`, sensor/time data sources, build/submit |

Docs index for anything not covered: https://docs.zepp.com/docs/intro/
