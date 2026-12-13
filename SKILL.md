---
name: zepp-os
description: Build, debug, and publish Zepp OS Mini Programs and watchfaces for Amazfit watches: Zeus CLI projects, app.json targets and permissions, @zos device APIs, pages and widgets, Settings App phone UI, side service fetch/messaging, BLE file transfer, widgets and shortcut cards, custom keyboards, workout extensions, and App Marketplace submission. Use when creating or modifying a Zepp OS app, adding watch UI or phone-side settings, wiring watch-to-phone communication, recording audio, publishing to the Zepp store, or troubleshooting API_LEVEL, target, device compatibility, build, or qjsc errors.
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
- The Settings App is a **fixed component tree, not a webview**. No DOM, no camera, no photo library, no file picker, no clipboard API, and no `fetch`. Any photo or QR import must be a text paste, an account-based generation, or a hosted page opened with `Link`.
- BLE payloads are **binary only**. Use `@zeppos/zml` (recommended) or the `MessageBuilder` helper from the ToDoList sample instead of hand-rolling buffers.
- The watch never makes HTTP requests. Anything needing a server (API keys, ASR, uploads) lives behind the Side Service or a backend.
- The Side Service has **no filesystem API**. It can receive a file with `TransferFile`, but it cannot open the received `filePath`. To send file bytes to a backend, read and chunk the file on the watch and send it over BLE messaging.

## API_LEVEL, not device models

`API_LEVEL` is the compatibility contract. Target it, not a watch model. Declare the floor in `app.json`:

```json
"runtime": { "apiVersion": { "minVersion": "3.0", "compatible": "3.0", "target": "3.0" } }
```

A build installs only on firmware whose API_LEVEL is ≥ `minVersion`. Feature floors you will actually hit:

| Feature | API_LEVEL |
|---|---|
| `createWidget`, app/page lifecycle, router, `@zos/ble`, `showToast`, `createModal` | 2.0 |
| `LocalStorage`, `Recorder` (`@zos/media`), `TransferFile`, `requestPermission`, App Service, System Events | 3.0 |
| Workout Extension, extended `createModal`, `scrollTo` animation, widget animation callbacks | 3.5 |
| `@zeppos/zml` | 3.0 (v0.0.28+ needs 3.6) |
| Flex layout (`VIRTUAL_CONTAINER`), widget getters/setters, `SYSTEM_KEYBOARD`, `createSysTimer`, `getPerformance` | 4.0 |
| Custom Keyboard Widget, `Player.seek`, `getDeviceInfo().uuid` | 4.2 |
| `LIST_VIEW`, `valueToBuffer` / `bufferToValue`, CBOR, `getRandomValues`, `getDataDiskInfo` | 5.0 |

Compare API_LEVEL as two integers, not a float: `4.10` is greater than `4.4`. `minVersion` is the install floor; `compatible` and `target` are build metadata.

Current tiers: Bip 6, Active 2 (round and square), and Balance 2 are API_LEVEL 4.2; Cheetah 2 is 4.3; Balance 3, Balance Ultra, and Bip Max are 4.4. They all ship Zepp OS 5.0 firmware. Targeting 3.6 still runs on all of them. Check the device list before promising a model supports a feature: https://docs.zepp.com/docs/reference/related-resources/device-list/

Full feature floors and the current device matrix: `references/api-levels-and-devices.md`.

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

Install on a watch: Zepp app → Profile → Bound Devices → Developer Mode → scan the `zeus preview` QR code. Enable developer mode by going to Profile → Settings → About and tapping the Zepp icon seven times. The Mini Program icon opens device and Side Service logs; the same screen has a screenshot button and Device information (API_LEVEL). Settings App logs are not available on real hardware. Simulator logs appear in its Console panel.

## Simulator

`zeus dev` connects to the **Zepp OS Simulator**, which is a separate desktop app, not part of the CLI.

- Download it from https://docs.zepp.com/docs/guides/tools/simulator/download/. Linux builds are `.deb` (amd64 and arm64), macOS `.dmg`, Windows `.exe`.
- On Linux (Ubuntu 20.04+ or Debian 11+), install the `.deb` with administrator rights. It installs to `/opt/simulator`. Run the firmware setup once, then start the app:
  ```bash
  sudo /opt/simulator/resources/firmware/setup_for_linux.sh
  /opt/simulator/simulator
  ```
  The setup script configures the tun/tap virtual network card and needs root.
- In the simulator, open **Device Simulator**, download the device model you need (for example Bip 6, 390 × 450), select it, and open the device window.
- From the project root, run `zeus dev`. It prompts for the simulator host (default `127.0.0.1`) and connects, rebuilding on save.
- `zeus dev -t "Amazfit Bip 6"` selects the preview device non-interactively. Without `-t`, the CLI shows an arrow-key device list.
- For a persistent background dev session, run it under `script` and keep stdin open. A plain pipe that closes kills the session: `{ printf '127.0.0.1\n'; sleep 100000; } | script -qec 'zeus dev -t "Amazfit Bip 6"' /dev/null`.
- `zeus status` shows login, simulator connection, host, and port.
- On Ubuntu 24.04 the `.deb` declares `libgtk-3-0` and `libatspi2.0-0`, while the installed packages are `libgtk-3-0t64` and `libatspi2.0-0t64`. Those provide the old names, so `sudo apt install ./simulator_*.deb` normally resolves them.
- If Electron aborts with "The SUID sandbox helper binary was found, but is not configured correctly", the package's postinst leaves `chrome-sandbox` at 777. Fix it with `sudo chmod 4755 /opt/simulator/chrome-sandbox` (owned by root), or launch with `--no-sandbox` for local use.
- Run `setup_for_linux.sh` from its own directory. It checks `qemu_linux/qemu-system-arm` relative to the current directory, so running the absolute path from a project folder makes the `ldd` check fail. Use `cd /opt/simulator/resources/firmware && sudo ./setup_for_linux.sh`.
- On Ubuntu 24.04, qemu needs `libaio.so.1`, while `libaio1t64` provides only `libaio.so.1t64`. If `ldd /opt/simulator/resources/firmware/qemu_linux/qemu-system-arm | grep 'not found'` reports `libaio.so.1`, create a compatibility link: `sudo ln -sf /usr/lib/x86_64-linux-gnu/libaio.so.1t64 /usr/lib/x86_64-linux-gnu/libaio.so.1 && sudo ldconfig`. The setup script's old apt package names may not resolve on 24.04; only missing shared libraries matter.
- Simulator logs are in the simulator's Console panel; real-watch logs are in the Zepp app's Developer Mode.

Templates can be JavaScript or TypeScript. For TypeScript `@zos/*` typings, add `@zeppos/device-types` as a dev dependency (the official samples do).

## Libraries and tools

- `@zeppos/zml`: messaging, `httpRequest`, file pipeline, and settings sync. Pin a release that compiles with the bundled qjsc; ZML 0.0.50 does not on zeus-cli 1.10.3. See `references/troubleshooting.md`.
- `@zeppos/device-types`: TypeScript declarations for the `@zos/*` modules.
- Official community packages: `visual-logger` (on-screen logs), `autogui` (UI prototyping), `easy-ble` (BLE central wrapper), `easy-draw` (lines and maps), `easy-storage` (storage and TSDB), `zeppos-fx` (widget animations).
- Official samples: https://github.com/zepp-health/zeppos-samples
- Community index: https://github.com/zepp-health/awesome-zeppos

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
- Side Service host globals include `fetch`, `settings`, `messaging`, `Buffer`, `console`, `network.downloader`, `image`, and `transferFile`. There is no `fs` module, so a `filePath` cannot be read. `Buffer` is a polyfill; it supports base64.
- No HTTP on the watch means the phone must be connected by Bluetooth for any network operation.

Raw messaging, `settingsStorage`, file transfer, and download APIs: `references/side-service.md`.

## Settings App (phone-side UI)

The Settings App is the only custom phone UI a Mini Program gets. It runs inside the Zepp app, not as a separate companion app, and it is a component tree rather than a webview.

```js
AppSettingsPage({
  build(props) {
    const codes = JSON.parse(props.settingsStorage.getItem('codes') || '[]')

    return Section({}, [
      TextInput({ label: 'Label', settingsKey: 'draftLabel' }),
      TextInput({ label: 'Payload', settingsKey: 'draftPayload', multiline: true, rows: 4 }),
      Button({
        label: 'Add code',
        onClick: () => {
          const label = props.settingsStorage.getItem('draftLabel')
          const payload = props.settingsStorage.getItem('draftPayload')
          if (!label || !payload) return
          codes.push({ label, payload })
          props.settingsStorage.setItem('codes', JSON.stringify(codes))
        }
      })
    ])
  }
})
```

Key points:

- `build(props)` is the only lifecycle. `props.settingsStorage` is the same store the Side Service sees, and `build` re-runs whenever that store changes.
- Components are render functions: `Text`, `TextInput`, `Button`, `Toggle`, `Select`, `Slider`, `Image`, `TextImageRow`, `Link`, `Section`, `View`, `Toast`, `Auth`. Styles use camelCase CSS properties.
- **No camera, photo library, file picker, clipboard API, DOM, or `fetch`.** `Image` displays a URL or base64 string but cannot open a picker. `Link` opens an external URL in the browser.
- A photo or QR import flow therefore cannot live inside the app. Use a pasted `TextInput`, generate the value from structured fields, or open a hosted helper page with `Link`.
- Phone configuration pattern: Settings App writes JSON to `settingsStorage`, the Side Service pushes it over BLE, the Device App caches it locally and reads the cache on launch.

Full component list, limits, and the phone-to-watch pattern: `references/settings-app.md`.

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
- Opus output is 16 kHz, mono, 16-bit little-endian PCM inside Opus packets, wrapped in a **custom container**: each packet is a 4-byte big-endian length, a 4-byte header, then the payload. It is not Ogg, and `ffmpeg -i` cannot read it directly.
- `TransferFile` (`@zos/ble/TransferFile`, API_LEVEL 3.0) delivers the file to the Side Service, but the side has no fs API, so the received bytes cannot be read or uploaded.
- For transcription, read the file on the watch (`readFileSync`), chunk it, and send base64 chunks over BLE messaging. See `references/recipes.md` for the full record → upload → transcribe flow.
- The system Voice Memos app is not accessible to Mini Programs; there is no API to list or read its recordings.

## Debug and deploy checklist

1. `zeus dev` → simulator. Device logs via `log.getLogger(name)` from `@zos/utils`; side/settings use `console.log`.
2. `zeus preview` → install on real hardware. Real logs via Zepp app developer mode.
3. If install fails, check `minVersion` vs the device's API_LEVEL, the target key vs `assets/` folder name, and that every page is listed.
4. If an API throws "authorization not obtained", add the permission code named in the error to `app.json.permissions`.
5. BLE calls fail when the phone disconnects, the side service is not installed, or iOS suspends the app in the background. Design an offline queue.

## Publish to the App Marketplace

`zeus preview` is testing, not publishing. Developer Mode installs require each tester to enable Developer Mode and scan a QR. Public distribution goes through the console.

1. Create the app at https://console.zepp.com and copy the assigned `appId`.
2. Set `app.appId` and `app.vender` in `app.json`. The scaffold values `20001` and `zepp` are placeholders.
3. `zeus build` produces the ZAB in `dist/`. `version.code` must increase on every release.
4. Fill the listing: country/region, category, package, supported devices (auto-detected), version (auto-detected), language, icon (240x240 transparent PNG), three or more screenshots (360x360 transparent PNG), privacy statement, calling permissions, and an SDK declaration if any.
5. Submit for approval. Review is typically 1 to 5 working days. Rejections are fixed with Edit and resubmitted. Updates use Version Upgrade.

- The privacy statement must fully describe collection, use, and sharing. A local-only app should say it collects nothing.
- Review readiness: the app must be usable without a private account or real customer data. Ship demo data so a reviewer can exercise the main flow, and avoid trademark logos and "official" claims.
- No developer fee or paid-app mechanism is documented. Treat the store as free apps unless the console says otherwise.
- Watchfaces use the same console with a separate submission page.

Full checklist, asset rules, and unknowns: `references/distribution.md`.

## Common pitfalls

- **Do not put secrets on the watch or in the Side Service bundle.** Proxy through your backend.
- **Do not plan to read a transferred file in the Side Service.** It has no filesystem API, so `FileObject.filePath` is a dead end for uploads.
- **Do not feed a watch `.opus` file straight to ffmpeg.** The container is custom; decode the packets first with `opus_demo` or `opusscript`. See `references/troubleshooting.md`.
- **Do not use Node or browser APIs** in the Mini Program; only ES2015 syntax and Zepp OS APIs. npm packages must be Zepp OS-compatible (`"zeppos": true`).
- **Do not assume `res.body` is an object.** Normalize it.
- **Do not send JS objects over raw BLE.** Encode/JSON and convert to `ArrayBuffer`.
- **Do not draw outside `build()`** or keep widget references across page destruction.
- **Do not expect the page to survive navigation.** `push` destroys the previous page.
- **Do not hardcode screen coordinates** for one watch; use `px()`, per-shape layouts, and `getDeviceInfo()`.
- **App Service limits:** single execution ≤ 600 ms, no `setTimeout`/`@zos/ui`/high-power sensors there, one continuous service at a time. Use `createSysTimer` (4.0) or an alarm / notification to drive background work.
- **`@zeppos/zml` 0.0.50 does not compile with zeus-cli 1.10.3.** The bundled qjsc is QuickJS 2020, and ZML 0.0.50 uses a class field named `set`, which qjsc reports as `SyntaxError: invalid property name`. The Zeus esbuild step skips `node_modules`, so it is never lowered. Pin `@zeppos/zml@0.0.43`, or patch the dependency. See `references/troubleshooting.md`.
- **The Settings App is not styled by default.** `Section` title and description are plain text, and descriptions render after their children. `TextInput` needs a `subStyle` with border, height, and width to show a field. `Link({ source })` needs a child label. Build cards with `View` and CSS-like styles. See `references/settings-app.md`.
- **`showToast` is in `@zos/interaction`, not `@zos/ui`.** It takes `content`. `createModal` takes `content`, `autoHide`, and an `onClick` that receives `{ type }`. `queryPermission` returns an array, not a boolean; check `status[0] === 2`.
- **Watch text sizes are device pixels.** A 15 px label is tiny on a 390 x 450 watch. Use roughly 22 to 30 px for body text and 30 to 40 px for titles, and check on the real device.
- **API_LEVEL is not a float.** Compare `4.10` and `4.4` as integers (`4.10 > 4.4`). `minVersion` is the install floor.
- **Do not design a camera or photo-upload flow inside the Mini Program.** The Settings App has no camera, photo library, or file picker, and the Side Service cannot read either. Use text paste, generation from structured input, or a hosted page opened with `Link`.
- **Do not expect a separate companion phone app.** The phone side is the Settings App inside the Zepp app, with a fixed component set.
- **Do not ship scaffold IDs.** `appId` must match the console app, and `vender` is the developer name, not `zepp`.
- **The app icon can live in the shape asset folder.** Zeus 1.9.3 resolves `app.icon` under `assets/<target>.<st>/icon.png` (for example `assets/default.s/icon.png`), not the project root. A missing shape-folder icon fails the build with "The icon in app.json is empty or the image does not exist". Keep the source icon at the root and have the asset script copy it into the shape folder.
- **`zeus build` embeds intermediate products.** The `.zab` can be about 9 MB because of `.ip-package`. Run `zeus prune --ip` for a device-specific package, which is usually around 1 MB.
- **Do not use `this.state` for page data.** The framework owns the `state` property. Assigning a new object to `this.state` in `onInit` can silently fail, leaving it `null` in `build()` ("cannot read property ... of null" or a black screen). Use a normal property such as `this.model`, or mutate fields on the initial state object. A guard in `build()` is only a fallback.
- **Keep widget options native-friendly.** Round `px()` values to integers, do not pass `undefined` handlers (`click_down`, `move`, `click_up`), and avoid empty text or zero `char_space` until tested. The native bridge can reject the whole page.
- **Image `src` is relative to the flattened asset root.** `assets/default.s/khmer/bg.png` is referenced as `src: 'khmer/bg.png'`, not `assets/khmer/bg.png`.
- **Page errors are silent.** Wrap `build()` in `try/catch` while developing and draw a full-screen `FILL_RECT` plus a `TEXT` with `e.message` and a stage label. A black screen otherwise gives no clue.
- **Complex scripts need images.** The text widget does not shape Khmer, Devanagari, Arabic, or similar scripts. Pre-render fixed strings at build time and compose images; keep Latin and digits as live text.

## Watchfaces

A watchface is the same project machinery with `appType: "watchface"` and `module.watchface.path` instead of `module.page`. The watchface docs still use global `hmUI` / `hmSensor` APIs rather than `@zos/ui`. Details and a manifest skeleton: `references/watchfaces.md`.

## References

Read only what the task needs:

| File | Contents |
|---|---|
| `references/app-json.md` | Full `app.json` schema: app, runtime, targets, module, permissions, widgets, `data-widget`, i18n, watchface fields |
| `references/api-levels-and-devices.md` | API_LEVEL rules, feature floors through 5.0, current device matrix, screen shapes, choosing a floor |
| `references/device-app.md` | Lifecycle, widgets, events, router, flex layout, screen adaptation, storage, fs, timers, sensors, App Service, System Events, Recorder |
| `references/device-api-map.md` | Module index: display, page scroll, interaction, app/permissions, storage variants, fs, serialization, BLE central, crypto, alarms |
| `references/side-service.md` | ZML vs raw messaging, `fetch`, `settingsStorage`, `TransferFile`, `downloadFile`, `imageConvert` |
| `references/communication.md` | Device↔side message patterns, MessageBuilder, binary/JSON handling, connection lifecycle |
| `references/settings-app.md` | Settings App registration, renderer behavior, component props, card layout, capabilities and limits, phone-to-watch pattern |
| `references/extensions.md` | SecondaryWidget and Shortcut Cards, Custom Keyboard Widget (4.2), Workout Extension (3.6), `data-widget` config |
| `references/recipes.md` | End-to-end voice-note flow, phone-side input without a camera, permissions, cross-page data, grouped widgets, debugging, deployment, known doc inconsistencies |
| `references/troubleshooting.md` | Build errors (including the qjsc / ZML 0.0.50 failure), preview/install problems, runtime black screens, simulator Linux fixes, logs, Opus conversion |
| `references/distribution.md` | ZAB packaging, console listing fields and icon sizes, paid apps, testing, review, Developer Mode vs public install, watchface submission |
| `references/watchfaces.md` | Watchface app.json, drawing with `hmUI`, sensor/time data sources, build/submit |

Docs index for anything not covered: https://docs.zepp.com/docs/intro/

The docs site is thin in places and hides pages in its navigation. The source is https://github.com/zepp-health/zeppos-docs. List every page with `gh api repos/zepp-health/zeppos-docs/git/trees/main?recursive=1 --jq '.tree[].path'`, then fetch one with `gh api repos/zepp-health/zeppos-docs/contents/<path> --jq '.content' | base64 -d`. Settings App pages live under `docs/guides/framework/app-settings/` and `docs/reference/app-settings-api/`; publishing lives under `docs/distribute/`.
