# emibios: a GBA BIOS replacement
**Download latest: [gba_bios.bin | 0.2.2](https://github.com/coolbho3k/emibios/releases/download/0.2.2/gba_bios.bin)**

[![Build](https://github.com/coolbho3k/emibios/actions/workflows/ci.yml/badge.svg)](https://github.com/coolbho3k/emibios/actions/workflows/ci.yml)

emibios is a research [Game Boy Advance](https://en.wikipedia.org/wiki/Game_Boy_Advance) BIOS
replacement that aims to be as accurate as possible when running commercial games while being
freely redistributable. It is not intended to contain, or use as reference, any proprietary code
directly derived from the retail BIOS. Instead, we rely on observing and matching the behavior of
the retail BIOS.

Originally based on [Cult-of-GBA BIOS](https://github.com/Cult-of-GBA/BIOS/) by fleroviux and
DenSinH.

<img src="boot.webp" alt="emibios boot sequence" width="240" height="160"> <img src="multiboot.webp" alt="emibios multiboot download" width="240" height="160"> <img src="dirty_cart.webp" alt="emibios dirty cart" width="240" height="160">

### Features

- Runs the vast majority of commercial games, with no known titles currently failing to boot
- Compatible with most software emulators and FPGA cores
- Syncs with the retail BIOS in TAS playback in many games
- Most SWIs are accurate in both result and register/flag side effects
- Many SWIs are tuned to match the retail BIOS in timing for most inputs
- Some SWIs are adjusted for timing under bus/IRQ/DMA contention where it was observed to affect accuracy for tested commercial games
- Multiboot (Normal/Multiplay sender and receiver, JoyBus receiver), tested on FPGA hardware and GameCube with real link cables as well as mGBA/Dolphin.
- [Sound functionality](https://github.com/coolbho3k/emibios/blob/main/AUDIO.md) used in commercial games (as far as I know, let me know if I missed anything or you find any bugs) is implemented, including Digital Eclipse games / a few Japanese titles
- All-new boot screen, featuring a readout of the game name/code, plus a header debug screen if you hold B or if the cart contacts are dirty

### Running

Download the [latest release](https://github.com/coolbho3k/emibios/releases/latest) and load it
into your favorite GBA emulator or FPGA device!

It takes the place of the official `gba_bios.bin`.

emibios will probably also run on official silicon if you can manage to figure out how, but as far
as I know, this is impossible. Let me know if you own debug hardware that can do this or know of a
way to do this on any retail hardware. I'd be very interested in trying it out.

### Building

[Zig](https://ziglang.org) 0.17 is the toolchain and the only build prerequisite needed. The
project should build on all platforms that Zig supports.

    zig build                        # builds zig-out/bin/gba_bios.bin

To boot cartridges with bad headers instead of showing CLEAN CART (not recommended for devices that
can run real carts due to risk of corruption):

    zig build -Dno-header-check=true # builds zig-out/bin/gba_bios-no_header_check.bin

Unit tests assert behavior, side effects, and timing of many SWIs:

    zig build test                   # runs tests against our BIOS

Build a BIOS accuracy test ROM:

    zig build rom                    # builds zig-out/bin/test_rom.gba

### Showcase

emibios is used by a growing number of projects, from FPGA handhelds and software emulators to native game recompilations and
native GameCube ports that need to talk to GBA emulators via JoyBoot.

- [Game Bub](https://github.com/elipsitz/gamebub) - Open-source FPGA gaming handheld, uses a modified version since firmware v1.0.3
- [Sly](https://github.com/ioncodes/sly) - Cross-platform, multi-system emulator and debugger written in Rust
- [Boat of Daphnes](https://github.com/AgitationSkeleton/boat_of_daphnes) - Native PC port of The Legend of Zelda: The Wind Waker. Uses emibios with mGBA for JoyBoot functionality
- [GBARecompX](https://github.com/james2doyle/gbarecompx) - Static recompilation framework for GBA games
- [Final Fantasy Tactics Advance Recomp](https://github.com/james2doyle/ffta-recomp) - Native recompilation of Final Fantasy Tactics Advance
- [Zaza](https://github.com/braheezy/zaza) - Modern GBA emulator written in Zig

Using emibios in your project? Feel free to open a pull request to add it here!

### Accuracy

I believe emibios is, as of writing, the most accurate GBA BIOS implementation available. This
includes HLE implementations of BIOS functionality built into emulators. Of course, this excludes
the retail BIOS itself, third-party implementations that substantially reuse the retail BIOS's
code, and beta versions of the retail BIOS.

### Disclaimer

That said, emibios is not perfect yet. Although I have tried to fix all crashes I've found so far,
some games will still desync in TAS playback, and I can't test every game and homebrew out there
from start to finish. However, the goal is to eventually get as close in observable functionality
to the retail BIOS as possible.

Making every game playable without crashes or perceptible issues is the top priority, with the
(aspirational) goal of completely deterministic output given the same sequence of inputs as the
retail BIOS. So far, I've tested the entire 3000+ game commercial library (although not all from
start to finish) as well as many homebrew and emulator test ROMs across several software emulators
and FPGA devices.

Please help me test commercial games, particularly those that use the sound SWIs and those that
exercise Multiboot functionality. Note that games that are historically difficult to emulate
accurately are not necessarily difficult to get running on an open BIOS replacement, and vice
versa.

Some of the SWI code may read as unconventional or inefficient. Most of the time, this was a
result of efforts to match original timing, which often requires tricks like padding with `nop`s
(among many others).

### AI Disclosure

LLMs were used to propose and run the thousands of experiments required for this project. They also
wrote some assembly and Zig. Outputs were fully attended to and checked by me. Great care was taken
to firewall them against ingesting proprietary code or binaries into their context.

### Credits

- [Cult-of-GBA](https://github.com/Cult-of-GBA/BIOS/) (fleroviux, DenSinH) - original open BIOS basis for this project
- [GBAHawk](https://github.com/alyosha-tas/GBAHawk) (alyosha) - primary development target, test runner
- [MesenCE](https://github.com/nesdev-org/MesenCE) - secondary development target, test runner
- [mGBA](https://mgba.io/) (endrift) - secondary development target, reference code, Multiboot/JoyBoot development target, test runner
- [NanoBoyAdvance](https://codeberg.org/nba-emu/NanoBoyAdvance) (Gloria Goertz, fleroviux) - secondary development target
- [Fonts for GB Studio](https://jeremyoduber.itch.io/fonts-for-gb-studio) (Jeremy Oduber) - boot screen font
- [jbus](https://github.com/AxioDL/jbus) - Multiboot/JoyBus reference
- [Dolphin Emulator](https://dolphin-emu.org/) - used as sender to develop JoyBoot receiver code
- [GBATEK](https://problemkaputt.de/gbatek.htm) (Martin Korth) - invaluable reference
- [openFPGA-GBA](https://github.com/spiritualized1997/openFPGA-GBA) (spiritualized1997) - hardware target for Multiboot/JoyBoot functionality

### License

The BIOS itself is LGPL-3.0-or-later by default. Tests and some tooling are MIT.

**I want your project to use emibios!** If you have any questions or need help integrating it,
please let me know.
