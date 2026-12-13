# Settings App (phone-side UI)

The Settings App is the **only custom phone UI** a Mini Program gets. It runs inside the Zepp phone app, not as a separate app, and is built from a fixed set of render-function components. There is no DOM, no `window` or `document`, no `fetch`, no camera, no photo library, and no file picker.

Source pages:

- Framework: https://docs.zepp.com/docs/guides/framework/app-settings/intro/
- Register: https://docs.zepp.com/docs/guides/framework/app-settings/register/
- UI components: https://docs.zepp.com/docs/reference/app-settings-api/ui/text/
- Settings storage: https://docs.zepp.com/docs/reference/app-settings-api/settings-storage/

## Registration

Entry is `setting/index.js` by default, configured with `module.setting.path` in `app.json`.

```js
AppSettingsPage({
  build(props) {
    const codes = JSON.parse(props.settingsStorage.getItem('codes') || '[]')

    return View({ style: { padding: '16px', background: '#f4f4f6' } }, [
      Text({ style: { fontSize: '20px', fontWeight: '700' } }, 'My codes'),
      TextInput({
        label: 'Label',
        settingsKey: 'draftLabel',
        labelStyle: { fontSize: '13px', color: '#3a3a40' },
        subStyle: {
          height: '38px',
          width: '100%',
          background: '#f7f7f9',
          borderStyle: 'solid',
          borderColor: '#dcdce2',
          borderWidth: '1px',
          borderRadius: '8px',
          padding: '0 10px'
        }
      }),
      Button({
        label: 'Add code',
        style: {
          height: '42px',
          borderRadius: '10px',
          background: '#2f6fed',
          color: '#ffffff',
          marginTop: '12px'
        },
        onClick: () => {
          const label = props.settingsStorage.getItem('draftLabel')
          if (!label) return
          codes.push({ label })
          props.settingsStorage.setItem('codes', JSON.stringify(codes))
          props.settingsStorage.removeItem('draftLabel')
        }
      })
    ])
  }
})
```

- `build(props)` is the only lifecycle. `props.settingsStorage` is the same store the Side Service sees.
- `build` re-runs automatically whenever `settingsStorage` changes. Writing storage is how you update the view.
- Read storage at the top of `build`. Do not write storage from inside `build`; it triggers another build and can loop.
- Keep mutable state on the object (`this.state`) if you need it, but the storage value is the source of truth.

## How the renderer actually behaves

The Settings App is a small component renderer, not a webview. The defaults are plain, so make the layout explicit.

- **`Section` does not draw a card.** Its `title` and `description` render as plain text, and the description appears **after** its children. Use `Section` for semantic grouping only. Use `View` with a background, border radius, and padding for visual cards.
- **`TextInput` needs `subStyle` to show an input box.** With only `label`, the renderer can show the label and no visible field. Give the field `height`, `width: '100%'`, `borderStyle`, `borderColor`, `borderWidth`, and `borderRadius`. Use `labelStyle` for the label above it.
- **`Link` needs a child label.** `Link({ source })` alone can render nothing. Pass text or a component as the second argument:
  ```js
  Link({ source: 'https://example.com' }, [Text({ style: { color: '#2f6fed' } }, 'Open the helper')])
  ```
- **`View` is the layout primitive.** It accepts CSS-like properties in camelCase: `display: 'flex'`, `flexDirection`, `alignItems`, `justifyContent`, `padding`, `margin`, `width`, `height`, `background`, `borderRadius`, `borderStyle`, `borderColor`, `borderWidth`, `fontSize`, `fontWeight`, `lineHeight`, `color`.
- **`View` accepts nested arrays and plain strings as children.** `View({}, ['Some text'])` works. This is useful for simple rows.
- **`Text` takes a string as the second argument.** `Text({ bold: true }, 'User: ')` is valid. Nested arrays are also accepted.
- **Use `Toast` for transient feedback.** Do not store a permanent error section at the top of the page. A toast can be shown with `{ message, visible: true, duration: 2500, onClose }`.
- **The page can scroll.** Keep cards in a single vertical `View` with bottom padding. Do not use absolute positioning for normal content.

## Components

Documented components: `Text`, `TextInput`, `Button`, `Toggle`, `Select`, `Slider`, `Image`, `TextImageRow`, `Link`, `Section`, `View`, `Toast`, `Auth`.

| Component | Key props |
|---|---|
| `Text` | `style`, `align`, `bold`, `italic`, `paragraph`; second arg is the content |
| `TextInput` | `label`, `labelStyle`, `subStyle`, `value`, `placeholder`, `multiline`, `rows`, `disabled`, `bold`, `onChange`, `settingsKey` |
| `Button` | `label`, `color` (`default`, `primary`, `secondary`), `style`, `onClick` |
| `Toggle` | `label`, `value`, `settingsKey`, `onChange` |
| `Select` | `label`, `options`, `value`, `settingsKey`, `onChange` |
| `Slider` | `label`, `min`, `max`, `step`, `value`, `settingsKey`, `onChange` |
| `Image` | `src` (URL or base64), `alt`, `width`; display only |
| `TextImageRow` | `label`, `sublabel`, `icon`, `iconColor`, `rounded`, `iconRight` |
| `Link` | `source`; pass a child label |
| `Section` | `title`, `description`, `style`; children as second arg |
| `View` | `style`, `onClick`; children as second arg |
| `Toast` | `message`, `visible`, `duration`, `horizontal`, `vertical`, `onClose` |
| `Auth` | OAuth account-linking component |

`TextInput` with `settingsKey` writes its value to settings storage as the user types. `value` and `onChange` are the controlled alternative. Do not use both unless you have tested the focus behavior.

## What it cannot do

- **No camera and no photo library.** There is no component or API to take a photo or pick an image.
- **No file picker.** No `<input type="file">`, because there is no DOM.
- **No network.** Only the Side Service can `fetch`.
- **No clipboard API.** The user can still long-press a `TextInput` and paste with the OS keyboard.
- **No arbitrary HTML or WebView.** It is a Zepp component tree, not a browser page.

Consequence: any "scan a QR" or "upload a photo" step must happen **outside** the Mini Program. The realistic options are:

1. The user gets the value elsewhere and **pastes it** into a `TextInput`.
2. The app **generates** the value from structured input.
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

## Debugging the Settings App

- Use `console.log` in `setting/index.js`. The simulator has a Settings App console.
- Real-hardware Settings App logs are not available in the current Zepp app. Test the same logic in the simulator.
- If the page is blank, check for a thrown error in `build`. A missing component global or an invalid style object can stop the whole tree.
- When changing layout, rebuild and reopen the settings page. It does not hot reload like a device page on every simulator refresh.
