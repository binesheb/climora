# CLIMORA

Natural weather ambience engine for a single 60-LED/m WS2812B ambience strip.

## Firmware

The ESP32 build uses an OTA-capable partition scheme. Current source uses 60 LEDs on GPIO 5 and a status LED on GPIO 2.

**Current main is a diagnostic baseline, not an unattended production firmware.** The sketch `climora_effects_v5.4_Release.ino` has `DIAGNOSTICS_MODE=true`; after its diagnostic sequence the loop stays in a delay loop, so normal weather rendering and ArduinoOTA polling do not resume. Do not flash it expecting normal ambience or unattended updates.

### Automatic GitHub Release OTA — implementation pending integration

`climora_auto_ota.cpp` implements a candidate GitHub Release downloader, semantic-version checks, a `main` target check, TLS certificate validation, expected size and SHA-256 validation, and OTA writing. Its task entry point is internal to the source file and is not invoked by the sketch's setup. A successful compilation does **not** establish operational automatic OTA.

The regular ArduinoOTA setup in the sketch is separate; it does not configure password authentication. Keep testing on an isolated trusted network. Do not enable unattended rollout until the requirements in the [implementation roadmap](docs/IMPLEMENTATION-ROADMAP.md) are approved and device-tested. A checksum from the same release is an integrity check, not independent publisher authentication.

### Release process

The repository workflow builds ESP32 firmware with **Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS)**, and is configured to publish `climora-firmware.bin` and its SHA-256 checksum for Semantic Versioning tags originating from main with a matching changelog entry. A compiled artifact is not a field-release approval. No release or device flash should be performed until normal-mode and OTA acceptance gates are met.

### CI validation

Firmware changes on main are compiled automatically. Hardware behavior, update trust, failure recovery and rollback require separate evidence.

## Hardware

- ESP32
- WS2812B, 60 LEDs/m
- 60 LEDs configured
- Data pin: GPIO 5
- Status LED: GPIO 2
