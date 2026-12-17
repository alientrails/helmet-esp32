# Progress

![Project progress: 53%](.github/progress.svg)

**Overall: 53%** (10 of 19 milestones) · **Stage:** Feature complete · **Last reviewed:** 2026-12-17

## Summary
Firmware and an Android app for a helmet LED controller: a WS2812B strip driven by an ESP32 (XIAO with OLED and buttons, or a CYD touchscreen board), controlled over Bluetooth LE. All planned features are written and CI passes, at firmware 1.10.0 and app 1.4. Almost everything left is checking on real hardware (CYD, phone, strip, firmware update over BLE, pocket mode) and cutting the first tagged release with a real signing key.

## Milestones
- [x] XIAO firmware with WS2812B strip, OLED, three buttons and mic (`src/main.cpp`, `src/leds.cpp`, commits 2026-08-29)
- [x] BLE control service on the helmet (`src/ble.cpp`, commit c86258c)
- [x] Android app that builds, with 20 protocol unit tests (`android/`, `HelmetProtocolTest.kt`, TODO.md)
- [x] CYD touchscreen build on LVGL with the brand restyle (`src/main_cyd.cpp`, `src/ui_screens.cpp`, PR #1)
- [x] Sixteen patterns, speed control and runtime strip settings saved to NVS (`src/leds.cpp`, `src/persist.cpp`, commit 8485eb8)
- [x] Bass detection rebuilt on a steady 1 kHz sampler, with a host test (`src/bass_dsp.cpp`, `tools/bass_test`, commit fea1b79)
- [x] Firmware update over BLE from the app, code written (`src/ota.cpp`, PR #2)
- [x] Pocket mode, screen off from the app, code written (commit acbb38d, PR #3)
- [x] CI builds both firmware targets, the host preview, the bass test and the app (`.github/workflows/ci.yml`, passed on main 2026-11-06)
- [x] Release workflow and app signing configuration written (`.github/workflows/release.yml`, `android/app/build.gradle.kts`)
- [ ] First tagged release published (the repo has no tags and no releases, so the release job has never run)
- [ ] Real signing keystore created and stored as organization secrets (until then releases ship a debug-signed APK)
- [ ] CYD build tested on hardware end to end (touch calibration, all modes, splash and fonts, the seven newer patterns on a real strip)
- [ ] App checked on a phone against current and older firmware
- [ ] Pocket mode checked on hardware (CYD and XIAO, including a reboot while dark)
- [ ] Firmware update over BLE tried end to end, including cancel, out of range and a bad file
- [ ] Bass tuned on real hardware (mic GAIN pin tied, real bass speaker, XIAO sampler cost checked)
- [ ] `xiao_c3` build fixed (FastLED 3.10.9 does not link on ESP32-C3, CI allows it to fail)
- [ ] Firmware housekeeping (power limit verified with a meter, speed entry in the XIAO OLED menu, CYD pinout diagram, stale images in `bin/` rebuilt)

## Recent activity
- 2026-11-06: PR #3 merged. Screen off from the app (pocket mode), CI and release workflows, release APK signing.
- 2026-11-05: PR #2 merged. Firmware update over BLE from the app, rainbow bass colour, Android app brought up to the CYD.
- 2026-11-04: Bass detection rebuilt on a steady sampler and settings saved. Seven new LED patterns and runtime strip settings.
- 2026-11-04: PR #1 merged. CYD UI and Android app restyled.
- 2026-09-16: TODO.md added.
- 2026-09-15: CYD touchscreen UI rebuilt on LVGL.

## Next up
- Flash each CYD helmet once over USB with 1.9.0 or newer, then run the CYD hardware checklist in TODO.md.
- Check the app on a phone, including pocket mode and a real firmware update over BLE with the failure cases.
- Create the real signing keystore and add it as organization secrets.
- Push the `v1.10.0` tag to run the release workflow for the first time.
- Tie the mic GAIN pin and tune Bass against a real bass speaker.
- Decide on pinning FastLED to fix the `xiao_c3` build.

## Blockers and open questions
- Most open items need the physical hardware and a person. They cannot be closed from code alone.
- No automatic rollback after a firmware update. An image that boots but is broken still needs a USB cable.
- The BLE state packet is at the 20 byte limit. The next field needs a larger MTU or its own characteristic.
- TODO.md says neither workflow has run yet, but CI has run and passed on main. Only the release workflow is untested.
- No open pull requests or issues.

## How this is tracked
The percentage is completed milestones divided by total milestones in the list above. To update: tick or add milestones, recompute the percentage, update the "Overall" line, then update `.github/progress.svg` (set the fill bar width to percent x 6 and edit the two text labels). The bar at the top of the README shows that image.
