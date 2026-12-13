# Extension app types

Zepp OS Mini Programs can ship more than pages. The same project can register home-screen widgets, shortcut cards, custom keyboards, and workout plugins. Each extension is a separate entry point with its own constructor and `app.json` block.

## SecondaryWidget (Widget pages) and AppWidget (Shortcut Cards)

Both are optional and attach to a Mini Program. A project can have up to five Widget and Shortcut Card entries in total.

| Constructor | `app.json` module | Where the user sees it |
|---|---|---|
| `SecondaryWidget` | `secondary-widget` | Swipe left from the watchface |
| `AppWidget` | `app-widget` | Swipe right to the negative screen |

```json
{
  "module": {
    "secondary-widget": {
      "widgets": [
        {
          "path": "secondary-widget/index",
          "icon": "icon.png",
          "preview": "preview.png",
          "name": "my-widget",
          "runtime": { "type": "js" }
        }
      ]
    },
    "app-widget": {
      "widgets": [
        {
          "path": "app-widget/index",
          "icon": "icon.png",
          "name": "my-card",
          "runtime": { "type": "js" }
        }
      ]
    }
  }
}
```

```js
import { createWidget, widget, align, text_style } from '@zos/ui'

SecondaryWidget({
  build() {
    createWidget(widget.TEXT, {
      x: 96, y: 120, w: 288, h: 46,
      color: 0xffffff,
      text_size: 36,
      align_h: align.CENTER_H,
      align_v: align.CENTER_V,
      text_style: text_style.NONE,
      text: 'HELLO, Zepp OS'
    })
  }
})
```

Constraints:

- API_LEVEL 2.0+.
- The drawing area is bounded. Stay inside it and design with `px()`.
- Only click events are available. Gestures, swipe, and key events are not delivered.
- Scrolling and stacking widgets such as `SCROLL_LIST` and `VIEW_CONTAINER` are not available.
- `GROUP` is not available in Shortcut Cards.
- A tap normally launches the main Mini Program. Use the router to open the relevant page.
- SecondaryWidget support varies by device. Check the device table before promising it. Shortcut Cards are more widely available.

## Custom Keyboard Widget

A custom keyboard is an API_LEVEL 4.2 feature. It is a `DataWidget` attached to a host Mini Program, not a normal page.

```json
{
  "runtime": { "apiVersion": { "minVersion": "4.2", "compatible": "4.2", "target": "4.2" } },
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

- `type: 2` means custom keyboard. `name` is the language tag, for example `en-US` or `zh-CN`.
- A host app can register at most one keyboard widget today.
- The user enables it in System Settings > Preferences > Keyboard. Only one custom keyboard can be enabled at a time.
- Lifecycle is `onInit`, `build`, `onPause`, `onResume`, `onDestroy`. The widget enters `onPause` immediately after creation and resumes when the user selects it.
- The host app must include enable and switch guidance. Use `keyboard.isEnabled`, `keyboard.gotoSettings`, and `keyboard.isSelected`.
- `SYSTEM_KEYBOARD` (API_LEVEL 4.0) invokes the system keyboard; `inputType` can launch an enabled custom keyboard.
- The `keyboard` API from `@zos/ui` controls the text field, cursor, candidates, and completion.
- The keyboard widget can use most JS APIs but is not a full Mini Program page. Check the API limitations page before adding networking or background work.

Docs:

- Intro: https://docs.zepp.com/docs/guides/keyboard/intro/
- Quick start: https://docs.zepp.com/docs/guides/keyboard/quick-start/
- Samples: https://github.com/zepp-health/zeppos-samples/tree/main/application/4.2/t9-keyboard

## Workout Extension

A Workout Extension is a `DataWidget` that adds a screen to the system Workout app. It is an independent app with its own `appId`.

```json
{
  "runtime": { "apiVersion": { "minVersion": "3.6", "compatible": "3.6", "target": "3.6" } },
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

- `type: 1` means Workout Extension. `subType` is an array of sport types; `[]` means all sports.
- API_LEVEL 3.6+ and `minVersion: "3.6"`. The feature debuted in Zepp OS 3.5, but the published quick start sets the floor at 3.6.
- A host app can register at most one Workout Extension today.
- Lifecycle is the normal Mini Program lifecycle plus `onResume` and `onPause`.
- The extension is added inside the Workout app. On real hardware it does not appear in the app list.
- Use `SPORT_DATA` from `@zos/ui` for real-time workout data, and `getSportData` from `@zos/app-access` for the raw values.
- Layout around the system floating bar: 68 px on a 480 px round screen, 64 px on a 454 px round screen, 60 px on a 390 px square screen.
- Supported on Amazfit T-Rex 3, Cheetah Pro, Cheetah (round and square), T-Rex Ultra, and Falcon at launch. Check newer devices in the device table.

Docs:

- Intro: https://docs.zepp.com/docs/guides/workout-extension/intro/
- Quick start: https://docs.zepp.com/docs/guides/workout-extension/quick-start/
- Samples: https://github.com/zepp-health/zeppos-samples/tree/main/workout-extensions

## App Service and System Events

These are not separate app types. They are background entry points inside a normal app:

```json
{
  "permissions": ["device:os.bg_service", "event:os.weather.sun_rise"],
  "module": {
    "app-service": { "services": ["app-service/worker"] },
    "app-event": { "path": "app-service/worker" }
  }
}
```

See `device-app.md` for the `AppService` lifecycle, single-execution versus continuous running, and the API restrictions table.

## Watchface components

`watch-widget` modules add components to watchfaces. Their manifest and drawing model are covered in `watchfaces.md`, not here.
