# Recipes, permissions, and deployment

## New-app checklist

1. **Pick the API_LEVEL floor.** The highest feature you need sets it. Audio recording and file transfer both need 3.0; flex layout and system timers need 4.0. Higher floors shrink the device list.
2. **Pick screen types.** `r` round, `s` square, `b` band. Add one target per shape/width you support and matching `assets/<target>.<st>/` folders.
3. **Scaffold** with `zeus create`, then replace the demo page.
4. **Write `app.json`** before code: app identity, runtime floor, permissions, target modules, pages, i18n.
5. **Build the Device App first** with fake data; confirm it runs in the simulator.
6. **Add the Side Service** and wire one request end to end.
7. **Test on real hardware** with `zeus preview`; the simulator does not reproduce BLE range, background suspension, or microphone behavior.
8. **Test failure paths**: phone disconnected, side service not running, server error, permission denied.

## End-to-end voice-note flow

Architecture:

```
Watch app                     Phone (Zepp app)                  Backend
record OPUS
  | readFileSync, base64 chunks
  v
BLE messaging  ------------>  Side Service  --fetch(base64)-->  ASR provider
                                  |  ^
                    Messaging API |  | transcript
                                  v  |
                               Watch UI
                                  |
                          settingsStorage / PWA
```

`TransferFile` is not used for the upload: it delivers the file, but the Side Service cannot read the bytes (no fs API).

### 1. Record on the watch

```js
import { codec, create, id } from '@zos/media'
import { readFileSync, statSync } from '@zos/fs'
import { BasePage } from '@zeppos/zml/base-page'

const recorder = create(id.RECORDER)
const CHUNK = 3072 // bytes per message; base64 makes this ~4 KB of JSON

Page(
  BasePage({
    recording: false,
    notePath: null,

    toggleRecording() {
      if (!this.recording) {
        this.notePath = `data://note-${Date.now()}.opus`
        recorder.setFormat(codec.OPUS, { target_file: this.notePath })
        recorder.addEventListener(recorder.event.START, (ok) => {
          if (!ok) console.log('recorder failed to start')
        })
        recorder.start()
        this.recording = true
        return
      }

      recorder.stop()
      this.recording = false
      this.streamNote(this.notePath)
    },

    // Read the finished recording and send it to the Side Service one chunk
    // at a time. Each request waits for the reply, which paces BLE traffic.
    streamNote(path) {
      const stat = statSync({ path })
      if (!stat) return Promise.resolve()

      const bytes = Buffer.from(readFileSync({ path }))
      const total = Math.ceil(bytes.length / CHUNK)
      const sendChunk = (seq) => {
        if (seq >= total) {
          return this.request({ method: 'AUDIO_DONE', params: { noteId: path, total } })
        }
        const data = bytes.subarray(seq * CHUNK, (seq + 1) * CHUNK).toString('base64')
        return this
          .request({ method: 'AUDIO_CHUNK', params: { noteId: path, seq, total, data } })
          .then(() => sendChunk(seq + 1))
      }

      return sendChunk(0)
    }
  })
)
```

Record to a new filename per note (`data://note-<timestamp>.opus`) so you do not overwrite an unsent file. Only delete it after `AUDIO_DONE` is acknowledged.

### 2. Reassemble and transcribe on the phone

```js
// app-side/index.js
import { BaseSideService, settingsLib } from '@zeppos/zml/base-side'

const pending = {} // noteId -> { total, chunks: Buffer[] }

AppSideService(
  BaseSideService({
    onInit() {},

    onRequest(req, res) {
      const { method, params } = req

      if (method === 'AUDIO_CHUNK') {
        const entry = pending[params.noteId] ||
          (pending[params.noteId] = { total: params.total, chunks: [] })
        entry.chunks[params.seq] = Buffer.from(params.data, 'base64')
        res(null, { ok: true })
        return
      }

      if (method === 'AUDIO_DONE') {
        const entry = pending[params.noteId]
        delete pending[params.noteId]

        if (!entry || entry.chunks.length !== entry.total) {
          res('incomplete audio')
          return
        }

        const audio = Buffer.concat(entry.chunks)
        postToBackend(params.noteId, audio.toString('base64'))
          .then(({ text }) => {
            const notes = JSON.parse(settingsLib.getItem('notes') || '[]')
            notes.unshift({ id: params.noteId, text })
            settingsLib.setItem('notes', JSON.stringify(notes))
            this.call({ type: 'TRANSCRIPT_READY', note: notes[0] })
            res(null, { text })
          })
          .catch((error) => {
            this.call({ type: 'TRANSCRIPT_FAILED', message: String(error) })
            res(String(error))
          })
        return
      }

      if (method === 'GET_NOTES') {
        res(null, { notes: JSON.parse(settingsLib.getItem('notes') || '[]') })
        return
      }

      res('unknown method')
    },

    onCall() {},
    onRun() {},
    onDestroy() {}
  })
)

function postToBackend(noteId, audioBase64) {
  return fetch({
    url: 'https://your-backend.example/transcribe',
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ noteId, audioBase64 })
  }).then((res) => {
    const data = typeof res.body === 'string' ? JSON.parse(res.body) : res.body
    return data
  })
}
```

Practical caveats:

- The Side Service **cannot read the watch's `data://` path**. `TransferFile` can deliver the file to the phone, but the side has no fs API, so the bytes stay unreadable. That is why the audio is chunked over messaging instead.
- Base64 inflates the audio by 33%, and BLE is slow. A 60-second note is roughly 120 KB, about 160 KB encoded, about 55 chunks at 3 KB. Fine for notes, not for meetings.
- Keep the ASR key on the backend. Do not put it in the Mini Program or Side Service bundle.
- The watch's `.opus` file is a **custom container**, not Ogg: a 4-byte big-endian payload length, a 4-byte header, then the Opus payload. `ffmpeg -i` cannot read it directly. Decode to PCM first with `opus_demo` or `opusscript`, then encode WAV/MP3. Conversion recipe: https://docs.zepp.com/docs/guides/faq/opus-to-mp3/
- Command-line conversion:
  ```bash
  ./opus_demo -d 16000 1 userContent.opus userContent.pcm
  ffmpeg -f s16le -ar 16000 -ac 1 -i userContent.pcm userContent.wav
  ```
- Many ASR providers accept WAV/MP3/FLAC but not raw Opus packets; convert server-side.
- System Voice Memos recordings belong to the Zepp app and are not exposed to Mini Programs.
- If the phone disconnects mid-upload, keep the recording on the watch and retry when `@zos/ble.connectStatus()` is true. Do not delete the file until `AUDIO_DONE` succeeds.

### 3. Show the transcript on the watch

```js
import { BasePage } from '@zeppos/zml/base-page'
import * as hmUI from '@zos/ui'
import { showToast } from '@zos/interaction'
import { px } from '@zos/utils'

Page(
  BasePage({
    state: { status: 'idle', text: '' },
    build() {
      this.textWidget = hmUI.createWidget(hmUI.widget.TEXT, {
        x: px(20), y: px(120), w: px(350), h: px(160),
        text_size: px(26), color: 0xffffff,
        text_style: hmUI.text_style.WRAP,
        text: 'No note yet'
      })
    },
    onCall(data) {
      if (data.type === 'TRANSCRIPT_READY') {
        this.textWidget.setProperty(hmUI.prop.MORE, { text: data.note.text })
      }
      if (data.type === 'TRANSCRIPT_FAILED') {
        showToast({ content: 'Transcription failed' })
      }
    },
    onRequest(req, res) { res(null, { ok: true }) }
  })
)
```

If `hmUI.prop.MORE` is not available in your SDK, update the specific property constant from the TEXT reference, or delete/recreate the widget.

## Permissions

Declare every code an API needs in `app.json.permissions`. Missing permissions throw at runtime and name the code.

| Feature | Permission |
|---|---|
| `getDeviceInfo()` | `data:os.device.info` |
| `LocalStorage` / `ShareLocalStorage` | `device:os.local_storage` |
| Continuous App Service | `device:os.bg_service` (also user grant) |
| `getProfile()` | `data:user.info` |
| System Event (e.g. sunrise) | the event name, e.g. `event:os.weather.sun_rise` |

Dynamic grant for special permissions:

```js
import { queryPermission, requestPermission } from '@zos/app'

const status = queryPermission({ permissions: ['device:os.bg_service'] })
if (status[0] !== 2) {
  requestPermission({
    permissions: ['device:os.bg_service'],
    callback: (result) => console.log(result)
  })
}
```

`queryPermission` returns an array of numbers, one per requested permission: `0` not authorized, `1` unknown, `2` authorized. It is not a boolean. `requestPermission` returns `0` user interaction started (result in callback), `1` cannot request, `2` already granted.

## Phone-side input without a camera

The Settings App has no camera, photo library, or file picker, and the Side Service cannot read either. Do not design an "upload a photo" flow inside the Mini Program.

Options, in order of complexity:

1. **Paste into a `TextInput`.** The user gets the value from the phone's scanner, another app, or a hosted page, then pastes it. Smallest build, weakest UX.
2. **Generate from structured input.** Collect the fields with `TextInput` and `Select`, build the value locally on the phone, then sync it. Best UX when the value is derivable, for example an EMVCo or KHQR payload from an account ID plus a CRC16.
3. **Hosted helper page via `Link`.** A static page (GitHub Pages works) opens the camera with `<input type="file" accept="image/*" capture="environment">`, decodes locally with jsQR, and gives the user a copy button. Nothing is uploaded, so the privacy story stays simple.
4. **Backend pairing.** Only if the app already needs a server: post the value with a pairing code, fetch it from the Side Service, push it to the watch. Adds accounts, state, and payloads leaving the phone.

Phone-to-watch pattern: write JSON to `settingsStorage`, push from the Side Service over BLE, cache it on the watch. See `settings-app.md`.

## Cross-page communication

- **Forward parameters:** `push({ url, params })`, then read `params` in `onInit(params)`. If it arrives as a string, `JSON.parse` it.
- **Backward data:** the global app object, `getApp()._options.globalData`, or `SessionStorage` from `@zos/storage`. `back()` does not accept parameters.
- **Persistent data:** `LocalStorage`, read at the start of `build`.
- Pages are destroyed on navigation. Persist or hand off the data before `push` / `replace`.

```js
import { sessionStorage } from '@zos/storage'

sessionStorage.setItem('selectedCode', index)
// next page
const index = sessionStorage.getItem('selectedCode')
```

## Grouped widgets

`GROUP` gives a set of widgets one coordinate space and one event target. `group.createWidget(...)` uses coordinates relative to the group origin. Click events on the group cover the full group rectangle, which is a good way to enlarge a small target.

```js
import { createWidget, widget, event } from '@zos/ui'

const group = createWidget(widget.GROUP, { x: 16, y: 100, w: 358, h: 64 })
group.createWidget(widget.IMG, { x: 8, y: 8, w: 48, h: 48, src: 'icon.png' })
group.createWidget(widget.TEXT, { x: 64, y: 16, w: 270, h: 32, text: 'Open', text_size: 24, color: 0xffffff })
group.addEventListener(event.CLICK_DOWN, () => openPage())
```

## BLE central (watch as master)

API_LEVEL 3.0+ lets the watch connect to peripherals such as sensors and cameras. The flow is `mstStartScan` -> `mstConnect` -> `mstBuildProfile` -> `mstReadCharacteristic` / `mstWriteCharacteristic` -> `mstDisconnect` / `mstDestroyProfileInstance`. The peripheral's GATT profile must come from its vendor. `easy-ble` is an official community wrapper for the raw profile objects.

## Extension app types

Widgets, shortcut cards, custom keyboards, and Workout Extensions use different constructors and `app.json` blocks. See `extensions.md`.

## Debugging

- Device App: `import { log as Logger } from '@zos/utils'`; `const logger = Logger.getLogger('name')`; `logger.log/debug/error`. Filter by level in the simulator Console.
- Side Service and Settings App: `console.log`. The simulator opens a side-service log window; the settings simulator has its own console.
- `zeus dev` recompiles on save and refreshes the simulator.
- `zeus preview` builds for a real device and shows a QR code; scan it from Zepp app → Profile → Bound Devices → Developer Mode.
- `zeus status` shows login and simulator connection state.
- Real-device logs are viewed through Zepp app developer mode (see the Zepp App tools guide).
- Breakpoint debugging is not supported; logging is the primary tool.
- Build-stage errors (`[ROLLUP]`, `[QJSC]`) are covered in `troubleshooting.md`. The QJSC stage is where module syntax that the watch runtime cannot parse shows up.

## Build and distribute

```bash
zeus build     # installer package in dist/
zeus preview   # QR install for testing
```

Submission and marketplace distribution go through the Zepp developer console: https://console.zepp.com/ (see https://docs.zepp.com/docs/distribute/). Keep `version.code` increasing for every release.

`zeus preview` is testing only. Public distribution needs a console app, a matching `appId`, listing assets, and review. See `distribution.md` for the full checklist.

## Known documentation inconsistencies

The docs contain stale v2 material and sample typos. Check these before copying code:

1. **`designWidth` vs `dw`.** The app.json reference puts `designWidth` at target level; current v3 samples put `dw` inside each `platforms` entry. Follow what `zeus create` emits for your SDK.
2. **Side-service `TransferFile`.** The published example uses `getOnbox`, `tranfserFile`, `getOutBox`, an undefined `file`, and `else (...)`; use `getOutbox()`, `transferFile`, `fileObject`, and `else if`.
3. **Device `TransferFile`.** Same `else (...)` syntax error and `file`/`fileObject` mismatch in the send example; the change event payload is documented as `event.date` in tables but `event.data` in examples — use `event.data`, and log the object if a field is missing.
4. **`res.body` type.** Some models return a JSON string, others an object. Normalize both.
5. **Messaging.** The v3 docs recommend `@zeppos/zml`; older pages show `this.request`/`onRequest` and raw `messaging.peerSocket` in the same guide. Do not mix the two on one channel.
6. **System event typo.** `event:os.helath.stress_remind` is spelled that way in the docs; use the published name.
7. **Router URL example.** The docs show `push({ url: 'page/index' })` while app.json page entries often look like `page/home/index.page`. Use the exact configured page path.
8. **`getDeviceInfo()` and `px()`.** Do not wrap values from `getDeviceInfo()` in `px()`; they are already device pixels.

## Quick sanity checks

- Does `app.json.module.page.pages` contain every page you navigate to?
- Does each target key have a matching `assets/<key>.<st>/` folder?
- Is `minVersion` ≤ the test device's API_LEVEL?
- Is every required permission in `app.json.permissions`?
- Are you calling `res(...)` on every `onRequest` path?
- Are you normalizing `res.body`?
- Did you disconnect the message builder in `onDestroy`?
- Are you persisting state before `push`/`replace` destroys the page?
- Does the flow still work when the phone is disconnected (queued, retried, or clearly surfaced to the user)?
