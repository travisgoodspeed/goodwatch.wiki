# GoodWatch Developer's Guide

The GoodWatch firmware is developed in C on Debian GNU/Linux.  This
quick guide will show you some of the tricks of the trade when it
comes to development, but see other pages of the wiki for explanations
of how individual apps work.

In general, you will want at least a Linux workstation, two watches,
and two MSP-EXP430FR4133 kits, for their JTAG programmers.  You will
develop on one watch, while periodically flashing firmware to the
other watch, which you'll wear.

## GCC4 Compiler Toolchain

Our current toolchain is based on GCC4, which ships in
Debian/Unstable.  You can install them with `apt-get`.

```
% sudo apt install gcc-msp430 msp430-libc msp430mcu mspdebug
```

After the toolchain is installed, the firmware should be configured.

```
% cd firmware
% cp configtemplate.h config.h
% emacs config.h
```

`config.h` includes your callsign, your DAPNET pager number, your OOK
button collection, and the RTC calibration.

Module inclusion is handled in the `Makefile`, whose first lines
define those apps that are included.

```
ALARM_APP = 1
CALIBRATE_APP = 1
RPN_APP = 1
...
```

After you have chosen your apps and configured your watch, run `make
clean all` to build the firmware as `goodwatch.elf`.  If `pyelftools`
is installed, you will also see the memory usage.  (We stay pretty
close to full.)

```
x271% make clean all
rm -rf *~ */*~ *.hex *.elf *.o */*.o goodwatch githash.h buildtime.h html latex goodwatch.elf energytrace.png energytrace.txt codeplugstr.c dmesg.bin
msp430-gcc -mmcu=cc430f6137 -Wall -I. -Os  -DALARM_APP -DDMESG_APP -DRPN_APP -DHEX_APP -DCALIBRATE_APP -DSTOPWATCH_APP -DRNG_APP -DTUNER_APP -DMORSE_APP -DOOK_APP -DCOUNTER_APP -DPAGER_APP -DJUKEBOX_APP -Wl,--gc-sections -fdata-sections -ffunction-sections     -c -o rtcasm.o rtcasm.S
echo "#define GITHASH" 0x`git rev-parse HEAD | head -c7` > githash.h
../bin/buildtime.py >buildtime.h
msp430-gcc -mmcu=cc430f6137 -Wall -I. -Os  -DALARM_APP -DDMESG_APP -DRPN_APP -DHEX_APP -DCALIBRATE_APP -DSTOPWATCH_APP -DRNG_APP -DTUNER_APP -DMORSE_APP -DOOK_APP -DCOUNTER_APP -DPAGER_APP -DJUKEBOX_APP -Wl,--gc-sections -fdata-sections -ffunction-sections     -c -o main.o main.c
...
msp430-gcc -mmcu=cc430f6137 -Wall -I. -Os  -DALARM_APP -DDMESG_APP -DRPN_APP -DHEX_APP -DCALIBRATE_APP -DSTOPWATCH_APP -DRNG_APP -DTUNER_APP -DMORSE_APP -DOOK_APP -DCOUNTER_APP -DPAGER_APP -DJUKEBOX_APP -Wl,--gc-sections -fdata-sections -ffunction-sections  -T msp430.x -o goodwatch.elf rtcasm.o main.o lcd.o lcdtext.o rtc.o  keypad.o bcd.o apps.o applist.o adc.o ref.o codeplugstr.o sidebutton.o power.o uart.o monitor.o ucs.o buzz.o radio.o packet.o dmesg.o codeplug.o rng.o descriptor.o optim.o libs/assembler.o libs/morse.o libs/pocsag.o apps/clock.o apps/settime.o apps/submenu.o  apps/alarm.o  apps/dmesg.o  apps/rpn.o  apps/hex.o  apps/calibrate.o  apps/stopwatch.o  apps/rngapp.o  apps/tuner.o apps/morse.o  apps/ook.o apps/counter.o apps/pager.o apps/jukebox.o
../bin/printsizes.py goodwatch.elf || echo "Please install python-pyelftools."
goodwatch.elf:
        25880 bytes of .text, 3912 bytes of .rodata (90% Flash)
WARNING: 90 percent of Flash is used!
        60 bytes of .data, 1074 bytes of .bss, 20 bytes of .noinit (28% RAM)
msp430-objcopy -O ihex goodwatch.elf goodwatch.hex
x271% 
```

Your method for flashing it varies by the wiring, but will probably be
either `make clean flash` or `make clean sbwflash`.

## GCC8 Compiler Toolchain

We use the GCC4 toolchain because its C library is quite a bit smaller
than the `newlib` variant used more modern compilers, but unmaintained
since 2012, this toolchain is showing its age.  At some point we'll be
forced to spend a few extra kilobytes of Flash memory to get better
error messages and easier portability.

We are working on porting to GCC8 for MSP430.  This is being tracked
in [Issue
119](https://github.com/travisgoodspeed/goodwatch/issues/119).  The
work consists mostly in adjusting the calling convention of any inline
assembly code and in porting the linking scripts, which are a bit
tricky because they compile a single image that runs on either the
CC430F6137 or the CC430F6147.

Additionally, we need to reduce some of the memory consumption of the
firmware to fit the larger C library.  This can likely be done by
removing the debugging `printf()` strings except from modules where
they are still useful.

## Flashing with JTAG / SBW

The best way to wire up your hardware for development is through
Spy-Bi-Wire (SBW), which is a reduced wiring version of JTAG.

You can save some money by ordering the MSP-EXP430FR4133 kit for $15
from Digikey, then running four jumper wires to your board.  I keep
one of these boards with a watch permanently wired to it, the band
wrapped around the board, for developing my firmware.  I also keep a
second board, with test clips so that I can quickly attach a fresh
board that will go into a watch, for flashing only after I've finished
my latest firmware change.

As an added bonus, you'll be able to power trace your firmware,
knowing just how much of the limited battery resources it will
consume.  Both wiring and power tracing are explained in detail on the
[[EnergyTrace]] page.

[[images/energytrace/hardware.jpg]]

## Flashing with FTDI / UART

If you don't have a JTAG programmer, the [[BootStrapLoader]] that is
built into the CC430's ROM can also be used to flash the firmware.  We
don't recommend this method because it requires six wires instead of
four, but it works perfectly well.

## Kernel Debugging Messages (DMESG)

A small buffer of SRAM is used as a kernel dmesg buffer, which you may
write to with `printf()` and read from either by the Dmesg app on a
standalone watch, or through `make dmesg` over FTDI or `make sbwdmesg`
over JTAG.

## GDB with JTAG / SBW

*TODO*

