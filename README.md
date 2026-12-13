# Zepp OS Skill for Claude Code

A Claude Code skill that turns the official [Zepp OS docs](https://docs.zepp.com/docs/intro/) into working guidance for building **Amazfit Mini Programs and watchfaces** — project setup, `app.json`, device UI, side services, BLE messaging, file transfer, audio recording, and deployment.

The goal is a skill that helps Claude write code that actually runs on a Zepp OS watch, instead of guessing from stale v2 examples.

## What it covers

- **Mental model** — Device App / Side Service / Settings App, and why the watch cannot make HTTP requests.
- **API_LEVEL** — targeting the compatibility contract instead of watch models, with feature floors through 5.0 and the current device matrix.
- **Zeus CLI** — `create`, `dev`, `preview`, `build`, `bridge`, real-device install.
- **Project structure** — pages, layouts, `assets/<target>.<shape>/`, side service, settings, i18n.
- **`app.json`** — full schema: app, runtime, permissions, targets, modules, widgets, `data-widget`, watchface fields.
- **Device APIs** — App/Page lifecycle, router, page scroll, widgets, events, flex layout, screen adaptation, display, interaction, storage variants, file system, timers, sensors, App Service, System Events, Recorder, BLE central, crypto.
- **Side Service** — ZML and raw messaging, `fetch`, `settingsStorage`, `downloadFile`, `image.convert`, `TransferFile`.
- **Communication** — request/response vs one-way messages, ZML `BasePage`/`BaseSideService`, MessageBuilder, binary/JSON handling.
- **Settings App** — component props, renderer behavior, card layouts, phone-to-watch configuration.
- **Extensions** — SecondaryWidget, Shortcut Cards, Custom Keyboard Widget, Workout Extension.
- **Recipes** — a complete record → chunked upload → transcribe flow, permissions, cross-page data, grouped widgets, debugging, deployment.
- **Troubleshooting** — build-stage errors, qjsc/ZML compatibility, preview/install problems, simulator fixes, logs, Opus conversion.
- **Watchfaces** — manifest, `hmUI` drawing, sensor/time sources, submission.

## Install

Clone it into your personal skills directory:

```bash
git clone https://github.com/kimhorP/zepp-os-skill.git ~/.claude/skills/zepp-os
```

Or copy an existing checkout:

```bash
mkdir -p ~/.claude/skills
cp -r zepp-os ~/.claude/skills/
```

Claude Code reads the `name` and `description` from `SKILL.md`; the folder name does not have to match, but `zepp-os` is conventional.

## Use

The skill auto-triggers when a task mentions Zepp OS, Amazfit, Mini Programs, watchfaces, Zeus CLI, `app.json`, API_LEVEL, or watch-to-phone messaging.

You can also invoke it explicitly:

```
Use the zepp-os skill to scaffold a watch app that records audio and uploads it to my backend.
```

## Structure

```
zepp-os/
├── SKILL.md                    # the working guide Claude loads
└── references/
    ├── app-json.md             # manifest schema
    ├── api-levels-and-devices.md # API_LEVEL floors and device matrix
    ├── device-app.md           # lifecycle, widgets, storage, fs, sensors, App Service, Recorder
    ├── device-api-map.md       # module index and the APIs not in device-app.md
    ├── side-service.md         # ZML, raw messaging, fetch, storage, downloads, TransferFile
    ├── communication.md        # watch↔phone patterns and binary handling
    ├── settings-app.md         # phone settings renderer, components, layouts
    ├── extensions.md           # widgets, shortcut cards, custom keyboard, workout extension
    ├── recipes.md              # voice-note flow, permissions, cross-page data, debugging
    ├── troubleshooting.md      # build errors, qjsc/ZML, simulator, logs, audio conversion
    ├── distribution.md         # packaging, listing, icons, paid apps, review
    └── watchfaces.md           # watchface manifest, hmUI, data sources
```

`SKILL.md` stays scannable; the reference files carry the detail and are read only when needed.

## Scope and caveats

- Based on the **v3+ docs** (API_LEVEL 2.0–5.0). Older v1/v2 APIs are out of scope unless noted.
- Recommends **ZML** (`@zeppos/zml`) for messaging because it is what the current official samples use; raw BLE and MessageBuilder are documented as fallbacks. ZML 0.0.50 does not compile on zeus-cli 1.10.3, so the troubleshooting reference pins 0.0.43 for that toolchain.
- Records known documentation inconsistencies (stale `designWidth` vs `dw`, broken TransferFile samples, `res.body` being a string on some models, the `event:os.helath` typo) and corrected 2.0 APIs (`showToast` takes `content`, `queryPermission` returns an array, `createModal` uses `autoHide` and a `{ type }` click object).
- Two audio constraints worth knowing before designing a voice-note app: the Side Service has no filesystem API, so a file received with `TransferFile` cannot be read or uploaded; and the watch's `.opus` file uses a custom packet container that `ffmpeg` cannot open directly.
- Code samples are illustrative. Verify API_LEVEL and real-device behavior against your SDK and hardware.

## Contributing

Docs and SDKs change. If a page no longer matches the official docs, open an issue or PR with the page URL and the version/API_LEVEL you tested.

## License

MIT — see [LICENSE](LICENSE).
