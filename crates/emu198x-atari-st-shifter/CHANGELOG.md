# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2](https://github.com/emu198x/atari-st-shifter/compare/emu198x-atari-st-shifter-v0.1.1...emu198x-atari-st-shifter-v0.1.2) - 2026-12-29

### Performance

- draw a run of pixels at once

## [0.1.1] - 2026-11-30

### Changed

- Released from its own repository, [emu198x/atari-st-shifter](https://github.com/emu198x/atari-st-shifter), with its history. No change to the code.

## [0.1.0]

### Added

- The ST Shifter: the 16-entry palette, the resolution register, and the
  bitplane shift registers turning the MMU's video words into 320×200×16,
  640×200×4 and 640×400×2 pixels, one CPU cycle at a time.
- First release under the `emu198x-atari-st-shifter` name. Until now the crate was
  `atari-st-shifter`, versioned with the Emu198x suite and unpublished.
