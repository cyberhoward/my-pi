---
name: herdr-ios-development
description: Use for iOS app walkthroughs in Herdr Sim, device-only screenshots from the iOS Simulator, or diagnosis of a blank Herdr Simulator panel.
---

# iOS walkthroughs in Herdr

Use an existing macOS/Xcode Simulator setup. Herdr Sim is optional for device-only screenshots. See the [Herdr Sim README](https://github.com/wobsoriano/herdr-sim) for layout and picker behavior. Don't install components or patch the installed mod as part of a walkthrough. Opening the Herdr view can reuse its last selection, and selecting a stopped device can boot it; if that would disturb unrelated work, use native Simulator instead.

## Select and run

1. Read the project's build/run instructions, including any iOS-specific guidance. Identify the intended app, build target and simulator runtime; don't guess from whichever app or device is already open.
2. Run `xcrun simctl list devices available`. Match the device name **and runtime** to its UDID. With e.g. two iPhone 17 Pro devices, use the UDID under the requested iOS runtime; if the request doesn't disambiguate them, ask. Use that UDID in commands, not `booted` or the display name.
3. For a Herdr walkthrough, verify the `herdr-sim` layout and **Simulator** panel next to Files and Changes. Match the panel's picker name and runtime to the resolved device before selecting it. If you can't unambiguously match it in Herdr, don't switch the existing view by trial and error.
4. Boot only the intended simulator if needed. Follow the project's instructions to build, install and foreground the intended app on that UDID. Preserve existing app data and device state: don't erase or reset the target, uninstall apps, or shut down unrelated devices. Don't use **Repair input** by default; it restarts SpringBoard and closes open apps.

## Capture and verify

With the intended app foregrounded on the chosen device, write a fresh PNG to the requested artifact location (use a new filename unless replacing the old artifact was requested):

```sh
xcrun simctl io "$UDID" screenshot "$OUTPUT"
sips -g format -g pixelWidth -g pixelHeight "$OUTPUT"
```

Open the PNG itself. Verify it is readable, shows the intended app and screen, and contains only the simulator display. Don't substitute a Herdr window or desktop screenshot; use window captures only to diagnose layout. To claim the app renders **in Herdr**, inspect the actual panel too. A good device PNG proves the app rendered on the device, not that the panel, touch or keyboard works; report what you didn't test.

## Green indicator, blank panel

- Check whether the exact UDID is booted and whether a fresh `simctl` screenshot visibly shows the app. If the device is off or the app isn't visible there, resolve the device or app state first.
- If the native PNG shows the app but the panel is blank, inspect a recent frame from the **affected panel or pane** (the upstream `herdr-sim-screen` mod holds per-view frames). Open the frame with an image decoder or try converting a copy with `sips -s format png "$FRAME" --out "$CHECK_PNG"` to a fresh output path; timestamps and `.jpg` names are not evidence of valid pixels. A current, decodable frame showing the app points to the panel's display path; missing or unreadable recent frames point first to the helper, stream, or frame extraction. Don't diagnose either from the status color alone.
- Check local helper output for ANSI escapes around its JSON before treating a parse failure as a bad URL. If the response is chunked, check that HTTP framing and multipart boundaries are removed before decoding JPEG bytes. Stripping ANSI before parsing JSON and comparing with an HTTP/1.0 request to the same local helper are targeted diagnostics when the evidence fits, not universal fixes. Don't modify the installed mod based on these clues alone.
- If the panel remains unusable, offer native Simulator where available and keep device-only evidence from `simctl`. Report Herdr rendering, touch and keyboard separately as working, failing, or untested.
