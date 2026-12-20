---
title: Turning an ESP32 into a UART Reader/Writer That Finds the Settings Itself
date: 2026-12-20 11:00:00 +0530
categories: [Hardware, Embedded Systems, Reverse Engineering]
tags: [uart, serial, esp32, arduino, router, mt7620, baud-rate, python, pyqtgraph, hardware-hacking, linux]
---

## Introduction

In my [D-Link router post](/posts/uart-dlink-router-connection/), reading a
UART console meant plugging in a USB-serial adapter and running
`screen /dev/ttyUSB0 115200`. In the
[set-top box post](/posts/reading-an-inverted-uart-set-top-box-console/), the
same approach produced a screen of garbage, because that box's signal was
**inverted**. None of my adapters could read it, and I ended up decoding it
with a logic analyzer and sigrok.

Both times, most of the work went into one question that comes before reading
a single byte: **what are the settings?** Baud rate, polarity, data bits,
parity, stop bits. A normal adapter has to be told all of that up front, and
when you guess wrong it just shows garbage.

So I built a tool for that question out of a few-dollar ESP32 dev board. It
records the raw signal, works out the settings itself, and then gives you a
terminal to read and type with. This post covers what I learnt building it,
tested on the serial console of a MediaTek MT7620 router.

Along the way:

- a software ("bit-banged") UART that runs cleanly up to 4 Mbaud,
- a baud rate read straight out of garbled output,
- a USB adapter that replayed old data at twelve times the speed of the serial line,
- and a polarity rule that dense text fooled.

Everything is open source (MIT) in
[dhaval17/esp32-bitbang-uart](https://github.com/dhaval17/esp32-bitbang-uart),
with two releases: [`v1.0`](https://github.com/dhaval17/esp32-bitbang-uart/tree/v1.0),
a USB-serial bridge with baud-rate auto-detect, and
[`v2.0`](https://github.com/dhaval17/esp32-bitbang-uart/tree/v2.0), which adds
raw-signal capture, automatic settings detection and a desktop app.

## The Setup

| Item | Notes |
|---|---|
| Tool | Classic ESP32 dev board (240 MHz), with a CP2102 USB-serial chip |
| Target | A router with a MediaTek MT7620 SoC and a 4-pad UART header |
| Firmware toolchain | `arduino-cli` with Espressif's arduino-esp32 4.0.0 |
| PC side | Python 3, pyserial, and pyqtgraph + PyQt6 for the app |
| Host | Ubuntu, Linux 7.0 |

## Warm-up: A UART in Software

Before using the ESP32's UART hardware, I wanted to see how far a UART written
entirely in software would go: bits set and read on plain GPIO pins, with the
timing done by the CPU.

The trick is the **CPU cycle counter**. At 240 MHz, one bit at 9600 baud lasts
exactly 25,000 cycles. Each bit gets a deadline, and the deadlines build on
each other, so small delays never add up across a byte:

```cpp
portENTER_CRITICAL(&mux);              // no interrupts while a byte is on the wire
uint32_t t = ESP.getCycleCount();
txLow();                               // start bit
t += bitCycles; waitUntil(t);
for (int i = 0; i < 8; i++) {          // data bits, least significant first
  if (b & 1) txHigh(); else txLow();
  b >>= 1;
  t += bitCycles; waitUntil(t);
}
txHigh();                              // stop bit
t += bitCycles; waitUntil(t);
portEXIT_CRITICAL(&mux);
```

The receiver waits for the falling edge of the start bit, waits half a bit,
then samples once per bit, so each sample lands in the middle of a bit.

To check it, I used the ESP32's own hardware UART as a referee: two jumper
wires connect the software TX to a hardware RX, and a hardware TX to the
software RX. Then a sweep sketch sends all 256 byte values each way at 14
baud rates in one go:

![Bit-banged UART speed sweep](/assets/images/esp32-uart-kit/bitbang-baud-sweep.png)
_Bytes received correctly out of 256, per baud rate. Identical in three runs in a row._

- **Sending is clean all the way to 4 Mbaud**, the fastest rate I tested.
  It's just register writes at fixed deadlines, from code in internal RAM so
  flash-cache misses can't stretch a bit.
- **Receiving is clean up to 1.5 Mbaud, then falls off a cliff at 2 Mbaud.**
  A cliff (250 of 256 wrong), not a slow decline, points to a systematic delay
  rather than random jitter. My explanation, which I haven't measured yet:
  the receiver finds the start bit by polling the GPIO input register, and on
  the classic ESP32 each read of a peripheral register costs many CPU cycles.
  The edge is seen late, so every sample lands late, and at 2 Mbaud there are
  only 60 cycles from the edge to the middle of the bit.

The first version of this sweep said the receiver failed at just 38,400 baud.
That was my test, not the receiver: it started the hardware UART's burst
*before* arming the software receiver, so at higher rates the receiver came in
partway through the first byte. Because I compared bytes by position, one
missed byte made all 64 in the block count as wrong. Sending the burst from the
ESP32's other core, after the receiver was already waiting, moved the limit
from "fails at 38,400" to "clean at 1.5 Mbaud".

## V1: The ESP32 as a USB-Serial Adapter

For real targets, the ESP32's hardware UART is the right tool: it can listen
continuously while doing other things. The first useful firmware simply
forwards bytes between its USB port and UART1:

![Wiring from the router's UART header to the ESP32 and PC](/assets/images/esp32-uart-kit/wiring-router-esp32-pc.png)
_Router TX goes to GPIO 16, GPIO 17 goes to router RX (only needed for typing), and GND to GND. VCC stays unconnected._

I connected only GND and the router's TX at first, since listen-only can't
disturb anything. Then I power-cycled the router and recorded at 115,200 baud,
the most common console rate. I got 42 KB of data, of which only **23 % was
printable**: wrong baud rate.

### Reading the Baud Rate Out of the Garbage

Instead of trying rates one by one, I looked at the bits inside the garbage.
Each received byte is eight samples of the line, one per bit-time at the rate
the receiver *thinks* is right. If the sender is slower by a factor *k*, each
of its bits lasts *k* samples, so runs of equal bits inside a byte only come in
multiples of *k*:

![Reading the baud rate from bit runs](/assets/images/esp32-uart-kit/baud-rate-from-garbage.png)
_Top: why a slower signal shows up as doubled bits. Bottom: the real capture had runs of 2, 4 and 6 bits, and practically never 1, 3 or 5._

Every router bit lasted exactly two samples, so the router talks at
115,200 ÷ 2 = **57,600 baud**. I reflashed the bridge at 57,600, rebooted the
router, and got 607 lines of clean boot log. The kernel's command line
confirmed it: `console=ttyS1,57600n8`.

The method only works when the device is slower than the capture rate, and is
most reliable at 2 or 3 times slower. But when it applies, one wrong capture is
enough to find the answer, with no guessing. It's in the repo as
`tools/detect_baud.py`.

### What the Router Said

| Item | From the boot log |
|---|---|
| SoC | MediaTek/Ralink **MT7620**, MIPS 24Kc at 580 MHz |
| RAM | 64 MB |
| Flash | 8 MB SPI NOR (MX25L6405D) |
| Bootloader | U-Boot 1.1.3 (Ralink build, 2015), with a boot menu including TFTP and a U-Boot shell |
| Kernel | Linux 2.6.36 |
| Userland | BusyBox 1.12.1 |
| Console | `ttyS1`, 57,600 8N1 |

The most interesting line was near the end of the boot:

```
starting pid 46, tty '/dev/ttyS1': '/bin/sh'
```

BusyBox's `init` starts a shell directly on the serial console. With the
router's RX connected:

```
# id
uid=0(Admin) gid=0(Admin)
```

That's a **root shell with no password**. The root account is just named
"Admin".

### Junk Before the First Command

The first command I typed failed:

```
/bin/sh: ���id: not found
```

A few random bytes had arrived ahead of my `id`. ESP32 dev boards wire the USB
chip's DTR and RTS lines to the ESP32's reset and boot pins, so the flashing
tool can reset the chip. Anything that resets the ESP32 while the router's RX
is connected leaves GPIO 17 floating for a moment, and the router reads that
as random characters.

Later I caught my own scripts doing exactly that. They switched DTR off and
then RTS off as two separate steps, and the moment in between pulsed the reset
line every time a script opened the port. Opening with pyserial's defaults
(both left on) fixed it. A 10 kΩ pull-up from GPIO 17 to 3.3 V also stops the
junk, whatever causes the reset.

### Making It a Kit

V1 grew into something anyone with an ESP32 can use:

- The baud rate can be changed without reflashing. In any terminal, press
  **Ctrl+]** then `+` or `-` to step through rates, or `a` to auto-detect. The
  rate is saved in the ESP32's flash. Auto-detect started from a wrong 115,200,
  measured the router at 58,309 baud and picked 57,600.
- Scripts to install the toolchain, flash, open a terminal, capture a boot
  log, send a command and print the reply, and estimate the baud rate from
  garbage.

That's tagged
[`v1.0`](https://github.com/dhaval17/esp32-bitbang-uart/tree/v1.0).

## V2: Record Everything, Decide on the PC

V1 still has to be told everything except the baud rate. It can't detect an
inverted signal like the set-top box's, or 7E1 framing. So V2 changes the
approach: **the ESP32 records the raw signal, and the PC works out what it
means.**

![UART Kit v2 architecture](/assets/images/esp32-uart-kit/uart-kit-v2-architecture.png)
_Control mode records raw edges for the PC to analyze; bridge mode carries the actual session._

### Why Two Phases

The obvious design is to stream raw edges to the PC all the time, but the
numbers don't work. A busy 115,200-baud line makes about 52,000 edges a
second, which at 5 bytes per edge (timestamp and pin levels) is about
260 KB/s. The ESP32's USB-serial link at 921,600 baud carries about 92 KB/s.

So the firmware has two modes:

1. **Detect:** in control mode, the ESP32 records a burst of raw edges into its
   RAM (up to 20,000 edges, roughly 4,000 characters), then uploads them.
2. **Talk:** once the PC knows the settings, the ESP32's hardware UART is set
   to them, including inversion, which the ESP32's UART supports. Bridge mode
   then carries the live session at full speed.

### Capturing Edges on the ESP32

The capture loop polls the pins with interrupts off and stores a CPU-cycle
timestamp at every change. That gives a timing resolution of roughly 0.1 to
0.2 µs, set by the speed of the polling loop, which is plenty for any common
console up to about 1 Mbaud. It can watch up to 7 pins at once, which helps
find which pad carries data at all.

The ESP32's interrupt watchdog resets the chip if interrupts stay off for
300 ms. So the loop runs in 150 ms chunks with about 1 ms of normal operation
in between, and marks each pause as a **blind gap** so the PC knows edges may
be missing there.

### Working Out the Settings

The PC-side analysis has three steps:

1. **Bit time.** Every pulse lasts a whole number of bits. A low percentile of
   pulse widths gives a first guess, which is then refined so that all pulses
   fit whole multiples as closely as possible. The result is rounded to a
   standard rate if it's within 4 %. Otherwise the measured rate is kept (MIDI's
   31,250, for example).
2. **Polarity.** Inside a frame, the active level can last at most 9 bit-times
   (a start bit plus 8 zero data bits). So any stretch longer than 11
   bit-times must be the idle level: idle high is normal, idle low is inverted.
3. **Frame format.** The capture is decoded with all 12 common formats
   (7 or 8 data bits; no, even or odd parity; 1 or 2 stop bits) in both
   polarities. Each of the 24 results is scored on framing errors, parity
   errors and how much of it is readable text.

19 automated tests check this against synthetic signals: 4,800 to 921,600
baud, both polarities, six frame formats, devices with slightly fast clocks,
and the blind gaps.

### The Desktop App

The app has two tabs, one per phase. On the **Detect** tab you click
**Capture & detect** and power-cycle the device. Here's the router:

![Detect tab with the router's console detected](/assets/images/esp32-uart-kit/app-detect-router.png)
_20,000 edges in 0.59 s. Measured 57,779 baud (+0.3 %), so 57,600 8N1, normal polarity, high confidence. GPIO 4, an unconnected probe pin, is correctly reported idle._

The waveform shows the decoded characters above the bits (`res[3]->end = 0`
from the kernel's PCI setup). The first few characters are garbage because
the capture started in the middle of a byte. **Use these settings → Terminal**
configures the ESP32 and switches tabs:

![Terminal tab reading and writing the router's root shell](/assets/images/esp32-uart-kit/app-terminal-router.png)
_The same session, typing into the router's root shell through the ESP32_

![UART Kit app icon](/assets/images/esp32-uart-kit/uart-kit-icon.png){: w="96" h="96" }
_The app's icon: a UART waveform under a magnifying glass_

## Bugs That Taught Me Something

### The USB Adapter That Replayed the Past

Several times a serial capture came back with megabytes of the same text over
and over. I first blamed my scripts, but the numbers ruled them out:

| | Rate |
|---|---|
| Most the 921,600-baud serial line can carry | ~92 KB/s |
| What arrived | **~1.12 MB/s**, about the most a full-speed USB link can deliver |

The serial line physically can't carry that much, so the extra data wasn't
coming from the ESP32. I reproduced it on purpose:

- It starts **after an ESP32 reset**, though not every time.
- The adapter then re-delivers the **last ~50 bytes it received** (the end of
  the firmware's startup banner plus a stray NUL byte), endlessly.
- It **survives closing and reopening the port**, changing the baud rate,
  sending a break, and waiting.
- It **stops the moment the ESP32 sends anything new.**

The kernel log showed nothing. Whether it's the CP2102 chip or the Linux 7.0
`cp210x` driver, I don't know yet. The stray NUL is a hint, though: while the
ESP32 restarts, its serial output drops low briefly, which the adapter sees as
a "break", and drivers handle breaks and line errors specially.

Since fresh data ends it, the tools now clear it themselves. Before use, they
ask the firmware for a short reply, which goes only to the ESP32, never to the
target device, then discard everything until the line is quiet. This one
explained every "impossible" capture I'd seen in the whole project.

### A Polarity Rule That Dense Text Fooled

My first polarity rule was "the level of the longest 10 % of pulses is the idle
level". On synthetic test signals with pauses between characters, it was always
right. On the router dumping its kernel log, with no pauses at all, it said
**inverted**.

In dense ASCII, the longest pulses are often *low*. A space is a start bit plus
five zero data bits, so it holds the line low for 6 bits. The correct decode
scored as near-perfect text, but a penalty for disagreeing with the wrong
polarity guess pushed it into second place.

The fix was to rely on a hard rule about UART instead of a statistic: nothing
inside a frame stays active for more than 9 bit-times, so only stretches
longer than 11 bit-times count as evidence. If there aren't any, the decode
quality decides. A regression test now covers dense text captured mid-stream,
in both polarities.

### `pinMode()` Quietly Unplugged the UART Pin

The first raw capture of the router reported GPIO 16 stuck low, with zero
edges. Before capturing, my firmware called `pinMode(16, INPUT_PULLUP)` "to be
safe". On arduino-esp32 4.0, `pinMode()` takes the pin away from UART1, and
whatever state that left the pad in, the capture couldn't see the signal any
more. Leaving the pin exactly as the UART had configured it, which is already
an input with a pull-up, fixed it on the first try.

### Running Two Installs at Once

A small one: the ESP32 board package is about 1 GB of compilers. With two
`arduino-cli core install` commands running at once in two terminals, they
unpacked into the same folder, and one stalled for over ten minutes. Run it
once, in one terminal, and let it finish.

## Lessons Learnt

1. **Garbage has structure.** A wrong baud rate doesn't destroy the
   information. Counting runs of equal bits gave the right rate from a single
   bad capture.
2. **Record first, interpret later.** Capturing raw edges and analyzing them on
   the PC handles any baud rate, polarity or frame format, without reflashing
   or guessing.
3. **Suspect the test before the thing being tested.** The bit-banged
   receiver's "failure" at 38,400 baud was a bug in my test.
4. **Physical limits catch impossible results.** 1.12 MB/s over a 92 KB/s line
   can't be real data, and that ruled out my firmware right away.
5. **Test heuristics on data that's hard for them.** Synthetic signals with
   tidy pauses hid a polarity bug that real, dense output exposed at once. Hard
   protocol rules beat statistics.
6. **Opening a serial port isn't passive.** On ESP32 dev boards, DTR and RTS
   are wired to reset, and the order you change them in matters.
7. **Configuring a pin can take it away from a peripheral.** On arduino-esp32,
   calling `pinMode()` on a pin the UART is using broke my capture. Leave
   peripheral pins alone.

## What's Next

- **A real inverted signal.** Inverted detection is only tested on synthetic
  signals so far, because the router is normal 8N1. The set-top box from my
  last post is the obvious next test, both reading and, with the ESP32's
  inverted TX, typing.
- **Pushing the software receiver past 2 Mbaud**, by measuring the start-bit
  detection delay and correcting for it.
- **Better capture resolution** with the ESP32's RMT peripheral, which
  timestamps edges in hardware.

## Resources

- The repo: [dhaval17/esp32-bitbang-uart](https://github.com/dhaval17/esp32-bitbang-uart)
  (MIT license)
  - [Getting started](https://github.com/dhaval17/esp32-bitbang-uart/blob/main/docs/getting-started.md):
    flash a new ESP32 and start the app
  - [Usage guide](https://github.com/dhaval17/esp32-bitbang-uart/blob/main/docs/uart-bridge-guide.md):
    find the pins, wire, detect, talk, troubleshoot
  - Releases: [`v1.0`](https://github.com/dhaval17/esp32-bitbang-uart/tree/v1.0)
    (terminal bridge) and [`v2.0`](https://github.com/dhaval17/esp32-bitbang-uart/tree/v2.0)
    (raw capture, detection and desktop app)
- Arduino core for the ESP32: <https://github.com/espressif/arduino-esp32>
- pyqtgraph: <https://www.pyqtgraph.org/>
- My earlier UART posts: [D-Link router](/posts/uart-dlink-router-connection/)
  and [inverted set-top box console](/posts/reading-an-inverted-uart-set-top-box-console/)

Happy tinkering!
