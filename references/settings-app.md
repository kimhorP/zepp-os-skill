# Settings App (phone-side UI)

The Settings App is the **only custom phone UI** a Mini Program gets. It runs inside the Zepp phone app, not as a separate app, and is built from a fixed set of render-function components. There is no DOM, no `window` or `document`, no `fetch`, no camera, no photo library, and no file picker.

Source pages:
- Framework: https://docs.zepp.com/docs/guides/framework/app-settings/intro/
- Register: https://docs.zepp.com/docs/guides/framework/app-settings/register/
- UI components: https://docs.zepp.com/docs/reference/app-settings-api/ui/auth/
- Settings storage: https://docs.zepp.com/docs/reference/app-settings-api/settings-storage/
- Global API: https://docs.zepp.com/docs/reference/app-settings-api/global/

## Registration

Entry is `setting/index.js` by default, configured with `module.setting.path` in `app.json`.

```js
AppSettingsPage({
  build(props) {
    const codes = JSON.parse(props.settingsStorage.getItem('codes') || '[]')

    return Section({}, [
      TextInput({ label: 'Label', settingsKey: 'draftLabel' }),
      TextInput({
        label: 'Payload',
        settingsKey: 'draftPayload',
        multiline: true,
        rows: 4
      }),
      Button({
        label: 'Add code',
        onClick: () => {
          const label = props.settingsStorage.getItem('draftLabel')
          const payload = props.settingsStorage.getItem('draftPayload')
          if (!label || !payload) return

          codes.push({ label, payload })
          props.settingsStorage.setItem('codes', JSON.stringify(codes))
          props.settingsStorage.removeItem('draftLabel')
          props.settingsStorage.removeItem('draftPayload')
        }
      })
    ])
  }
})
```

- `build(props)` is the only lifecycle. `props.settingsStorage` is the same store the Side Service sees.
- `build` **re-runs automatically whenever `settingsStorage` changes**. Writing storage is how you update the view.
- Keep mutable state on the object (`this.state`) and read storage at the top of `build`.
- `TextInput` with `settingsKey` writes its value to storage as the user types.

## Components

Documented components: `Text`, `TextInput`, `Button`, `Toggle`, `Select`, `Slider`, `Image`, `TextImageRow`, `Link`, `Section`, `View`, `Toast`, `Auth`.

- Components are functions: `(props, renderFuncArr?) => RenderFunc`. Some accept child render functions as the second argument.
- `style` accepts camelCase CSS properties, for example `{ fontSize: '12px', borderRadius: '30px', background: '#D85E33', color: 'white' }`.
- `TextInput`: `label`, `value`, `placeholder`, `multiline`, `rows`, `disabled`, `onChange`, `settingsKey`.
- `Image`: `src` is a URL or a base64 string, for **display only**. It cannot open the picker.
- `Link`: `source` opens a URL in the phone's browser.
- `Auth`: OAuth component for account linking.

## What it cannot do

- **No camera and no photo library.** There is no component or API to take a photo or pick an image.
- **No file picker.** No `<input type="file">`, because there is no DOM.
- **No network.** Only the Side Service can `fetch`.
- **No clipboard API.** The user can still long-press a `TextInput` and paste using the OS keyboard.
- **No arbitrary HTML or WebView.** It is a Zepp component tree, not a browser page.

Consequence: any "scan a QR" or "upload a photo" step must happen **outside** the Mini Program. The realistic options are:

1. The user gets the value elsewhere and **pastes it** into a `TextInput`.
2. The app **generates** the value from structured input (for example account details).
3. A `Link` opens a **hosted helper page** that uses the browser camera, decodes locally, and gives the user a copy button.
4. A backend pairing flow, only if the app already needs a server.

The Side Service cannot read the camera or photo library either. It can only `fetch` from a URL, download files, and convert images it downloaded.

## Pattern: phone configuration to watch

1. Settings App writes JSON to `settingsStorage`.
2. Side Service listens with `settingsStorage.addListener('change', ...)` or ZML `onSettingsChange`.
3. Side Service pushes the data to the Device App over BLE (`this.call` or `peerSocket`).
4. Device App caches it locally (`LocalStorage` or `@zos/fs`) so it survives later launches, even when the phone is away.
5. On launch, the Device App reads the cache first, then can request a fresh copy with `this.request({ method: 'GET_...' })`.

Keep the payload small. A few KB of JSON is fine over BLE messaging; use `TransferFile` only for real files and images.

## Opening it

The user reaches the Settings App from the app's page in the Zepp app. The exact path varies by Zepp app version. It does not appear as a separate phone app icon, and it is not launched from the watch.
