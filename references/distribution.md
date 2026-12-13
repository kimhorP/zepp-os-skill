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

- **Icon:** 240x240 PNG, transparent background, used in the console and store.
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

## Unknowns to confirm in the console

- No developer fee and no paid-app mechanism are documented. Treat the store as free apps unless the console says otherwise.
- There is no public review-rules page beyond the submission guide. For account or policy questions, contact developer@zepp.com.
- `developer.zepp.com` is sometimes mid-rebuild with disabled buttons. The console and https://docs.zepp.com/docs/distribute/ are the reliable sources.

## Watchfaces

Watchfaces use the same console but a separate submission page: https://docs.zepp.com/docs/distribute/watchface/. They use `appType: "watchface"` and `module.watchface.path` instead of `module.page`.
