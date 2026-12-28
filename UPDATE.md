# Updating CLIMORA

## Current update boundary

The automatic GitHub Release downloader in `climora_auto_ota.cpp` is **not connected to the sketch's startup path**. Current main also enables diagnostic mode, which stops the normal loop after diagnostics. Do not assume that the device will check releases or install an update automatically. The sketch's separate ArduinoOTA setup lacks visible password configuration; do not expose it to untrusted networks.

Before enabling automatic updates, approve and verify the startup integration, normal-mode behavior, authenticated update policy, firmware identity, failure recovery and rollback described in the [implementation roadmap](docs/IMPLEMENTATION-ROADMAP.md).

## Manual update

Manual development builds use the existing OTA-capable ESP32 partition scheme:

- ESP32 Arduino core and libraries pinned in the GitHub Actions workflow
- FastLED
- ArduinoJson
- `PartitionScheme=min_spiffs`

Do not flash the current diagnostic build for unattended ambience. Use an approved, known-good normal-mode build and record its commit, checksum and recovery procedure. Hardware or production flashing requires a separate change decision.

## Recovery

If update validation fails, do not erase the current installation as a generic recovery measure. Use a verified, known-good firmware build and the approved USB recovery process. Restore and rollback behavior still require physical-device acceptance.
