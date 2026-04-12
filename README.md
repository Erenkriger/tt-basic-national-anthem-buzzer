![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# basic_national_anthem_buzzer

A Tiny Tapeout project that plays the Turkish National Anthem (İstiklâl Marşı) as a square-wave melody on a piezo buzzer.

- [Read the documentation for project](docs/info.md)

## Features

- 🎵 Plays İstiklâl Marşı (first two stanzas) automatically after reset
- 🔁 Loop mode: set `ui_in[1]` HIGH to repeat the melody continuously
- 🔘 Restart button: rising edge on `ui_in[0]` restarts from the beginning
- 💡 Playing indicator LED on `uo_out[1]`
- 🔊 Square-wave audio output on `uo_out[0]`

## Quick Start

1. Connect a piezo buzzer between `uo_out[0]` and GND (through a 100Ω resistor)
2. Power on and release reset — the melody plays automatically

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that aims to make it easier and cheaper than ever to get your digital and analog designs manufactured on a real chip.

To learn more and get started, visit https://tinytapeout.com.

## Resources

- [FAQ](https://tinytapeout.com/faq/)
- [Digital design lessons](https://tinytapeout.com/digital_design/)
- [Learn how semiconductors work](https://tinytapeout.com/siliwiz/)
- [Join the community](https://tinytapeout.com/discord)
- [Build your design locally](https://www.tinytapeout.com/guides/local-hardening/)
