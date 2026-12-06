# Changelog

All notable changes to this project are documented here.
The format is based on Keep a Changelog, and this project uses Semantic Versioning (major.minor.patch).

## [1.3.0] - 2026-12-06

### Added
- SoundFont instruments: play scores and the live keyboard with any of the 128 General MIDI instruments through a bundled SoundFont and native synth (needs NDK 30.0.16248370 and CMake 4.1.2 to build).
- Chords and tied notes now play on the selected instrument too, not only single notes.
- Offline rendering of a performance with an instrument to audio (for export).
- Unit tests for note parsing.

### Changed
- **Breaking:** the Java package moved from `ro.florinm.FM_Score` to `tech.zekon.FM_Score`. Update your imports.
- Updated to Android Gradle Plugin 9.5.3, Gradle 9.9.3 and Android SDK 37.2.
- Playback timing no longer busy-waits, which saves battery and CPU.

### Fixed
- Stopping playback also silences the instrument, and pending note releases can no longer cut a later playback.
