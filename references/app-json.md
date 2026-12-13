# app.json reference (Zepp OS v3+)

`app.json` is the Mini Program manifest. It declares identity, runtime floor, permissions, per-device targets, and which modules (device pages, side service, settings, widgets) are compiled.

Source: https://docs.zepp.com/docs/reference/app-json/

## Top-level fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `configVersion` | string | yes | `v3` for current docs. `v1` is deprecated. |
| `app` | object | yes | Identity and version. |
| `runtime` | object | yes | API version and loader type. |
| `permissions` | string[] | yes | Every permission an API call needs. Can be `[]`. |
| `targets` | object | yes | One key per device/build target. |
| `i18n` | object | yes | Localized app names and strings. |
| `defaultLanguage` | string | yes | Fallback locale, e.g. `en-US`. |
| `debug` | boolean | no | Default `false`. |

## `app`

| Property | Type | Required | Notes |
|---|---|---|---|
| `appId` | number | yes | Unique app ID. Use the one assigned in the developer console. |
| `appName` | string | yes | Display name. |
| `appType` | string | yes | `app` or `watchface`. |
| `version.code` | number | yes | Integer, must increase per release. |
| `version.name` | string | yes | Semver string, e.g. `1.0.1`. |
| `icon` | string | no | Path; a default is used if omitted. |
| `vender` | string | yes | Developer name. |
| `venderId` | number | no | Developer ID. |
| `cover` | string[] | no | Preview images, mainly watchfaces. |
| `description` | string | yes | Short description. |

```json
{
  "app": {
    "appId": 1000089,
    "appName": "Voice Notes",
    "appType": "app",
    "version": { "code": 1, "name": "1.0.0" },
    "icon": "icon.png",
    "vender": "your-name",
    "description": "Record a note, transcribe it on the phone."
  }
}
```

## `runtime`

| Property | Type | Required | Notes |
|---|---|---|---|
| `apiVersion.minVersion` | string | yes | Minimum API_LEVEL. Installs/upgrades are blocked below it. |
| `apiVersion.compatible` | string | no | Compatibility level. |
| `apiVersion.target` | string | no | Target SDK/runtime. |
| `type` | number \| string | no | `0` QuickJS JS (default), `1` C interpreter, `2` QuickJS bytecode. |

```json
{
  "runtime": {
    "apiVersion": { "minVersion": "3.0", "compatible": "3.0", "target": "3.0" }
  }
}
```

API_LEVEL compares numerically by part: `3.1 > 3.0 > 2.98 > 2.1 > 2.0`. Target API_LEVEL, not firmware version or watch model. `minVersion` is the install floor; `compatible` and `target` are build metadata. See `api-levels-and-devices.md`.

`runtime.type` is normally omitted. The Zeus build rewrites it to the compiled form (`js`, `c`, or `bin`) after QJSC runs.

## `permissions`

```json
{ "permissions": ["data:os.device.info", "device:os.local_storage"] }
```

- A call whose permission is not listed throws at runtime with the required code in the message.
- Permissions are declared statically. Dynamic grants exist for special permissions (e.g. `device:os.bg_service`) with `queryPermission` / `requestPermission` from `@zos/app`.
- Known codes encountered in the docs:
  - `data:os.device.info` — `getDeviceInfo()`
  - `device:os.local_storage` — `LocalStorage`, `ShareLocalStorage`
  - `device:os.bg_service` — continuous background App Service
  - `data:user.info` — `getProfile()`
  - `data:user.hd.step` — `Step` sensor
  - `data:user.hd.heart_rate` — `HeartRate` sensor
  - `device:os.accelerometer` — `Accelerometer`
  - `device:os.geolocation` — `Geolocation`
  - `event:os.weather.sun_rise` (and other system events) — receiving that System Event

`queryPermission` returns an array, not a boolean: `0` not authorized, `1` unknown, `2` authorized. Check `status[0] === 2` before calling a protected API.

## `targets`

Each key is a build target and **must match the `assets/<key>.<st>/` directory name**.

| Property | Type | Required | Notes |
|---|---|---|---|
| `module` | object | yes | Which modules are built for this target. |
| `platforms` | object[] | yes | Screen/device selection. |
| `designWidth` | number | yes (per reference) | Baseline design width for `px()`. |

`platforms[]`:

| Property | Type | Notes |
|---|---|---|
| `name` | string | Developer label. |
| `deviceSource` | number | Device ID; required in v2, optional in v3. |
| `st` | string | Screen shape: `r` round, `s` square, `b` band. |
| `sr` | string | Width qualifier, e.g. `w320`, `w432`. |
| `dw` | number | Per-platform design width; used in current samples, e.g. `390`. |

Use either the v2 `deviceSource` model or the v3 `st` / `sr` / `dw` model. Do not mix them in one target. A v2 numeric ID only matches one model; a v3 screen qualifier matches every device with that shape and width. Check the device table before converting.

```json
{
  "targets": {
    "bip6": {
      "module": {
        "page": { "pages": ["page/home/index.page"] },
        "app-side": { "path": "app-side/index" },
        "setting": { "path": "setting/index" }
      },
      "platforms": [{ "st": "s", "dw": 390 }],
      "designWidth": 390
    },
    "round": {
      "module": {
        "page": { "pages": ["page/home/index.page"] },
        "app-side": { "path": "app-side/index" }
      },
      "platforms": [{ "st": "r", "dw": 480 }],
      "designWidth": 480
    }
  }
}
```

Resource folders for the example above: `assets/bip6.s/` and `assets/round.r/`.

The app.json reference lists `designWidth` at target level, while current v3 samples put `dw` inside each `platforms` entry. Both appear in the docs; match what `zeus create` generates for your SDK version, and keep the `assets/` names consistent with the target key + `st`.

## `module` (inside each target)

| Property | Type | Required | Notes |
|---|---|---|---|
| `page` | object | when `appType` is `app` | Device app pages. |
| `app-side` | object | no | Side Service. |
| `setting` | object | no | Settings App. |
| `app-service` | object | no | Background services (v3). |
| `app-event` | object | no | System-event receiver (v3). |
| `app-widget` | object | no | Shortcut cards. |
| `secondary-widget` | object | no | SecondaryWidget. |
| `watchface` | object | when `appType` is `watchface` | Watchface config. |
| `shortcut` | object | no | Jump-to-app descriptor; mutually exclusive with `page`. |
| `watch-widget` | object | no | Watchface components. |
| `data-widget` | object | no | Custom keyboard (v4.2) or Workout Extension (v3.6). |

### `page`

```json
{ "page": { "pages": ["page/home/index.page", "page/detail/index.page"] } }
```

- At least one page.
- The first is the default entry.
- Paths use the file basename without `.js`.

### `app-side` and `setting`

```json
{
  "app-side": { "path": "app-side/index" },
  "setting": { "path": "setting/index" }
}
```

Both paths omit the `.js` extension.

### `app-service` and `app-event`

```json
{
  "app-service": { "services": ["app-service/worker"] },
  "app-event": { "path": "app-service/worker" }
}
```

- `services[]` paths omit `.js`.
- Continuous services also need the `device:os.bg_service` permission.
- `app-event.path` points at the service that handles System Events.

### Watchface fields

```json
{
  "watchface": {
    "path": "watchface/index",
    "main": 1,
    "editable": 0,
    "lockscreen": 0,
    "photoscreen": 0
  }
}
```

`main`, `editable`, `lockscreen`, `photoscreen` are numeric flags; `0` means not supported/none.

### Widgets

```json
{
  "app-widget": {
    "widgets": [
      { "path": "app-widget/index", "icon": "icon.png", "name": "my-widget", "runtime": { "type": "js" } }
    ]
  },
  "secondary-widget": {
    "widgets": [
      { "path": "secondary-widget/index", "icon": "icon.png", "preview": "preview.png", "name": "my-secondary", "runtime": { "type": "js" } }
    ]
  }
}
```

Widget entry fields:

| Field | Notes |
|---|---|
| `path` | Entry file, without `.js`. |
| `icon` | Icon shown in the system picker. |
| `preview` | Preview image for SecondaryWidget. |
| `name` | Internal name; the display name comes from `appName` / i18n. |
| `runtime.type` | Use `"js"` for normal widgets. |

A project can have up to five Widget and Shortcut Card entries in total. Widget code uses `SecondaryWidget` or `AppWidget` instead of `Page`. See `extensions.md`.

### `shortcut`

`shortcut` is mutually exclusive with `page`. Use it for a package that only provides a jump target, not a normal page tree.

```json
{
  "shortcut": {
    "scheme": "dapp",
    "appLangType": 0,
    "appId": 1000089,
    "path": "page/home/index.page",
    "params": "from=shortcut"
  }
}
```

- `appLangType`: `0` JS Mini Program, `1` native app.
- `appId` is required when `appLangType` is `0`.

### `data-widget`

`data-widget` registers a Custom Keyboard Widget (API_LEVEL 4.2) or a Workout Extension (API_LEVEL 3.6+).

Custom keyboard:

```json
{
  "module": {
    "data-widget": {
      "widgets": [
        {
          "name": "English",
          "path": "data-widget/index",
          "icon": "icon.png",
          "runtime": {
            "ability": [
              { "name": "en-US", "type": 2, "subType": [] }
            ]
          }
        }
      ]
    }
  }
}
```

Workout Extension:

```json
{
  "module": {
    "data-widget": {
      "widgets": [
        {
          "path": "pages/plugin1",
          "name": "my-workout",
          "icon": "icon.png",
          "runtime": {
            "ability": [
              { "type": 1, "subType": [] }
            ]
          }
        }
      ]
    }
  }
}
```

- `type: 2` is a custom keyboard; `name` is the language tag.
- `type: 1` is a Workout Extension; `subType` is an array of sport types, and `[]` means all sports.
- Both currently allow one widget per host app.
- Set `minVersion` to `4.2` for a keyboard and `3.6` for a workout extension.
- See `extensions.md` for constructors, lifecycles, and constraints.

## `i18n` and `defaultLanguage`

```json
{
  "i18n": {
    "en-US": { "appName": "Voice Notes" },
    "zh-CN": { "appName": "语音笔记" }
  },
  "defaultLanguage": "en-US"
}
```

Page and settings translations live in `<dir>/i18n/<locale>.po`; app-level strings live here. `defaultLanguage` should not be empty.

## Complete working example

```json
{
  "configVersion": "v3",
  "app": {
    "appType": "app",
    "appId": 20001,
    "appName": "Voice Notes",
    "version": { "code": 1, "name": "1.0.0" },
    "icon": "icon.png",
    "vender": "your-name",
    "description": "Record a note and transcribe it on the phone."
  },
  "runtime": {
    "apiVersion": { "minVersion": "3.0", "compatible": "3.0", "target": "3.0" }
  },
  "permissions": ["data:os.device.info", "device:os.local_storage"],
  "targets": {
    "bip6": {
      "module": {
        "page": { "pages": ["page/home/index.page"] },
        "app-side": { "path": "app-side/index" },
        "setting": { "path": "setting/index" }
      },
      "platforms": [{ "st": "s", "dw": 390 }],
      "designWidth": 390
    }
  },
  "i18n": { "en-US": { "appName": "Voice Notes" } },
  "defaultLanguage": "en-US",
  "debug": false
}
```
