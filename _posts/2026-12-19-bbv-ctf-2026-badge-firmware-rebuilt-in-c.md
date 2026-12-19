---
title: Inside the DEF CON 34 BBV Badge - Rebuilding the Firmware in C
date: 2026-12-19 12:00:00 +0530
categories: [Hardware, Reverse Engineering, CTF]
tags: [defcon, bbv, bug-bounty-village, avr, atmega32, firmware, ghidra, ssd1306, ws2812, reverse-engineering, hardware-hacking]
---

## Introduction

In my [previous post on this badge](/posts/defcon-34-bbv-ctf-firmware-dump-writeup/)
I went straight for the flags. I dumped the ATmega32 over ISP, found the
`CPI` instructions that compare your input against five constants, and was
done. That answers *what* the flags are, but it skips the more interesting
question: **how does the badge actually work?**

So I went back to the same 9 KB firmware dump and rebuilt the whole program as
readable C: the OLED driver, the "matrix rain" animation, the menu, the flag
check, the EEPROM progress byte and the four WS2812 LED strips. The result,
`firmware.c` plus `firmware_data.h` with the bitmaps and font, is in the repo:
[dhaval17/BBV-CTF-2026](https://github.com/dhaval17/BBV-CTF-2026).

This post walks through what came out of that, with diagrams of the hardware
and program flow, and the badge's real screens rendered from the firmware's
own data.

![The BBV 2026 badge](/assets/images/bbv-ctf-2026/ctf-badge-front.jpg)
_The Bug Bounty Village badge from DEF CON 34_

## From Dump to Readable C

The starting point is the same as last time:

```bash
avrdude -c usbasp -p m32 -U flash:r:firmware_backup.hex:i
avrdude -c usbasp -p m32 -U eeprom:r:eeprom_backup.hex:i
```

![The back of the badge with the ISP header](/assets/images/bbv-ctf-2026/ctf-badge-back.jpg)
_The 6-pin J2 header on the back is a standard AVR ISP port. The lock bits weren't set, so the flash reads out in full._

Then Ghidra's headless analyzer turned the raw image into a decompiled listing
(`firmware_backup.hex.ghidra.c`, about 150 KB of it). Decompiled AVR code is
hard to read: everything is a pointer into I/O space, 16-bit values are split
across register pairs, and there are no names. Rebuilding it as C meant going
function by function:

1. **Name the hardware first.** Every write to `DDRx`, `PORTx`, `PINx`,
   `TWCR`/`TWDR` or the EEPROM registers says which pin does what. Once
   `0x09EC` is clearly "TWI start" and `0x0A06` is "send an OLED command",
   the functions that call them become readable.
2. **Follow the strings.** The C startup copies `.data` from flash `0x20FC`
   to SRAM `0x0060`, so every string the code passes in `R23:R22` can be
   mapped back to its text.
3. **Extract the tables.** Two 1 KB bitmaps, a 2-frame 32×32 icon and a 5×7
   font sit at fixed flash offsets. They became `firmware_data.h`.
4. **Keep the addresses.** Each function in `firmware.c` carries its original
   address (for example `/* 0x1296 */ int main(void)`), so every claim in the
   C can be checked against the Ghidra listing.

A few details from the reset code pin down the build:

| Clue | Meaning |
|---|---|
| 21 interrupt vectors, stack at `0x085F` | ATmega32 (2 KB SRAM) |
| `TWBR = 32` | 100 kHz I²C at **8 MHz**: 8 MHz / (16 + 2·32) |
| `_delay_ms()` loop counts | also match 8 MHz |
| `__do_copy_data`, `__do_clear_bss`, `rand()`, `eeprom_update_byte()`, `__divmodhi4` | avr-gcc with avr-libc |

## The Hardware, Recovered From Code

Putting all the register accesses together gives the full board:

![Hardware map recovered from the firmware](/assets/images/bbv-ctf-2026/badge-hardware-map.png)
_Everything here comes from the firmware. Nothing was traced on the PCB._

- An **SSD1306 128×64 OLED** on the hardware TWI pins at address `0x3C`.
- **Four buttons** on PC4–PC7 with internal pull-ups, so a press reads as 0.
  They match the silkscreen on the front: `MENU`, `CTF`, `0` and `1`.
- **Four separate WS2812 strips** on PD6, PD4, PD3 and PC3: 10 LEDs around
  the edge and three pairs of 2.
- **EEPROM byte 0** stores progress as a bitmask, with bit *n* set when
  flag *n* is solved.

One small detail I liked: the first thing `main()` does is write the `JTD`
bit **twice**. On the ATmega32, JTAG occupies PC2–PC5, and the datasheet
requires two writes within four cycles to disable it. Without that, the `MENU`
and `CTF` buttons (PC4, PC5) wouldn't work at all.

## One Loop, Three Screens

`main()` is a single endless loop. Each pass reads `PINC`, compares it with
the previous pass to find button presses (falling edges), updates whichever
screen is active, refreshes all four LED strips, and sleeps 70 ms (30 ms in
PARTY mode).

![Program flow of main()](/assets/images/bbv-ctf-2026/firmware-main-loop.png)
_The three screens and how the buttons move between them_

### IDLE: the attract loop

When nobody touches the badge, it cycles through phases of 28 frames each:
matrix rain, a splash image, matrix rain again, then the challenge status.
To see what these look like, I wrote a small Python script that runs the
firmware's drawing code against its own bitmaps and font, writing into a
simulated 128×64 SSD1306 frame buffer:

![The OLED attract loop](/assets/images/bbv-ctf-2026/ctf-oled-attract-loop.png)
_Rendered from the firmware's own bitmaps, font and drawing logic_

The **matrix rain** is a nice piece of small-device code. There are eight drops,
one per 16-pixel column band. Each drop is 3–6 random glyphs long: a
full-brightness head and a "dimmed" trail. A monochrome OLED can't actually
dim, so the trail glyphs are ANDed with `0x55`, which knocks out every other
pixel row and makes them look fainter.

The bottom-right screen, the Bug Bounty Village logo, only joins the loop
once **flag 5** is solved.

### FLAG: entering a flag

Pressing `CTF` opens the flag screen. `1` and `0` shift bits into a byte:

```c
input = (input << 1) | bit;
```

After 8 bits, `CTF` submits. The byte is compared against a table of five
constants. If it matches, the corresponding bit is set in the EEPROM mask with
`eeprom_update_byte()`, which only writes when the value actually changes.

![The flag entry screens](/assets/images/bbv-ctf-2026/ctf-oled-flag-entry.png)
_Notice the missing "!" in "FLAG WRONG RETRY" and "FLAG SUCCESS"_

That missing `!` is real. The font only has `A–Z`, `a–z`, `0–9`, `.`, `:`,
`<` and `>`, and `font_index()` maps everything else to a blank glyph. The
strings in flash say `FLAG WRONG! RETRY` and `FLAG SUCCESS!`, but the badge
shows a blank where the `!` should be. The same happens to `[LOCKED]`
in the menu.

### MENU: choosing a team

`MENU` opens a team list, where `0` and `1` move the cursor and `CTF`
selects. Each solved flag unlocks a team, and **the team only changes the
LED effect**:

| Menu entry | Unlocked by | LED effect |
|---|---|---|
| 1. RED TEAM | flag 1 | red chaser |
| 2. BLUE TEAM | flag 2 | blue chaser |
| 3. PURPLE TEAM | flag 3 | purple chaser |
| 4. SLOW RGB | always | slow colour wheel |
| 5. PARTY TEAM | flag **4** | random colours, faster |
| (logo, strip C) | flag **5** | extra LEDs and the logo screen |

The mapping is a little off by one: entry 5 needs flag 4, and flag 5 instead
unlocks the logo screen and the third LED strip.

![Menu and end screens](/assets/images/bbv-ctf-2026/ctf-oled-menu-and-end.png)
_Locked entries lose their brackets for the same font reason. Once all five flags are solved, a two-frame "CTF NINJA" animation joins the loop._

Holding `0` and `1` together on any screen wipes EEPROM byte 0 and shows
"EEPROM CLEARED / RESET PROGRESS".

## Driving WS2812 LEDs With No Spare Cycles

The LED code is the most hardware-specific part. WS2812 LEDs take a single
data line where each bit is a pulse: short high for `0`, long high for `1`,
about 1.25 µs per bit. At 8 MHz that's only **10 CPU cycles per bit**, so the
send routine is cycle-counted with interrupts disabled:

![WS2812 bit timing and team colours](/assets/images/bbv-ctf-2026/ws2812-timing-and-colours.png)
_A "0" is 2 cycles high (250 ns) and a "1" is 5 cycles (625 ns). Both are within the WS2812 tolerances._

```c
for (uint8_t i = 8; i; i--) {
    PORT = hi;                    /* every bit starts high        */
    if (!(b & 0x80))
        PORT = lo;                /* "0": drop after ~2 cycles    */
    b <<= 1;
    __asm__ __volatile__("nop\n\tnop");
    PORT = lo;                    /* "1": drop after ~5 cycles    */
}
```

The image contains **four copies** of this routine, one per strip, most likely
because the port and bit have to be compile-time constants for single-cycle
`OUT` instructions, so it can't take the pin as a parameter. They sit at `0x0EE4`,
`0x0F2E`, `0x0F78` and `0x0FC2`.

The effects themselves are simple:

- **Chaser:** each frame, every byte of the strip is multiplied by
  `0xA5 / 256` (≈ 65 %) to fade it, and the next LED is set to full colour.
  That gives the comet-like tail.
- **Slow RGB:** the classic colour wheel, at half brightness, with each LED 15
  steps further along the wheel.
- **Party:** `rand() % 128` per channel, every 30 ms.
- **Strip B** (2 LEDs, most likely the eyes) goes dark for 3 of every 74
  frames, which looks like a blink.

![The badge with all five flags solved](/assets/images/bbv-ctf-2026/ctf-badge-solved-a.jpg)
_All five flags solved: "ALL CHALLENGES SOLVED" on the OLED and the LEDs running_

## Quirks Found Along the Way

Rebuilding code line by line surfaces things a flag hunt never notices:

- **Uninitialised LED buffer.** The 10-LED frame buffer for strip A lives on
  the stack and is never cleared, so the first chaser frames fade out
  whatever garbage was there. It's harmless and gone within a second.
- **A phase that can't be reached.** The attract loop's `switch` has a
  `case 2` that nothing ever jumps to.
- **Blank-EEPROM handling.** A fresh chip reads `0xFF`, which would mean
  "all solved". The firmware treats any value ≥ `0x20` as blank and resets it
  to 0, so a new badge starts at 0 of 5.
- **An unreferenced string.** An author tag sits in `.data` next to the UI
  strings, but no code ever reads it.
- **Font gaps.** As shown above, `!`, `[` and `]` render as blanks.

## What This Says About the Design

From a security point of view, the badge is a teaching tool, and the
reconstruction makes its weak points easy to see:

1. **Readable flash.** With the lock bits unset, anyone with a $3 USBasp can
   read the whole program over the ISP header.
2. **Plaintext secrets.** The five flags are immediate operands of `CPI`
   instructions. Even a hash wouldn't help much with only 256 possible
   values per flag. That's also why brute force on the device is feasible: at
   most 256 tries per flag.
3. **Progress is a single EEPROM byte.** Writing `0x1F` to EEPROM address 0
   over ISP marks everything solved without entering a single flag.

For a CTF that's fine: the point is to reward people who pick up a
programmer. For a real product, the same three choices would be the first
findings in a report.

![Another view of the solved badge](/assets/images/bbv-ctf-2026/ctf-badge-solved-b.jpg)
_The solved badge_

## Resources

- Firmware dump, Ghidra output, the C reconstruction and the flags:
  [dhaval17/BBV-CTF-2026](https://github.com/dhaval17/BBV-CTF-2026)
- My earlier flag-recovery write-up:
  [Recovering the Flags from a DEF CON 34 BBV Firmware Dump](/posts/defcon-34-bbv-ctf-firmware-dump-writeup/)
- ATmega32 datasheet, for the JTD timed sequence and TWI bit-rate formula:
  <https://www.microchip.com/en-us/product/atmega32>
- SSD1306 OLED controller datasheet: <https://cdn-shop.adafruit.com/datasheets/SSD1306.pdf>
- WS2812B LED datasheet: <https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf>

Happy hacking!
