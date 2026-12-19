---
title: Reading an Inverted UART Console on a Cable Set-Top Box
date: 2026-12-19 11:30:00 +0530
categories: [Hardware, Reverse Engineering, Embedded Systems]
tags: [uart, serial, set-top-box, logic-analyzer, sigrok, pl2303, ft232rl, ecos, mstar, hardware-hacking, linux]
---

## Introduction

In my [D-Link router post](/posts/uart-dlink-router-connection/) the UART story
was simple: find TX, RX and GND, plug in a USB-serial adapter, open
`screen /dev/ttyUSB0 115200`, and watch the boot log scroll by.

This time I opened up a DVB-C cable set-top box, found its UART pads, wired up
the same kind of adapter, and got a screen full of garbage. Every baud rate I
tried gave garbage. It turned out the box sends its serial console with the
signal **inverted**: it idles low instead of high. The adapters I had on the desk
can't read that, so I ended up decoding the console with a cheap USB logic
analyzer and sigrok instead.

This post walks through the whole path: the garbled output, how the multimeter
gave the problem away, the two adapters that couldn't fix it, and the setup
that finally worked. The scripts and notes are in my GitHub repo
[dhaval17/stb-uart-console](https://github.com/dhaval17/stb-uart-console).

## The Setup

| Item | Notes |
|---|---|
| Target | A DVB-C cable set-top box with a 3-pad UART header (TX, RX, G) |
| Adapter 1 | PL2303HX USB-serial adapter, 3.3 V TTL |
| Adapter 2 | Red FT232RL breakout board (turned out to be a clone chip) |
| Logic analyzer | 24 MHz 8-channel "Saleae Logic" compatible (Cypress FX2, `0925:3881`) |
| Multimeter | For checking pad voltages |
| Host | Ubuntu, `sigrok-cli` 0.7.2 |

## First Attempt: A Normal USB-Serial Adapter

Before connecting anything to the box I checked the PL2303 itself, because it
is pointless to debug a target with an adapter you don't trust:

- **TX voltage**: idles at 3.4 V, so it's a 3.3 V TTL adapter, not RS-232.
- **TX levels**: I held TX low with a serial "break" (≈0 V on the meter), then
  streamed `0x55` (≈1.7 V average, half the time high) and `0x00` (≈0.3 V).
  All as expected.
- **Loopback**: with a jumper between TX and RX, every byte sent at 9600 through
  460800 baud came back unchanged.

Then I connected only **G → GND** and the **box TX → adapter RX** and rebooted
the box. This is what came out at 115200 baud:

![Garbled console through a PL2303 adapter](/assets/images/stb-uart/pl2303-garbled-console.png)
_The box's boot log as seen through a normal USB-serial adapter at 115200 baud_

I swept 9600 to 460800 baud. Every rate between 38400 and 460800 received
bytes, but only 30 to 48 % of them were printable. A wrong baud rate usually
looks like that, so the obvious conclusion was "keep trying baud rates". The
data wasn't random, though:

- the same blocks of bytes repeated, like log lines that repeat
- `aaaaaaaaaaaaaaaaaaaa` showed up again and again, which looks a lot like a
  `====================` separator line
- `Ie}_mAeuemcsaE` repeated with slight variations, like a log prefix

That's a real text stream, distorted in a consistent way.

### Simulating the Distortion

To find out *what* distortion turns `=====` into `aaaaa`, I wrote a small
script that encodes known text as UART frames at different baud rates,
optionally inverts the signal, and decodes it again the way the adapter would
at 115200 baud. The only combination that turned `=====` into a run of `0x61`
(`a`) was:

> **115200 baud, with the signal inverted.**

A slightly wrong baud rate never produced it. So the box's TX line is upside
down: what should be high is low and vice versa.

Could I undo the inversion in software? Not really. The adapter has already
looked for start bits on the wrong edges and dropped whatever didn't fit its
framing, so the information is gone. The inversion has to happen *before* the
UART receiver.

## The Multimeter Confirms It

A normal TTL UART line idles **high** (3.3 V) and pulls low for start bits and
`0` bits. With the multimeter between the box's TX pad and G:

| Moment | Reading |
|---|---|
| During boot (lots of output) | Fluctuating around **0.7–0.8 V** |
| After boot (idle) | **0.05 V** |

The meter averages fast pulses, so the boot reading only says "sometimes high".
The idle reading is the important one: **the line rests at 0 V**, so it is
inverted. There was no negative voltage either, so it isn't RS-232 (which is
also inverted, but swings to −5…−12 V and would be dangerous for a 3.3 V
adapter).

This is also a quick checklist for any unknown TX pad:

| Idle reading | Meaning |
|---|---|
| ~3.3 V, dips during output | Normal TTL UART, any 3.3 V adapter works |
| ~0 V, rises during output | **Inverted TTL UART** (this box) |
| −3 to −12 V | RS-232 levels, needs a MAX3232 level shifter |
| Never changes | Probably not TX |

## Attempt Two: Invert in the Adapter

The PL2303 has no inversion option. The FT232R, however, has a bit in its
EEPROM to invert RXD in hardware, so I grabbed the red FT232RL board from the
drawer:

![The red FT232RL breakout board](/assets/images/stb-uart/ft232rl-clone-board.jpg)
_FT232RL breakout with a 3.3 V / 5 V jumper. The yellow jumper bridges TXD and RXD for a loopback test._

The plan:

1. Set the voltage jumper to 3.3 V and check it with a loopback test (passed
   up to 460800 baud).
2. Back up the 128-byte EEPROM. I read it twice over USB with vendor request
   `0x90`, and both reads were identical with a valid checksum.
3. Set the invert byte at offset `0x0B` from `0x00` to `0x02` (RXD only),
   recompute the checksum, and write it back.

The board accepted every write command without error, but reading it back
showed the original EEPROM. A replug didn't change that. I also tried
`ftdi_eeprom` from libftdi (with `flash_raw=true` and my prepared image).
It printed `FTDI write eeprom: 0`, which means success, yet after another replug
the EEPROM still read `0x00` at `0x0B`.

The write sequence is the same one libftdi (and FTDI's own tools) use, so the
most likely explanation is a **clone FT232RL** that reads its EEPROM fine but
silently ignores writes. These cheap red boards are very often clones. The
board itself was unharmed: the backup matched the chip byte for byte.

At this point there were two options: build an inverter, or stop using a UART
receiver at all.

## What Worked: A Logic Analyzer and sigrok

An inverter is easy. One NPN transistor and two 10 kΩ resistors will do, or a
74HC04. I didn't have either, but I did have a cheap 24 MHz logic analyzer.

A logic analyzer doesn't care about UART framing. It just samples the pin, and
sigrok's UART decoder has an `invert_rx` option. That moves the inversion into
software, *before* decoding, which is exactly where it needs to be.

### Install

```bash
sudo apt install sigrok-cli sigrok-firmware-fx2lafw
```

The firmware package matters: sigrok uploads `fx2lafw` to the analyzer every
time it opens it. Without it, `sigrok-cli --scan` only lists the demo device.

### Wiring

Only two wires, connected with the box **powered off**:

![Wiring from the set-top box to the logic analyzer](/assets/images/stb-uart/wiring-box-to-analyzer.png)
_Box TX goes to the analyzer's first channel and box G to its GND. RX and VCC stay unconnected._

| Box pad | Goes to | Why |
|---|---|---|
| **G** | Analyzer **GND** | Common ground reference. Connect it first. |
| **TX** | Analyzer **CH1** (sigrok calls it **D0**) | The box's console output, idles at 0 V |
| RX | nothing | Only needed to type into the console |
| VCC | nothing | Both sides have their own power. Never connect it. |

Channel labels vary between analyzers: most of these clones print
`CH1`…`CH8` on the case, while sigrok numbers the same pins `D0`…`D7`. Use the
first channel and pass `--channels D0` to sigrok.

The analyzer then plugs into the PC over USB, where sigrok does the sampling,
the inversion and the UART decoding.

The first time, I clipped GND on while the box was running, and the analyzer
dropped off USB in a loop of `error -71` messages until I replugged it. Wiring
with the box off and attaching GND first avoided that afterwards.

### Seeing the Signal

Here are the first six bytes the box sends after power-on, straight from the
analyzer at 1 MS/s:

![Inverted UART waveform from the logic analyzer](/assets/images/stb-uart/inverted-uart-waveform.png)
_Red: the pin as captured (idle low). Green: the same signal inverted, which is a textbook 115200 8N1 frame._

The red trace is what the pin really does. Flip it and you get the green trace:
idle high, a low start bit, 8 data bits LSB first and a high stop bit. That
decodes to `\r\nLZMA`, the start of `LZMA Decompression...ok`.

The shortest pulses in the capture measured about 8.4 µs. 115200 baud is
8.68 µs per bit, so that matches what the simulation predicted.

### Decoding Live

This streams samples from the analyzer and decodes them as inverted UART on the
fly:

```bash
sigrok-cli -d fx2lafw --config samplerate=1m --channels D0 --continuous \
  -P uart:rx=D0:baudrate=115200:invert_rx=yes -B uart=rx
```

At 1 MS/s there are about 8.7 samples per bit, which is plenty for the decoder.
`-B uart=rx` writes the decoded bytes as raw binary, so the terminal shows them
as normal text.

I wrapped it in `live-console.sh` in the repo. The script checks that the
software, firmware and analyzer are present, and that nothing else is holding
the analyzer:

![Live console: start of the boot log](/assets/images/stb-uart/live-console-boot.png)
_The same boot that looked like garbage above, decoded live through the logic analyzer_

A full boot decoded to **12,135 bytes with zero framing errors**. The timeline
of one 90-second recording shows how chatty the box is during the first few
seconds and how quiet it is afterwards:

![Console activity during boot](/assets/images/stb-uart/boot-activity-timeline.png)
_Signal transitions per 50 ms, with markers taken from the decoded log_

### sigrok Gotchas

A few things cost me time:

- **Triggered and `--time` captures stopped early.** `--triggers D0=r` captured
  only 0.34 s before sigrok reported `Device only sent N samples`. A 60-second
  `--time` capture stopped after 7 seconds. `--continuous` streaming was
  reliable for 90 seconds and longer.
- **`--continuous` stops on "any key", including EOF.** Run from a script or in
  the background with no terminal, sigrok-cli read EOF from stdin and stopped
  immediately. Feeding it a stdin that stays open fixed that:
  `sleep 100 | timeout 90 sigrok-cli ... --continuous ...`
- **One program per analyzer.** A second `sigrok-cli` fails with
  `Unable to claim USB interface`. `--scan` still lists the device, so
  `live-console.sh` checks for a running sigrok-cli or PulseView explicitly.

## What the Box Told Me

With a clean log, the box describes itself in its first two seconds:

![Live console: tuner and memory initialisation](/assets/images/stb-uart/live-console-tuner.png)
_Flash detection, the demodulator init and the video output setup_

| Item | From the log |
|---|---|
| Operating system | **eCos** RTOS, unpacked from an LZMA-compressed image |
| SoC | **MStar** (the `MDrv_*` / `MApi_*` names are MStar's SDK) |
| CPU clock | 552 MHz (`CPU Clock = 552000000`) |
| RAM | 64 MB, with the full memory map printed by `[MAPI_MEMINFO]` |
| Flash | 8 MB SPI NOR, 128 × 64 KB sectors |
| Video | 720×576 @ 50 Hz (PAL SD), HDMI and analog output |
| Tuner | DVB-C, 6875 kSym/s |
| Security | An `Auth OK` check early in boot |
| Firmware age | Transport-stream firmware dated 2012-09-11 |

About six seconds in, the application starts and the logs switch from drivers
to UI screens and tuning:

![Live console: application start](/assets/images/stb-uart/live-console-app-start.png)
_The UI framework starts, cycles through screen IDs and starts tuning_

Interesting things to dig into from here:

- **The memory map.** The log prints every region (video decoder, audio,
  framebuffers, the PM51 co-processor), which is a big help for a firmware
  dump later.
- **`Auth OK`.** Some kind of image verification happens before the
  application runs. That's worth understanding before trying to modify
  anything.
- **The 8 MB SPI flash.** It's small and almost certainly readable with a SOIC
  clip, which would be the next step towards a full firmware dump.

## Is It Interactive?

So far I've only listened. The box's RX pad likely expects inverted levels as
well, so a plain adapter's TX won't drive it correctly either. That's the next
experiment: an inverter on the RX side, to find out whether eCos exposes a
shell or a bootloader prompt.

## Lessons Learnt

1. **Check the idle voltage first.** A UART that idles at 0 V is inverted (or
   RS-232 if it's negative). That one reading would have saved me the whole
   baud rate sweep.
2. **Structured garbage is a clue.** If the "noise" repeats, the data is real
   and something consistent is distorting it. Simulating candidate distortions
   against a guess like `=====` pinned it down quickly.
3. **You can't fix inversion after the UART receiver.** It has to be undone in
   hardware, in the adapter's configuration, or by sampling the raw pin.
4. **Don't trust "write OK" from cheap clone chips.** Always read back, and
   back up first.
5. **A $10 logic analyzer is the most flexible UART adapter you can own.** It
   handles any polarity, any baud rate, and shows you the actual waveform when
   something doesn't make sense.

## Resources

- My repo with the wiring guide, an install script and the live console script:
  [dhaval17/stb-uart-console](https://github.com/dhaval17/stb-uart-console)
- sigrok UART decoder: <https://sigrok.org/wiki/Protocol_decoder:Uart>
- fx2lafw (open firmware for FX2-based analyzers): <https://sigrok.org/wiki/Fx2lafw>
- libftdi / `ftdi_eeprom`: <https://www.intra2net.com/en/developer/libftdi/>

Happy tinkering!
