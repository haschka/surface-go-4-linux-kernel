# Linux on the Surface Go 4

Twelve small patches for **Linux 7.4** that make the SD card, all three cameras and the NFC reader of a Microsoft Surface Go 4
(Intel N200, SKU 2067) work. This is what I run on mine, with Gentoo and the root file system on the SD card.

| | plain 7.4 | with the patches |
|---|---|---|
| SD card (RTS522A) | stalls after some minutes of I/O | no stall so far |
| Rear camera (OV8865) | works | right frame timing, finer steps of gain |
| Front camera (OV5693) | full size only | also half size, which needs far less gain (measured by its author on a Surface Pro 7+) |
| Infrared camera (OV7251) | no pictures | 640x480 at 30 fps |
| Infrared light | off | can be switched on, limited to 10 % |
| NFC (NXP, `NXP3001`) | no driver binds | reads cards and tags |

## The patches

| | what | from |
|---|---|---|
| 0001 | **SD card:** requests are issued from kblockd, for this reader only | me |
| 0002 | OV5693: write the mode registers at every start of the stream | Marco Ziliani |
| 0003 | OV5693: the 2x2 binned mode on IPU6 | D. Manresa |
| 0004 | OV8865: mask of the high byte of VTS | Marco Ziliani |
| 0005 | OV8865: fine steps of analogue gain | Marco Ziliani |
| 0006, 0007 | OV7251: drive the infrared LED from the STROBE pin | Marco Ziliani |
| 0008 | NFC: the ACPI ID `NXP3001` | me |
| 0009 | OV7251: the infrared LED is on for 10 % of the time at most | me |
| 0010 | IPU6: a wrong value in the PHY table for one lane on CSI port 0 | me |
| 0011 | OV7251: use the link frequency that the firmware asks for | me |
| 0012 | OV7251: a longer start of transmission, or every frame is damaged | me |

0002 to 0007 are the work of others, from [linux-surface/kernel#181](https://github.com/linux-surface/kernel/pull/181). The names, the
testers and the sign-offs in them are theirs. For most Surface devices [linux-surface](https://github.com/linux-surface/linux-surface)
is the place to begin.

I found the commit behind the SD card's stalls by bisection. The patches marked "me" were written together with an AI, Claude,
and tested on my tablet. They have not been reviewed by the maintainers of the kernel.

### 0001, the SD card

Since [65a558f66c30](https://git.kernel.org/linus/65a558f66c30) ("block: Improve performance for BLK_MQ_F_BLOCKING drivers") requests
go out from the task that submits them. The card behind the RTS522A then stops answering after some minutes:

    mmc0: error -95 doing runtime resume

It is [bug 218821](https://bugzilla.kernel.org/show_bug.cgi?id=218821), and the Surface Go 2 has it as well. The patch gives the block
layer a flag for "always from kblockd" and sets it for this reader alone. **Why** the reader minds is not known: this is a workaround.

`rtsx_pci_sdmmc.async_dispatch=0` or `=1` on the kernel's command line switches it off, or on for the other readers of this driver. With 0 the bug is back, so
that is a way to test it, with a card you can lose.

`alternative/` has the plain revert of that commit, which acts on all blocking drivers. I used it on earlier kernels. Take it **instead of** 0001, never with it.

### 0010, one lane on CSI port 0

In `x1_port1_config_regs` of `ipu6-isys-mcd-phy.c` register `0xaa8` is set to `0x5d060100`. With this value the receiver sees nothing at all, and says nothing.
The table for two lanes on the same port has `0x7a01010a`, and so does the Windows driver. That one value brings the sensor to life. It might
help other machines with IPU6 and a sensor on one lane there.

## Build

    tar xf linux-7.4.tar.xz && cd linux-7.4
    for p in /path/to/patches/0*.patch; do patch -p1 < "$p" || break; done
    # your .config, then:
    scripts/kconfig/merge_config.sh .config /path/to/surface-go-4.config
    make

Or `git am patches/0*.patch` in a git tree. The options that matter are in `config/surface-go-4.config`; it is not a whole configuration.

## Infrared light: read this first

The light is invisible, so the eye does not turn away from it, and what the LED is rated for is not known. It is **off** unless you ask for it:

    echo 1 > /sys/module/ov7251/parameters/surface_ir_strobe      # before the stream starts

**Do not use 0006 and 0007 without 0009.** Without the limit the LED can be on for up to 48 % of the time at 90 fps. The 10 % are my own
cautious choice and no measurement of safety. Keep 40 cm away, do not stare into it, and leave it off when you do not need it.

## What is tested, and what is not

* One tablet, one kernel. No other Surface was tested with 0001 and 0008 to 0012.
* 0001 as it is here has run for hours and not for weeks, without errors and with light use. The plain revert has run for much longer.
* Infrared: complete frames at link frequencies of 240 and 319.2 MHz.
* Colours are pale, for libcamera has no calibration for these sensors.
* The lens of the rear camera moves, but libcamera does not focus it. obscura, below, does.
* NFC: reading is tested, writing to a tag is not yet. Old cards of type B' and the sectors of MIFARE Classic are not read.

## Programs

* [obscura](https://github.com/haschka/obscura) takes photographs and scans documents with these cameras, with autofocus.
* [tessera](https://github.com/haschka/tessera) reads and writes NFC tags in a terminal.
* [qalam](https://github.com/haschka/qalam) is a notebook for the pen.

## License

GPL-2.0, as the kernel. No warranty: the first patch is about losing access to a disk, so have a backup.
