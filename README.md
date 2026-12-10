# peripheral-commodore-amiga-keyboard

The Amiga keyboard as the host sees it, as a Rust crate you can use on its
own.

| Crate | Registry |
|---|---|
| [`emu198x-peripheral-commodore-amiga-keyboard`](https://github.com/emu198x/peripheral-commodore-amiga-keyboard/tree/main/crates/emu198x-peripheral-commodore-amiga-keyboard) | [crates.io](https://crates.io/crates/emu198x-peripheral-commodore-amiga-keyboard) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Amiga machines use it.

## What it models

This is a keyboard controller, not a chip. The real keyboard has a 6500/1
microcontroller that scans the keys and talks to the host over CIA-A's SP and
CNT lines. The crate models that controller's behaviour at a functional
level, not its program, and produces bytes at E-clock rate.

- **Power-up:** the $FD and $FE sequence, each needing a host handshake, and
  the resend if the handshake does not come.
- **Keycodes:** the rotated and inverted encoding, with bit 7 for key-up.
- **Key queue:** key events wait in order and go out one byte at a time.

The crate delivers whole encoded bytes. The caller passes them to CIA-A and
calls `handshake` when the host acknowledges.

It models one keyboard. The source does not distinguish keyboard models or
controller revisions, and I have not checked whether they behave differently.

## Using it

```rust
use emu198x_peripheral_commodore_amiga_keyboard::AmigaKeyboard;

let mut keyboard = AmigaKeyboard::new();
keyboard.key_event(0x45, true);
let byte = keyboard.tick(); // `Some(encoded byte)` once one is ready
```

The [API documentation](https://docs.rs/emu198x-peripheral-commodore-amiga-keyboard)
is on docs.rs.

## How it is checked

Each row is a group of tests in
[`tests/`](https://github.com/emu198x/peripheral-commodore-amiga-keyboard/tree/main/crates/emu198x-peripheral-commodore-amiga-keyboard/tests).
"Reference emulators" means behaviour compared with WinUAE or vAmiga, which
are implementations, not measurements of hardware.

| Area | Checked against |
|---|---|
| Keycode encoding | WinUAE's formula, over all 256 values |
| Power-up sequence and handshake | Behaviour the tests describe; no source is named |
| Resend of the power-up bytes after a missed handshake | Behaviour the tests describe; no source is named |
| A key byte lost after a missed handshake | WinUAE, according to the test's comment |

No test here compares the crate with a recording from a real Amiga.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Aperipheral-commodore-amiga-keyboard),
where this keyboard's issues carry the `chip:peripheral-commodore-amiga-keyboard`
label. This list was last checked against it on 10 December 2026.

No accuracy bugs are open against this keyboard.

## Uncertainties

These are places where I don't know that the crate is right.

Nothing is recorded as uncertain.

## Not modelled

- **The 6500/1 program.** The crate models the protocol, not the controller's
  firmware.
- **Bit-by-bit serial transfer.** The crate keeps no bit-serial shifter
  state; it hands over each encoded byte whole.
- **Resending a key byte.** If the host misses the handshake, the byte is
  dropped and the next queued key goes out. The source comment says a resend
  would be complex.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Amiga model and keyboard, include the key
sequence, and say what real hardware does and how you know: a manual page, a
recording, or a test from a suite such as vAmigaTS.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/peripheral-commodore-amiga-keyboard/blob/main/crates/emu198x-peripheral-commodore-amiga-keyboard/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
