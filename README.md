# atari-st-shifter

The Atari ST Shifter, as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-atari-st-shifter`](https://github.com/emu198x/atari-st-shifter/tree/main/crates/emu198x-atari-st-shifter) | [crates.io](https://crates.io/crates/emu198x-atari-st-shifter) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Atari ST uses it.

## What it models

The Shifter turns the bitplane words the MMU fetches into pixels. The crate
models:

- **Palette:** the 16-entry palette at `$FF8240`-`$FF825E`, three bits per
  gun.
- **Resolution register:** at `$FF8260`. Low is 320 by 200 in 16 colours,
  medium is 640 by 200 in 4 colours, and high is 640 by 400 in monochrome. A
  tick gives one, two or four pixels, as `0x00RRGGBB`.
- **Shift registers:** the input registers collect a group's words and move to
  the shift registers when the last plane arrives, so the picture runs behind
  display enable.
- **Border:** palette entry 0 in the colour modes, and black in high
  resolution.
- **High-resolution inversion:** palette entry 0's lowest bit inverts the
  picture.

The host passes each fetched word to `load()` and calls `tick()` once per CPU
cycle with the display-enable line. The chip owns no bus and makes no
callbacks.

The source describes one Shifter and does not distinguish silicon revisions. I
have not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_atari_st_shifter::{Shifter, rgb};

let mut shifter = Shifter::new();
shifter.write_palette(15, 0x0777);
for _ in 0..4 {
    shifter.load(0x8000); // four planes, leftmost pixel set
}
let pixels = shifter.tick(true);
assert_eq!(pixels.as_slice()[0], rgb(0x0777));
```

The [API documentation](https://docs.rs/emu198x-atari-st-shifter) is on
docs.rs.

## How it is checked

The tests are unit tests in
[`src/lib.rs`](https://github.com/emu198x/atari-st-shifter/blob/main/crates/emu198x-atari-st-shifter/src/lib.rs).
They cover plane order in low resolution, medium resolution, high-resolution
inversion, the border, a group finishing after display enable drops, partial
groups at the end of a line, palette width, and serde round trips.

| Area | Checked against |
|---|---|
| Whole crate | The source says its facts come from Atari ST technical documentation and were cross-checked against Hatari's `video.c`. Individual tests name no source. |

Hatari is an emulator, not a measurement of hardware. No test here compares
the crate with a recording from a real ST.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Aatari-st-shifter),
where this chip's issues carry the `chip:atari-st-shifter` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **Pipeline latency beyond the group delay.** The source says the real
  Shifter adds a few cycles that place the picture a few pixels later.
- **Mid-line resolution changes.** Overscan and sync-scrolling tricks use
  them. A change takes effect at the next group.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the ST model and the resolution, include the program or register
sequence, and say what real hardware does and how you know: a documentation page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/atari-st-shifter/blob/main/crates/emu198x-atari-st-shifter/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
