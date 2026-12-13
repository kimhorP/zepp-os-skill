# Build and publish

Two distribution channels, and they are not the same:

- **Developer Mode (`zeus preview`)**: scan a QR from the Zepp app. No review, no listing. Every tester must enable Developer Mode and scan a fresh QR. Use it for hardware testing, not for users.
- **App Marketplace**: public listing through the Zepp developer console. Review required. This is the only path that reaches normal Amazfit users.

## Console and package

1. Sign in at https://console.zepp.com (register at https://user.zepp.com).
2. Create the app in the console and copy the assigned `appId`.
3. Set `app.appId` in `app.json` to the console `appId`, and set `app.vender` to the developer name. Scaffold values such as `20001` and `zepp` are placeholders and are not publishable.
4. The developer nickname shown in the store comes from Account Center, Account Information, Nickname. A nickname change appears only after a later review passes.
5. `zeus build` produces the ZAB package in `dist/`. The `appId` in the package must match the console app.
6. `version.code` must increase for every release. The console auto-detects the supported devices and version from the uploaded package.
7. The app name must not be used by another app you developed.

Build notes:

- `zeus build` embeds intermediate products (`.ip-package`) in the `.zab`, which can make it about 9 MB. Run `zeus prune --ip` for a device-specific package, usually around 1 MB.
- In Zeus 1.9.3, `app.icon` is resolved under `assets/<target>.<st>/icon.png`, not the project root. Put the icon in the shape folder, or copy it there from the asset script.
- The launcher name comes from `app.appName` and the matching `i18n.<locale>.appName`. Update both when renaming an app.

## Listing fields

Basic information: country/region, category, package (ZAB), supported devices (auto-detected), version (auto-detected), language, icon, privacy statement, calling permissions, and whether the package includes an SDK.

Per language: app name, profile, details, and profile preview image.

Assets:

- **Store icon:** 240x240 PNG, transparent background, used in the console and store. The artwork should be a circle with transparent margins; do not fill the transparent area.
- **System icon:** 248x248 px, made of 240x240 px of content plus a 4 px transparent safety zone on all four sides. Avoid pure black or near-black backgrounds, because the system background is black and the icon outline disappears. Do not put transparency inside the artwork.
- **Screenshots:** 360x360 PNG, transparent background, three or more recommended. Circular and rectangular devices have different layout rules.
- **Privacy statement:** text that fully describes how the app collects, uses, and shares user and device data. A local-only app should say it collects nothing and stores data on the device.
- **Calling permissions:** select the data permissions the app needs, or "None".
- **SDK declaration:** if the package includes an SDK, name it and state its purpose.

The docs show the category choices only in an image. Read the actual list in the console.

## Review

- Review is typically **1 to 5 working days**.
- If rejected, read the reason, choose Edit, fix, and resubmit.
- Approved apps ship updates through **Version Upgrade**. Keep `version.code` increasing.
- The app must be usable without a private account or real customer data. Ship demo or sample data so a reviewer can exercise the main flow.
- Avoid trademark logos and "official" claims you cannot support. A misleading category or listing is a rejection reason.

## Paid apps and in-app purchases

- Paid Mini Programs and watchfaces are restricted. Only **certified corporate developers in Mainland China** can submit them through the official Zepp Store channel, and those works can be listed outside Mainland China.
- Payment is handled by the Apple App Store or Google Play. The documented tiers are $1.99 / $2.99 / $3.99 (or EUR equivalents).
- Zepp Health takes 15 percent after the platform's 30 percent: the developer receives about 55 percent.
- Outside Mainland China, paid watchfaces are not supported through the official channel.
- In-app purchases are allowed if the payment method is explained at submission. Common options are Kiezelpay or a QR reward scheme.
- For corporate certification, contact Zepp OS staff through the developer community.

## Testing and support

- **Test simulator:** Zepp OS can invite developers to a test build. The simulator has a hidden test-number field; the official FAQ describes the hover-and-click location. Test builds install alongside the stable simulator.
- **Developer logs:** Zepp app > Profile > Settings > About, tap the Zepp icon seven times to enable developer mode. The Mini Program icon opens device and Side Service logs. Settings App logs are not available on real hardware.
- **Screenshots and API_LEVEL:** the same developer mode screen has a screenshot button and Device information.
- **User feedback:** Zepp app > Profile > User feedback. Include problem description, reproduction steps, expected behavior, and both device and app logs.
- **Simulator login:** third-party authorization is not supported. Bind an email to the Zepp account, log out, use Forgot Password to set a password, then sign in with email and password.

## Unknowns to confirm in the console

- There is no public review-rules page beyond the submission guide. For account or policy questions, contact developer@zepp.com.
- `developer.zepp.com` is sometimes mid-rebuild with disabled buttons. The console and https://docs.zepp.com/docs/distribute/ are the reliable sources.

## Watchfaces

Watchfaces use the same console but a separate submission page: https://docs.zepp.com/docs/distribute/watchface/. They use `appType: "watchface"` and `module.watchface.path` instead of `module.page`.
