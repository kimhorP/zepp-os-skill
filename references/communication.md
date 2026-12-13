# Device App ↔ Side Service communication

The watch and phone are connected over BLE. The transport is **binary only**; there is no shared object graph, no HTTP on the watch, and no direct Device App ↔ Settings App channel.

Docs:
- Architecture: https://docs.zepp.com/docs/guides/architecture/arc/
- Bluetooth guide: https://docs.zepp.com/docs/guides/best-practice/bluetooth-communication/
- ZML: https://github.com/zepp-health/zml

## Choose an approach

| Approach | Use when | Cost |
|---|---|---|
| **ZML** (`@zeppos/zml`) | API_LEVEL ≥ 3.0 and you want request/response + one-way messages with little code | adds a dependency |
| **MessageBuilder** helpers | you need raw control, or are maintaining a pre-ZML app | copy two helper files, manage connect/disconnect |
| **TransferFile** | moving files (audio, images), not small messages | separate API, progress events |
| **Raw `messaging` / `@zos/ble`** | last resort; you own framing and JSON encoding | easiest to get wrong |

## ZML (recommended)

Install:

```bash
npm install @zeppos/zml
```

`app.js`:

```js
import { BaseApp } from '@zeppos/zml/base-app'

App(
  BaseApp({
    globalData: {},
    onCreate() {},
    onDestroy() {}
  })
)
```

Page:

```js
import { BasePage } from '@zeppos/zml/base-page'

Page(
  BasePage({
    state: { notes: [] },

    onInit() {
      this.loadNotes()
    },

    build() {
      // draw UI
    },

    loadNotes() {
      this.request({ method: 'GET_NOTES', params: { limit: 20 } })
        .then(({ notes }) => {
          this.state.notes = notes
        })
        .catch((error) => {
          console.error('request failed', error)
        })
    },

    // one-way from side service
    onCall(data) {
      if (data.type === 'SETTINGS_CHANGED') {
        this.loadNotes()
      }
    },

    // side service can also request from the page
    onRequest(req, res) {
      if (req.method === 'PING') {
        res(null, { pong: true })
      } else {
        res('unknown method')
      }
    }
  })
)
```

Side Service:

```js
import { BaseSideService, settingsLib } from '@zeppos/zml/base-side'

AppSideService(
  BaseSideService({
    onInit() {},

    onRequest(req, res) {
      if (req.method === 'GET_NOTES') {
        const raw = settingsLib.getItem('notes')
        res(null, { notes: raw ? JSON.parse(raw) : [] })
      } else {
        res('unknown method')
      }
    },

    onCall(data) {
      // one-way from page
    },

    onSettingsChange({ key, newValue }) {
      this.call({ type: 'SETTINGS_CHANGED', key, newValue })
    },

    onRun() {},
    onDestroy() {}
  })
)
```

Semantics:

| Call | Page side | Side side | Reply? |
|---|---|---|---|
| `this.request(msg)` | sends | `onRequest(req, res)` | yes, `res(null, data)` or `res(error)` |
| `this.call(msg)` | sends | `onCall(msg)` | no |
| `this.call(msg)` (side) | `onCall(msg)` | sends | no |
| `this.request(msg)` (side) | `onRequest(req, res)` | sends | yes |

ZML handles the BLE connection lifecycle and JSON/buffer conversion.

## MessageBuilder (raw control)

The docs' Bluetooth guide wraps BLE with two files: `shared/message.js` (device) and `shared/message-side.js` (side service). Copy them from the guide's sample rather than writing the framing yourself:
https://docs.zepp.com/docs/guides/best-practice/bluetooth-communication/

Setup on the device:

```js
// app.js
import './shared/device-polyfill'
import { MessageBuilder } from './shared/message'
import { getPackageInfo } from '@zos/app'
import * as ble from '@zos/ble'

App({
  globalData: { messageBuilder: null },
  onCreate() {
    const { appId } = getPackageInfo()
    const messageBuilder = new MessageBuilder({
      appId,
      appDevicePort: 20,
      appSidePort: 0,
      ble
    })
    this.globalData.messageBuilder = messageBuilder
    messageBuilder.connect()
  },
  onDestroy() {
    this.globalData.messageBuilder.disConnect()
  }
})
```

Setup on the side:

```js
// app-side/index.js
import { MessageBuilder } from '../shared/message-side'

const messageBuilder = new MessageBuilder()

AppSideService({
  onInit() {
    messageBuilder.listen(() => {})

    messageBuilder.on('request', (ctx) => {
      const payload = messageBuilder.buf2Json(ctx.request.payload)
      if (payload.method === 'GET') {
        ctx.response({ data: { result: 0 } })
      }
    })

    messageBuilder.call({ text: 'Hello Zepp OS' })
  }
})
```

Page usage:

```js
const { messageBuilder } = getApp()._options.globalData

Page({
  build() {
    messageBuilder.on('call', ({ payload: buf }) => {
      const data = messageBuilder.buf2Json(buf)
      console.log(data)
    })

    messageBuilder
      .request({ method: 'GET', params: { index: 0 } })
      .then((data) => console.log(data.result))
      .catch((err) => console.error(err))
  }
})
```

Rules:

- `request` = device-initiated, expects a reply.
- `call` = side-initiated one-way event.
- Payloads arrive as buffers; convert with `messageBuilder.buf2Json`.
- Disconnect in `onDestroy` to avoid leaks.
- The docs' `onDestroy` example calls a scoped variable; use `this.globalData.messageBuilder.disConnect()`.

## Binary and JSON handling

Raw BLE sends `ArrayBuffer`/typed data. Always encode:

```js
// device -> side
import { stringToBuffer } from '@zos/utils'
const payload = stringToBuffer(JSON.stringify({ type: 'command', name: 'GET_NOTES' }))
// send with @zos/ble or MessageBuilder

// side -> device
const text = Buffer.from(payload).toString('utf-8')
const message = JSON.parse(text)
const out = Buffer.from(JSON.stringify({ ok: true })).buffer
messaging.peerSocket.send(out)
```

Useful helpers: `@zos/utils` `stringToBuffer`, `bufferToString`, `bufferToValue`, `valueToBuffer`; `Buffer` polyfill in the Side Service.

## Files, messages, and the Side Service read limit

`TransferFile` is the right tool when the **receiver can use the file**: Side Service → Device App for images or audio playback. It is not a way to upload a device file, because the Side Service has no filesystem API and cannot open the `filePath` on a received `FileObject`.

For a device file that must reach a backend (voice note, export), read it on the watch and send chunks:

- `readFileSync({ path })` returns an `ArrayBuffer` (API_LEVEL 2.0).
- Base64-encode each 2 to 4 KB chunk with the watch's global `Buffer` and send it as JSON over ZML `request`. The reply gives backpressure. Base64 costs 33% overhead.
- On the side, decode with `Buffer.from(chunk, 'base64')`, join with `Buffer.concat`, then POST. `fetch` bodies must be strings.
- Send sequentially; BLE throughput is low and bursts can be dropped.
- Keep `TransferFile` for the opposite direction, or for delivering a file the watch can play.

Full flow in `recipes.md`.

## Connection lifecycle and failure modes

- The phone must be connected by Bluetooth. The watch has no Wi-Fi/LTE on most models.
- If the phone is out of range, requests fail. Queue work on the watch and retry when `@zos/ble.connectStatus()` is true.
- On iOS the Zepp app (and therefore the Side Service) may be suspended in the background. Test with the app closed and design for delayed delivery.
- The Side Service is not running when the Mini Program is not installed or the phone app has not launched it.
- Keep messages small; chunk large JSON or move to files.

## Debugging messaging

- Device: `log.getLogger('name')` from `@zos/utils`; logs in the simulator Console or Zepp app developer mode.
- Side: `console.log`; the simulator opens a side-service log window automatically.
- Log both the outbound message and the decoded inbound payload; most bugs are string-vs-object or a missing `res()`.
