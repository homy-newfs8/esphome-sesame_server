# Changelog

## [v0.16.0] 2026-12-31
- Support ESPHome 2026.12
- Stability update

## [v0.15.3] 2026-12-05
- Link failure on ESP32C6 with native esp-idf toolchain fixed

## [v0.15.2] 2026-11-29
- ESPHome 2026.11 warning fix

## [v0.15.1] 2026-11-07
- Move mandatory build options to component setup script, removed from example and README.
- Prepare for ESPHome 2026.11

## [v0.15.0] 2026-08-23
- Bump libsesame3bt-server to 0.50.0

## [v0.14.0] 2026-08-15
- Improve lock stateus sending more like SESAME lock devices
- Add `version_tag` support

## [v0.13.3] 2026-08-08
- Bump libsesame3bt version

## [v0.13.2] 2026-07-23
- Bump libsesame3bt version

## [v0.13.1] 2026-06-30
- Bump libsesame3bt version

## [v0.13.0] 2026-06-28
- Add `connect_checks` to `sesame_server`.

## [v0.12.0] 2026-05-31
- Add `scaled_voltate2`, `battery_pct2` sensors and `extra` text_sensor.

## [v0.11.2] 2026-05-06
- Prevent crashes when a lock state is notified before the server starts.

## [v0.11.1] 2026-04-12
- More ESPHome 2026.4.0 compatibility

## [v0.11.0] 2026-04-11
- Bump dependend libraries
- Ensure compatibility with esphome 2026.4.0

## [v0.10.0] 2026-02-15
- Add public function notify_lock_state() to sesame_server component for calling from lambda.
- Do not use deprecated CORE.using_esp_idf

## [v0.9.0] 2026-01-03
- Add `scaled_voltage`, `battery_pct` sensors and matching getter functions to `sesame_server:` object.

## [v0.8.3] 2025-12-13
- Fix UUID history_tag not retrieved by updated devices (Touch / Remote / Face).

## [v0.8.2] 2025-11-23
- Support ESPHome 2025.11.0.

## [v0.8.1] 2025-11-08
- Fixed compilation error when defining `connection_sensor` in a trigger.

## [v0.8.0] 2025-11-05
- Support esp-idf framework
- Rename `trigger_type` to `history_tag_type`.
- Rename lambda call `get_trigger_type()` to `get_history_tag_type()`.

## [v0.7.0] 2025-10-25
- Add `lock` parameter to `sesame_server` and `trigger`.

## [v0.6.0] 2025-09-15
- Remove `address` parameter requirements from `sesame_server` section.

## [v0.5.0] 2025-09-07
- Bump libsesame3-server version to v0.5.0

## [v0.4.0] 2025-08-10
- Support ESPHome 2025.7.0 (Arduino ESP32 3.x)

## [v0.3.0] 2025-06-08
- Support SESAME Face / PRO
- Support new History TAG format for SESAME May 2025 update

## [v0.2.0] 2025-05-31
- Improved dual role usage. Added the ability to stop a server connection while a client connection is active (when used with [esphome-sesame3](https://github.com/homy-newfs8/esphome-sesame3) v0.17.0 or later)

## [v0.1.1] 2025-04-03

- Bump libsesame3bt-server version to v0.1.3

## [v0.1.0] 2024-12-30

- Initial release
