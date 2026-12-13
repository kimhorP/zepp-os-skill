# Troubleshooting

Start with the exact error and the build stage. Zeus prints one prefix per stage:

| Prefix | Stage |
|---|---|
| `[ROLLUP]` | JS bundling |
| `[RESIZE]` / `[PNG2TGA]` | Assets |
| `[QJSC]` | Bytecode compilation for the watch |
| `[INFO] getting package` | ZAB packaging and upload |

A failure in `[QJSC]` means the bundled JavaScript is valid for Node or the browser but not for the watch runtime.

## `[QJSC] SyntaxError: invalid property name`

Seen on zeus-cli 1.10.3 with `@zeppos/zml` 0.0.50:

```
[QJSC] Compiling JS files...
SyntaxError: invalid property name
    at app.js:1
```

Cause: the qjsc binary shipped with zeus-cli 1.10.3 is **QuickJS Compiler 2020-07-05**. ZML 0.0.50 bundles a class field named `set`:

```js
var J = class {
  set = new Set();
  add(e) { this.set.add(e) }
}
```

QuickJS 2020 reads `set` as the start of a setter declaration and expects a property name after it, so it reports `invalid property name`. The Zeus bundler's `rollup-plugin-esbuild` has a default `exclude: /node_modules/`, so ZML's dist is never transpiled. The device build uses `target: "ES2020"`, which would lower class fields, but the exclude wins.

Fix: pin ZML to a version whose bundle uses constructor assignments:

```bash
npm i @zeppos/zml@0.0.43 --save-exact
```

0.0.43 keeps `BaseApp`, `BasePage.request`, `BaseSideService`, and `settingsLib`. Its bundle writes `this.set = new Set` in the constructor and compiles cleanly. 0.0.50 is the release that introduced the class fields.

If you must stay on 0.0.50, patch the bundled `dist/zml-app.js` and `dist/zml-side.js` after install, replacing each `set = new Set()` field with a `constructor` assignment, and re-apply the patch after every `npm install`. Pinning is safer.

### Reproduce the failing construct

The qjsc binary is at:

```
$(npm root -g)/@zeppos/zeus-cli/node_modules/@zeppos/qjsc-linux-x64/bin/qjsc
```

Compile the bundled file directly:

```bash
"$QJSC" -c -o /tmp/out.c dist/<target>/device/app.js
```

If the error points at line 1, pretty-print the bundle with esbuild from the zeus-cli dependency tree and compile again:

```bash
node -e '
const fs = require("fs")
const esbuild = require(process.argv[1] + "/esbuild")
const src = fs.readFileSync("dist/<target>/device/app.js", "utf8")
fs.writeFileSync("/tmp/app.pretty.js", esbuild.transformSync(src, {
  loader: "js", format: "esm", minify: false, target: "esnext"
}).code)
' "$(npm root -g)/@zeppos/zeus-cli/node_modules"
"$QJSC" -c -o /tmp/out.c /tmp/app.pretty.js
```

The error line then points at the offending construct.

## `[QJSC] SyntaxError: unsupported keyword: export`

You compiled a raw ESM file with qjsc as a script. The real build bundles the file first. If you are testing a package's `dist` by hand, add `-m`:

```bash
qjsc -m -c -o /tmp/out.c node_modules/@zeppos/zml/dist/zml-app.js
```

Older ZML releases pass `-m`; 0.0.50 fails earlier on the class field.

## Install and preview problems

- **Wrong device or no device in the list.** Check `app.json.platforms` or `targets`. With v3 config, `st` / `sr` / `dw` must match the watch. With v2 samples, check `deviceSource` against the official device table. A package only previews on a model it declares.
- **QR scan does not install.** The BLE transfer channel is busy while Zepp syncs data or a firmware update. Wait for the sync to finish, then scan again. Also check `minVersion` against the watch's API_LEVEL.
- **`App is not installed` after a rename.** The `appId` in `app.json` must match the console app. Preview builds use a temporary package, but the name and id must still be consistent.
- **`authorization not obtained`.** Add the exact permission code named in the error to `app.json.permissions`, then rebuild. Some permissions also need a runtime grant with `requestPermission`.
- **Icon error.** Zeus 1.9.3+ resolves `app.icon` under `assets/<target>.<st>/icon.png`, not the project root. Copy the source icon into each shape folder. The system icon is 248 x 248 px: 240 x 240 content plus a 4 px transparent safety zone. Avoid pure black backgrounds and transparency inside the artwork.

## Runtime problems

- **Black screen, no error.** Page lifecycle errors are not always surfaced. Wrap `build()` in `try/catch` and draw a full-screen `FILL_RECT` plus a `TEXT` with `e.message` and a stage label. Log the stack line by line.
- **`cannot read property ... of null` in `build()`.** Do not assign a new object to `this.state` in `onInit`. The framework owns `state`. Use a normal property such as `this.model`, or mutate fields on the initial state object.
- **Widget creation aborts the page.** Round `px()` values to integers. Do not pass `undefined` handlers (`click_down`, `move`, `click_up`). Avoid empty text and zero `char_space` until tested.
- **Image does not load.** `src` is relative to the flattened asset root. `assets/default.s/khmer/bg.png` is referenced as `src: 'khmer/bg.png'`.
- **Text is too small on a watch.** Widget `text_size` is in device pixels. A 15 px label is tiny on a 390 x 450 screen. Use roughly 22 to 30 px for body text and 30 to 40 px for titles, then check on the real device.
- **Settings page looks like plain text.** `Section` title and description render as plain text and descriptions appear after their children. Use `View` cards with CSS-like styles, give `TextInput` a `subStyle` with border, height, and width, and give `Link` a visible child label. See `settings-app.md`.
- **App Service does nothing.** Single execution is limited to 600 ms and has no `setTimeout`, no `@zos/ui`, and no high-power sensors. Use `createSysTimer` (4.0) for background timing, or drive the work from an alarm or notification.

## Simulator on Linux

- Install the `.deb` with administrator rights. It installs to `/opt/simulator`.
- Run the firmware setup from its own directory:
  ```bash
  cd /opt/simulator/resources/firmware
  sudo ./setup_for_linux.sh
  ```
  The script checks `qemu_linux/qemu-system-arm` relative to the current directory.
- Electron sandbox error: `sudo chmod 4755 /opt/simulator/chrome-sandbox`.
- Ubuntu 24.04 and newer need compatibility links:
  ```bash
  sudo ln -sf /usr/lib/x86_64-linux-gnu/libaio.so.1t64 /usr/lib/x86_64-linux-gnu/libaio.so.1
  sudo ln -sf /usr/lib/x86_64-linux-gnu/libcapstone.so /usr/lib/x86_64-linux-gnu/libcapstone.so.4
  sudo ldconfig
  ```
  Install `libxss1`, `libcapstone5` (or `libcapstone4`), `libsdl2-dev`, and `libaio-dev` as needed.
- Ubuntu 26.04 notes use the same libraries plus the `libcapstone.so.4` and `libaio.so.1` links.
- After a simulator major upgrade, delete `~/.zepp` and reinstall if the device emulator list is empty.
- The simulator does not support third-party login. Bind an email to the Zepp account, log out, use Forgot Password to set a password, then log in with email and password.
- If the device emulator will not start on Windows, the Windows username may contain characters outside `[A-Za-z0-9]`. Create a simple user or reinstall under it.

## Windows QR code display

If the QR code prints as garbled blocks in Windows Terminal, enable the system UTF-8 option: Control Panel > Region > Administrative > Change system locale > check "Beta: Use Unicode UTF-8 for worldwide language support", then reboot and run `zeus preview` again.

## Logs

- Simulator: Console panel for the Device App, a separate Side Service window, and a Settings App console.
- Real watch: enable developer mode in Zepp app (Profile > Settings > About, tap the Zepp icon seven times). The Mini Program icon opens the log screen. Start collecting logs, then run the flow. Settings App logs are not available on real hardware in the current Zepp app.
- Screenshots and API_LEVEL: the same developer mode screen has a screenshot button and a Device information entry.
- User feedback: Zepp app > Profile > User feedback. Include problem description, reproduction steps, and expected behavior. Check device and app logs before uploading.

## Opus to WAV or MP3

Watch recordings are Opus at 16 kHz, mono, with 16-bit little-endian PCM inside the packets. The file is **not an Ogg Opus file**: each packet is framed as a 4-byte big-endian payload length, a 4-byte header, then the Opus payload. `ffmpeg -i file.opus` fails on it, so decode the packets first with the scripts below.

Node.js:

```js
// npm i opusscript wav
const OpusScript = require('opusscript')
const fs = require('node:fs')
const wav = require('wav')

function opus2wav(input, output, rate = 16000, channels = 1) {
  const decoder = new OpusScript(rate, channels, OpusScript.Application.AUDIO)
  const data = fs.readFileSync(input)
  const chunks = []
  for (let pos = 0; pos < data.byteLength;) {
    const len = data.readUInt32BE(pos)
    const payload = data.subarray(pos + 8, pos + 8 + len)
    chunks.push(decoder.decode(payload))
    pos += 8 + len
  }
  const writer = new wav.FileWriter(output, { channels, sampleRate: rate, bitDepth: 16 })
  writer.write(Buffer.concat(chunks))
  writer.end()
}

opus2wav('userContent.opus', 'userContent.wav')
```

Command line:

```bash
./opus_demo -d 16000 1 userContent.opus userContent.pcm
ffmpeg -f s16le -ar 16000 -ac 1 -i userContent.pcm userContent.wav
```

Use ffmpeg.wasm if the conversion must happen in a browser.

## Triage checklist

1. Does the build reach `[QJSC] 3 files, ... done`?
2. Is `minVersion` at or below the test device's API_LEVEL?
3. Is every page listed in `app.json.module.page.pages`?
4. Does each target have an `assets/<target>.<st>/` folder with an icon?
5. Is every permission code in `app.json.permissions`?
6. Does the page draw a visible error when `build()` throws?
7. Does the flow work with the phone disconnected?
8. Did you restore brightness and unregister listeners in `onDestroy`?

## Related references

- `api-levels-and-devices.md` for device compatibility.
- `settings-app.md` for the phone settings renderer.
- `recipes.md` for known documentation inconsistencies.
- `distribution.md` for icons and store review.
