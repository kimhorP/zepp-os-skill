# Watchfaces (brief)

A watchface is a second app type (`appType: "watchface"`) sharing the Zepp OS project and build tools. It draws a full-screen face and updates from sensor/time APIs. Most of the Mini Program guidance still applies, but watchface projects use a different module key and, in the watchface docs, the older global `hmUI` / `hmSensor` API style.

Docs:
- Quick start: https://docs.zepp.com/docs/watchface/watchface-quick-start/
- app.json: https://docs.zepp.com/docs/watchface/app-json/
- API index: https://docs.zepp.com/docs/watchface/api/hmUI/widget/IMG/
- Specification: https://docs.zepp.com/docs/watchface/specification/
- Sample: https://github.com/zepp-health/zeppos-samples/tree/main/watchface/1.0/color-world

## Two ways to make one

1. **Watchface Maker** — browser visual editor, no code: https://watchface.zepp.com/
2. **Zeus CLI project** — same workflow as a Mini Program (`zeus create`, `zeus dev`, `zeus preview`, `zeus build`), then replace the manifest and watchface entry.

Use the CLI when you need custom logic, animations, sensor data, or settings.

## app.json

```json
{
  "configVersion": "v3",
  "app": {
    "appId": 1000001,
    "appName": "My Watchface",
    "appType": "watchface",
    "version": { "code": 1, "name": "1.0.0" },
    "icon": "icon.png",
    "vender": "your-name",
    "description": "A sample watchface"
  },
  "runtime": {
    "apiVersion": { "minVersion": "1.0.0", "compatible": "1.0.0", "target": "1.0.1" },
    "type": 0
  },
  "permissions": [],
  "targets": {
    "gtr-3-pro": {
      "module": {
        "watchface": {
          "path": "watchface/index",
          "main": 1,
          "editable": 0,
          "lockscreen": 0,
          "photoscreen": 0
        }
      },
      "platforms": [
        { "name": "gtr3pro", "deviceSource": 229 },
        { "name": "gtr3pro", "deviceSource": 230 }
      ],
      "designWidth": 480
    }
  },
  "i18n": { "en-US": { "appName": "My Watchface" } },
  "defaultLanguage": "en-US"
}
```

- `module.watchface.path` points at the watchface entry (without `.js`).
- `main: 1` enables it as a home-page watchface; `0` disables.
- `editable`, `lockscreen`, `photoscreen` are numeric flags, `0` = unsupported.
- `targets` keys still name `assets/<target>.<st>/` directories.
- Use `appType: "watchface"`, not `app`; `module.page` is for apps.

## Drawing

The watchface API docs use global `hmUI` rather than `@zos/ui`:

```js
Page({
  build() {
    const img = hmUI.createWidget(hmUI.widget.IMG, {
      x: 125,
      y: 125,
      src: 'zeppos.png'
    })

    img.addEventListener(hmUI.event.CLICK_DOWN, () => {
      img.setProperty(hmUI.prop.MORE, { y: 200 })
    })
  }
})
```

- `hmUI.createWidget(type, params)`, `setProperty(hmUI.prop.MORE, {...})`, `getProperty`, `deleteWidget`.
- `IMG` requires `src`, `x`, `y`; optional `w`, `h`, `pos_x`, `pos_y`, `angle`, `center_x`, `center_y`. If `w`/`h` are omitted, the image's own size is used; IMG cannot be stretched independently.
- Use 24/32-bit PNG with RGB/RGBA.
- Rotate hands with `angle` around `center_x`/`center_y`, positioning with `pos_x`/`pos_y` inside the widget box.

Other watchface widgets and helpers are documented under the watchface API sidebar, including `TEXT`, `IMG`, `IMG_ANIM`, `CIRCLE`, `ARC`, `CANVAS`, `hmSensor`, `hmFS`, and `timer`.

## Data sources

Watchface sensor/time APIs live under `hmSensor` in the docs, e.g.:
- `hmSensor` TIME: https://docs.zepp.com/docs/watchface/api/hmSensor/sensorId/TIME/
- `hmFS.stat_asset`: https://docs.zepp.com/docs/watchface/api/hmFS/stat_asset/
- `timer.createTimer`: https://docs.zepp.com/docs/watchface/api/timer/createTimer/

Read the exact page for your target API_LEVEL; watchface docs mix v1/v2/v3 material. On newer projects, prefer the `@zos/*` modules used by Mini Programs when the page lists them as supported.

## Build and submit

```bash
zeus dev       # simulator
zeus preview   # real device via QR
zeus build     # package in dist/
```

Watchface submission: https://docs.zepp.com/docs/distribute/watchface/
