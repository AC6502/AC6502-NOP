AC6502-NOP
==========

A ROM for testing a newly built AC6502 computer, one of a family of homebrew 65C02 machines, before its real firmware
goes in. Every byte is `$EA`, the 65C02's NOP (No Operation), so the CPU does nothing but step through memory.

**[Website](https://ac6502.org)** · **[Docs](https://docs.ac6502.org/getting-started/troubleshooting)** · **[Get the ROM](#get-the-rom)**

## What it is for

It is a hardware bring-up aid: with this ROM fitted the CPU free-runs through the whole address space, so the address
lines, decode logic and bus can be probed without any firmware behavior in the way.

When the board checks out, fit the [BIOS](https://github.com/AC6502/AC6502-BIOS), or
[AC6502-WOZMON](https://github.com/AC6502/AC6502-WOZMON) as a first small step up.

## Get the ROM

`NOP.bin` in this repository is the image: 32 KB (`$8000–$FFFF`) of `$EA`. Burn it to an AT28C256 EEPROM with a TL866
programmer and [minipro](https://gitlab.com/DavidGriffith/minipro) (`brew install minipro`):

```bash
make eeprom
```

To build it yourself, install [cc65](https://cc65.github.io/) (`brew install cc65` on macOS, or
`sudo apt-get install cc65` on Debian and Ubuntu), then:

```bash
make            # NOP.bin, and NOP.lst, the assembly listing
make view       # a hexdump: every byte should be ea
make clean      # remove what make built
```

AC6502 is a family of five 65C02 computers: see [ac6502.org](https://ac6502.org) and
[the family in the docs](https://docs.ac6502.org/family/).

## License

MIT License — see [LICENSE](LICENSE).
