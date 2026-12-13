# Side Service API (phone side)

The Side Service runs inside the Zepp phone app, has no UI, and is the only part of a Mini Program that can reach the network. It also owns phone-side storage and the phone end of BLE messaging/file transfer.

Source pages:
- Framework: https://docs.zepp.com/docs/guides/framework/side-service/intro/
- Registration: https://docs.zepp.com/docs/guides/framework/side-service/register/
- Messaging: https://docs.zepp.com/docs/reference/side-service-api/messaging/
- Fetch: https://docs.zepp.com/docs/reference/side-service-api/fetch/
- Settings storage: https://docs.zepp.com/docs/reference/side-service-api/settings-storage/
- File transfer: https://docs.zepp.com/docs/reference/side-service-api/transfer-file/
- Download: https://docs.zepp.com/docs/reference/side-service-api/download-file/
- Image convert: https://docs.zepp.com/docs/reference/side-service-api/image-convert/

## Registration

Entry file is `app-side/index.js` by default (configurable via `app.json` → `module.app-side.path`).

```js
AppSideService({
  onInit() {
    // set up listeners, restore state
  },
  onRun() {
    // called when the service starts running
  },
  onDestroy() {
    // cleanup
  }
})
```

The v3 docs also use ZML's `BaseSideService` (see below), which adds request/response and call handling.

## Host globals

Inside the Side Service these are provided by the host (no import in the docs examples):

- `fetch` — HTTP requests
- `settings.settingsStorage` — persistent phone-side key-value storage
- `messaging.peerSocket` — BLE messaging with the Device App
- `Buffer` — polyfill for binary payloads
- `console` — logging
- `network.downloader` — download files to `data://download`
- `image` — convert PNGs to a Device-App-displayable format
- `transferFile` — transfer files between Side Service and Device App

This list is the whole API surface. There is **no filesystem module**: the Side Service can name a `filePath` returned by `FileObject` or `downloadFile`, but cannot read, write, or upload its bytes. `fetch` request bodies are strings, not files.

## ZML (recommended)

Install `@zeppos/zml` (API_LEVEL 3.0+; v0.0.28+ needs 3.6).

```js
// app-side/index.js
import { BaseSideService, settingsLib } from '@zeppos/zml/base-side'

AppSideService(
  BaseSideService({
    onInit() {},

    onRequest(req, res) {
      if (req.method === 'GET_NOTES') {
        const notes = settingsLib.getItem('notes')
        res(null, { notes: notes ? JSON.parse(notes) : [] })
      } else {
        res('unknown method')
      }
    },

    onCall(data) {
      // one-way message from the Device App
    },

    onSettingsChange({ key, newValue, oldValue }) {
      // settingsStorage changed; push to the watch if needed
      this.call({ type: 'SETTINGS_CHANGED', key, newValue })
    },

    onRun() {},
    onDestroy() {}
  })
)
```

- `res(null, data)` succeeds; `res(error)` fails the page's promise.
- `this.call(data)` sends a one-way message to the page (`onCall`).
- `settingsLib` is ZML's storage helper; plain `settings.settingsStorage` also works.

## Raw messaging (binary only)

```js
// Side Service
messaging.peerSocket.addListener('message', (payload) => {
  const message = JSON.parse(Buffer.from(payload).toString('utf-8'))

  if (message.type === 'command' && message.name === 'GET_NOTES') {
    const notes = settings.settingsStorage.getItem('notes') || '[]'
    messaging.peerSocket.send(Buffer.from(notes).buffer)
  }
})

// send after a connection exists
const buf = Buffer.from(JSON.stringify({ ok: true }))
messaging.peerSocket.send(buf.buffer)
```

- Payloads are `ArrayBuffer`/binary. Encode and decode JSON yourself.
- On the Device App side, use `@zos/ble` (`send(data, size)`, `addListener`, `connectStatus`) or, preferably, the `MessageBuilder` helper. See `communication.md`.
- No documented payload size limit, but keep messages small; BLE throughput is low. Chunk large data, and base64 binary chunks into JSON messages.

## Fetch

Two call forms:

```js
// GET
const { body: { data = {} } = {} } = await fetch('https://api.example.com/notes')

// Request with options
const res = await fetch({
  url: 'https://api.example.com/notes',
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ text: 'Hello Zepp OS' })
})

const data = typeof res.body === 'string' ? JSON.parse(res.body) : res.body
```

- Supported options: `url`, `method`, `headers`, `body` only.
- Response exposes `body`; on some models it is a JSON **string**, on others an object. Always normalize.
- No documented timeout, retry, or size limit. Implement your own.
- The standard `fetch` API reference (MDN) applies otherwise.
- The watch cannot call this; only the Side Service can.

## Settings Storage

Synchronous key-value storage shared by the Side Service and Settings App.

```js
settings.settingsStorage.setItem('key', 'value')
const value = settings.settingsStorage.getItem('key')
settings.settingsStorage.removeItem('key')
settings.settingsStorage.clear()

settings.settingsStorage.length
const all = settings.settingsStorage.toObject()

settings.settingsStorage.addListener('change', async ({ key, newValue, oldValue }) => {
  if (key === 'token' && newValue) {
    await reLogin(newValue)
  }
})
```

- Values are strings in the documented signatures. Store JSON with `JSON.stringify` / parse on read.
- `addListener('change', ...)` is for the Side Service only; the Settings App re-renders automatically when storage changes.
- Settings App writes → Side Service listener fires; Side Service writes → Settings App `build` re-runs and Device App can be notified via `this.call`.
- The Settings App reads the same store through `props.settingsStorage`. See `settings-app.md` for its components and limits: no camera, photo library, file picker, clipboard API, or network.

## Download files

```js
const downloadTask = network.downloader.downloadFile({
  url: 'https://example.com/audio.ogg',
  timeout: 60000,
  headers: {},
  filePath: 'data://download/audio.ogg' // optional; defaults under data://download
})

downloadTask.onProgress = (ev) => {
  console.log(ev.progress, ev.loaded, ev.total) // progress 1-100
}

downloadTask.onSuccess = (event) => {
  console.log(event.filePath ?? event.tempFilePath)
  console.log(event.statusCode)
}

downloadTask.onFail = (event) => {
  console.log(event.code, event.message)
}

// downloadTask.cancel()
```

## Image conversion

The Device App cannot display PNG directly in all cases. Convert in the Side Service:

```js
image.convert({
  filePath: 'data://download/test.png'
  // targetFilePath: 'data://download/converted_test.png'
}).then((result) => {
  console.log(result.targetFilePath)
})
```

Default target path is `${filePath}_converted`.

## File transfer (Side Service ↔ Device App)

The Side Service `TransferFile` sends files to the Device App. The Device App `TransferFile` (`@zos/ble/TransferFile`) sends files to the Side Service. Both start at API_LEVEL 3.0.

```js
// Side Service -> Device App
const outbox = transferFile.getOutbox()

AppSideService({
  onInit() {
    const fileObject = outbox.enqueueFile('data://download/1.png', {
      type: 'image',
      name: 'note-image'
    })

    fileObject.on('progress', (event) => {
      console.log(event.data.fileSize, event.data.loadedSize)
    })

    fileObject.on('change', (event) => {
      if (event.data.readyState === 'transferred') {
        console.log('sent')
      } else if (event.data.readyState === 'error') {
        console.log('failed')
      }
    })
  }
})
```

- `getOutbox()` / `getInbox()`; actually send with `outbox.enqueueFile(fileName, params)`.
- `params` is arbitrary metadata delivered to the receiver.
- `FileObject`: `sessionId`, `fileName`, `filePath`, `params`, `fileSize`, `readyState`, `cancel()`, `on('change'|'progress', cb)`.
- States: `pending`, `transferring`, `transferred`, `error`, `canceled`.
- The docs' side-service example has typos (`getOnbox`, `tranfserFile`, `getOutBox`, `file` undefined, `else (...)` instead of `else if`). Use the corrected form above.

Receiving on the Side Service:

```js
const inbox = transferFile.getInbox()
inbox.on('NEWFILE', () => {
  const file = inbox.getNextFile()
  if (!file) return
  console.log(file.fileName, file.fileSize) // file.filePath is NOT readable here
})
```

- `getInbox()` and `getNextFile()` are documented on the Side Service. The `NEWFILE` / `FILE` inbox events are documented on the Device App side; confirm the side event names on hardware.
- **Hard limit:** the Side Service has no fs API, so a received file's bytes cannot be read, base64'd, or posted. `TransferFile` is for Side Service → Device App (images, playback), not for device → backend uploads. To upload a device file, read it on the watch and stream chunks over messaging (`communication.md`).

## Direct server calls vs backend

You can call a third-party API directly with `fetch`, but:

- The API key would ship inside the Mini Program bundle. Do not do this for private keys.
- Prefer your own backend: Side Service → backend → provider. The backend holds credentials, does retries, transcoding, and storage.
- The phone must be connected to the watch by Bluetooth for any of this to run.
