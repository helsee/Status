# iOS 26 Status Bar for Android

A transparent, always-on-top status bar overlay for Android that recreates the look of the **iOS 26** status bar, with a second **Samsung One UI** style you can switch to at any time. The clock sits on the left; signal, Wi-Fi / network type and a rounded battery sit on the right. Everything is drawn from scratch on a canvas, so every size, margin and spacing can be tuned from the in-app settings.

> **Heads up:** this is an overlay. It draws on top of the stock Android status bar and does not replace it. See [Hiding the stock status bar](#hiding-the-stock-status-bar) for how to get a clean result.

---

## Table of contents

1. [Features](#features)
2. [Requirements](#requirements)
3. [Recommended companion apps (Shizuku and Cornice)](#recommended-companion-apps-shizuku-and-cornice)
4. [Installation](#installation)
5. [First-time setup](#first-time-setup)
6. [Hiding the stock status bar](#hiding-the-stock-status-bar)
7. [Settings reference](#settings-reference)
8. [What the indicators mean](#what-the-indicators-mean)
9. [Lock screen support](#lock-screen-support)
10. [Permissions explained](#permissions-explained)
11. [Building from source](#building-from-source)
12. [The SF Pro font](#the-sf-pro-font)
13. [Known limitations](#known-limitations)
14. [Troubleshooting](#troubleshooting)
15. [FAQ](#faq)
16. [Disclaimer](#disclaimer)

---

## Features

### Two visual styles

**iOS 26 style (default)**

- Bold clock on the left.
- Four signal bars, an optional network label (`LTE`, `5G`, `3G`, `E`, `2G`) and a Wi-Fi icon made of a rounded wedge dot and two thick arcs.
- Battery drawn as a thin outline with a rounded fill that follows the real charge level. Very low charge draws a short, rounded bar instead of a hairline.
- Optional **percentage mode** that turns the battery into the iOS 26 capsule: no outline, a straight-cut fill and the number inside.

**Samsung One UI style**

- Wi-Fi as a dot with three separated arcs, optionally followed by a small **5** or **6** when you are connected to a 5 GHz or 6 GHz network.
- Four thin, fully rounded signal bars.
- A wide capsule battery with the percentage always visible.
- On mobile data, the network type is drawn inside a rounded box with **download / upload arrows** below it. The arrows light up while data is actually moving.
- A **muted speaker icon** appears when the ringer is fully silenced (it is intentionally hidden in vibrate mode).

### Live indicators (both styles)

- **Battery colours:** green while charging, yellow in battery saver, red at 20 % or below. A lightning bolt is shown while charging.
- **Recording and call clock:** the clock sits in a **red capsule** during screen recording and in a **green capsule** during a call (cellular or VoIP).
- **Privacy dots:** an **orange** dot to the right of the battery while the microphone is in use, a **green** dot while the camera is in use. Camera wins if both are active, like on iOS.
- **Lock screen** support through an optional accessibility service.

### Fully adjustable

Vertical position, clock margin, right margin, clock size, icon size and the spacing between icon groups all have sliders. Changes apply live, within about two seconds, without restarting the service.

---

## Requirements

- Android **8.0 (API 26)** or newer.
- Permission to **draw over other apps**.
- Optional but recommended: the **phone state** permission (for the real signal level and the 5G / LTE label).
- Optional: the **accessibility service** (to show the bar on the lock screen).
- Optional: the `SFProDisplay-Bold.ttf` font file, if you want the exact iOS typography. Without it, the system bold font is used and the app tells you so on its main screen.

Nothing in this app requires root. **It does not require Shizuku, and it does not require Cornice** (see the next section for how they fit in).

---

## Recommended companion apps (Shizuku and Cornice)

This project works on its own, but it pairs well with two apps that the author uses day to day. Neither is required, and the overlay does not talk to either of them.

### Shizuku (recommended)

[Shizuku](https://shizuku.rikka.app/) lets apps use system-level APIs with ADB-level privileges, without root. It is useful here for one reason: **hiding the stock status bar icons** so you do not see two bars on top of each other. This overlay does not call Shizuku itself. You would use a separate Shizuku-enabled tool of your choice to hide the system icons, then let this overlay draw the replacement.

- Start Shizuku once per boot (wireless debugging on Android 11+, or via a computer over ADB).
- Grant Shizuku permission to the tool you use to hide the stock icons.
- Results depend on your device and ROM, because some manufacturers ignore these settings.

### Cornice (recommended)

The author runs **Cornice** side by side with this overlay and has seen **no conflicts**: both use overlay windows and they can coexist. If you already use Cornice for your screen's corner and edge styling, you can keep using it unchanged.

If you hit a layering problem between the two, use this app's **vertical position** and **side margin** sliders to nudge the bar until they sit together cleanly.

---

## Installation

You have two options.

### Option A: download a release

1. Open the **Releases** page of this repository.
2. Download `app-debug.apk` from the latest release.
3. Open the file on your phone and allow installs from your browser or file manager when asked.

### Option B: build the APK with GitHub Actions (no computer needed)

1. Fork or create a repository and add `.github/workflows/build.yml` from this project.
2. If you want the SF Pro typography, upload `SFProDisplay-Bold.ttf` to the **root** of the repository.
3. Commit. The workflow starts automatically.
4. Open the **Actions** tab, wait for the green check, open the run and download the `IosStatusBar-apk` artifact.
5. Unzip the artifact and install `app-debug.apk`.

The workflow copies the font from the repository root, or from any `.zip` in the repository that contains it. If it finds none, it builds anyway and prints a warning.

---

## First-time setup

1. Open **iOS Status Bar** from your launcher.
2. The app asks for **phone state** permission. Allow it. Without it the signal bars stay full and the network label never appears.
3. Look at the line near the top of the screen. It tells you whether the font was bundled:
   - `SF Pro Display Bold loaded` means the font is in the build.
   - A cross means the system font is used instead.
4. Tap **Start**. If you have not granted it yet, Android sends you to the **Display over other apps** page. Enable it for this app and press **Start** again.
5. Adjust the sliders until the bar sits where you want it.

A low-priority notification is shown while the overlay runs. Android requires this for foreground services, and it is what keeps the overlay alive in the background.

---

## Hiding the stock status bar

Because the overlay is transparent, the original status bar stays visible underneath. Ways to deal with it:

- **Hide the stock icons** with a Shizuku-enabled tool (see above) or an equivalent ADB command for your device. This gives the cleanest result.
- **Match positions.** Use **Vertical position**, **Clock left margin** and **Right margin** so the overlay clock and icons land exactly on top of the stock ones.
- **Accept the layered look.** On dark wallpapers with white text the overlap is often hard to notice.

Behaviour varies a lot between manufacturers, so test on your own device.

---

## Settings reference

| Setting | What it does | Range / default |
|---|---|---|
| White text | Switch off for black icons and text | on |
| Show battery percentage | Number inside the battery (iOS style) | off |
| Show network label with Wi-Fi | Also show `LTE` / `5G` while on Wi-Fi (iOS style) | off |
| Samsung style (One UI) | Switch to the Samsung layout | off |
| Wi-Fi band number (5 / 6) | Small band digit next to the Wi-Fi icon (Samsung style) | on |
| Vertical position | Moves the bar down (positive) or up (negative) | -20 to 40 dp, default 0 |
| Clock left margin | Distance from the left edge | 10 to 90 dp, default 36 |
| Right margin | Distance from the right edge | 5 to 90 dp, default 30 |
| Clock size | Size of the clock text | 10.0 to 26.0 sp, default 15.5 |
| Icon size | Scales every icon at once | 70 to 140 %, default 95 |
| Icon spacing | Gap between icon groups | 50 to 200 %, default 100 |

**Preview switches** let you see rarely visible states without triggering them for real:

- Show as screen recording (red clock)
- Show as in a call (green clock)
- Show microphone active (orange dot)
- Show camera active (green dot)

---

## What the indicators mean

| Indicator | Meaning |
|---|---|
| Green battery fill, bolt | Charging |
| Yellow battery fill | Battery saver is on |
| Red battery fill | 20 % or less |
| Red capsule behind the clock | Screen is being recorded |
| Green capsule behind the clock | Phone call or voice / video call in progress |
| Orange dot right of the battery | Microphone in use |
| Green dot right of the battery | Camera in use |
| Boxed `5G` / `LTE` with arrows (Samsung) | Mobile data type; arrows brighten with traffic |
| Crossed speaker (Samsung) | Ringer is fully silent |
| Small `5` or `6` by the Wi-Fi icon (Samsung) | Connected on 5 GHz or 6 GHz |

---

## Lock screen support

Android hides ordinary overlay windows behind the lock screen. To get around that, the app includes an optional **accessibility service** that draws the same bar as an accessibility overlay, which many devices show above the lock screen.

1. Open the app and tap **Show on lock screen (Accessibility)**.
2. In the list, find **iOS Status Bar** and turn it on.
3. On Android 13 and later, sideloaded apps may show a greyed-out toggle. Open the app's info page, use the three-dot menu and choose **Allow restricted settings**, then go back and enable the service.

When the accessibility service is active it takes over drawing, and the normal overlay service stops to avoid a double bar. To turn the bar off in that mode, disable the service in Accessibility settings.

The service does **not** read screen content. Its configuration declares no content access.

Lock screen display depends on your manufacturer and Android version. It is not guaranteed on every device.

---

## Permissions explained

| Permission | Why it is needed |
|---|---|
| `SYSTEM_ALERT_WINDOW` | Draws the bar over other apps |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE` | Keeps the overlay running in the background |
| `POST_NOTIFICATIONS` | The foreground service notification on Android 13+ |
| `READ_PHONE_STATE` | Signal level, network type and call state |
| `ACCESS_WIFI_STATE`, `ACCESS_NETWORK_STATE` | Wi-Fi presence, signal strength and band |
| `DETECT_SCREEN_RECORDING` | Optional screen recording detection on Android 15+ |
| Accessibility service | Optional, only for the lock screen overlay |

The app has no internet permission and sends no data anywhere.

---

## Building from source

The project is a standard Android Gradle project written in Kotlin with **no third-party libraries**.

| Tool | Version |
|---|---|
| JDK | 17 |
| Gradle | 8.5 |
| Android Gradle Plugin | 8.2.2 |
| Kotlin | 1.9.22 |
| compileSdk / targetSdk | 34 |
| minSdk | 26 |

```text
app/src/main/
├── AndroidManifest.xml
├── assets/SFProDisplay-Bold.ttf      (optional, see below)
├── java/com/xtech/iosstatusbar/
│   ├── MainActivity.kt               settings screen
│   ├── BarController.kt              window management and data gathering
│   ├── StatusBarService.kt           foreground overlay service
│   ├── BarAccessibilityService.kt    lock screen overlay
│   └── IosStatusBarView.kt           all drawing (iOS and Samsung styles)
└── res/                              launcher icon, strings, accessibility config
```

To build locally:

```bash
gradle assembleDebug
# output: app/build/outputs/apk/debug/app-debug.apk
```

---

## The SF Pro font

For the iOS look, the app loads `SFProDisplay-Bold.ttf` from its assets for the clock, network label and battery percentage. The font file is **not** included in this repository by default. If you add it, you are responsible for complying with its license. Apple's SF fonts are licensed for specific uses, so do not redistribute the font or an APK containing it publicly unless the license allows it.

Without the file, the app falls back to the system bold font and says so on its main screen.

---

## Known limitations

- **It is an overlay.** The stock bar is still underneath. See [Hiding the stock status bar](#hiding-the-stock-status-bar).
- **Lock screen display** is not guaranteed on all devices.
- **Screen recording detection** is automatic only on Android 15 and newer, and only to the extent the system allows. Use the preview switch elsewhere.
- **Microphone detection** can be restricted by some Android versions for other apps' recordings. The camera indicator is more broadly reliable.
- **Camera dot** may flash briefly when the system itself uses the camera (for example face unlock).
- **5G label:** some carriers report 5G non-standalone connections to the phone as LTE, so `LTE` may show on a 5G network.
- **Wi-Fi band digit** needs the system to report the connection frequency. If it does not, the digit is hidden.
- **Data arrows** rely on the mobile traffic counter, which some phones update slowly.
- Not every manufacturer lets overlays sit exactly over the system bar. Use the position sliders to compensate.

---

## Troubleshooting

**The bar does not appear.** Make sure *Display over other apps* is enabled and the service is running (a small notification should be visible). Some manufacturers also need battery optimisation turned off for the app.

**There are two bars.** The stock bar is showing through. See [Hiding the stock status bar](#hiding-the-stock-status-bar).

**The bar is too high or too low.** Use **Vertical position**. Positive values move it down.

**The network label never shows.** Grant the phone state permission. Remember it is hidden while Wi-Fi is connected unless you enable *Show network label with Wi-Fi*.

**The font is not SF Pro.** Check the line at the top of the app. If it shows a cross, upload `SFProDisplay-Bold.ttf` to the repository root and rebuild.

**It stops after a while.** Disable battery optimisation for the app and lock it in your recent apps list on devices that aggressively kill background services.

**Nothing changes on the lock screen.** Enable the accessibility service and, on Android 13 and later, allow restricted settings first.

**The build fails in GitHub Actions.** Open the failed step, expand it and look for lines that start with `error:` or `e: file://`. Those lines name the file and line to fix.

---

## FAQ

**Does it need root, Shizuku or Cornice?**
No. It works on its own. Shizuku and Cornice are recommended companions, not requirements.

**Does it replace my real status bar?**
No. It draws a copy on top. Your system bar keeps working underneath.

**Can I use black text?**
Yes. Turn off *White text*.

**Does it use mobile data or the internet?**
No. It has no internet permission.

**Does it drain the battery?**
It refreshes every two seconds and the drawing is lightweight, so the impact is small. Results vary by device.

**Why does the percentage show inside the battery on one style and not the other?**
In iOS style it is optional. In Samsung style it is always shown, matching One UI.

---

## Disclaimer

This is an independent project. It is not affiliated with, endorsed by or sponsored by Apple, Samsung or Google. iOS, SF Pro and One UI are trademarks of their respective owners and are mentioned only to describe the visual style being imitated.

The software is provided as is, without warranty. Overlay and accessibility features interact with your system in ways that depend on your device, so test before relying on it.
