---
title: "Building ZeroFlip: Eight Modules on a Raspberry Pi Zero 2 W in Seven Days"
date: 2026-12-30 09:15:00 +0530
categories: [Hardware, Embedded Systems, Security]
tags: [zeroflip, raspberry-pi, flipper-zero, badusb, badble, bluetooth, rfid, nfc, infrared, u2f, fido2, nrf24, hardware-hacking, python]
---

## Introduction

I wanted to see how much of a Flipper Zero I could rebuild on a **Raspberry Pi
Zero 2 W** using off-the-shelf breakouts and standard Linux plumbing — and take
advantage of having a real Linux kernel, Python, and Wi-Fi when it helped.

This post walks through how each module came to life, what
broke the moment the code met real hardware, and what still isn't finished.
Everything is open source (MIT) in
[dhaval17/ZeroFlip](https://github.com/dhaval17/ZeroFlip).

## Seven Days at a Glance

| Date | What Landed |
| --- | --- |
| Dec 23 | Scaffolding, SSH launcher, BadUSB gadget, boot autostart, target OS profiles |
| Dec 24 | `TODO.md`, BadUSB reliability/builder/presets/identities/live typing, IR stage 1 & observe mode |
| Dec 25 | First real IR capture (Sony TV remote), live terminal scope, `Tools.md` & pinout generator |
| Dec 26 | BadBLE over an nRF52840 (`nice!nano`) CircuitPython bridge |
| Dec 27 | BadBLE hardware debugging marathon, Bluetooth scanner (Pi + `nice!nano`), 125 kHz RFID reader |
| Dec 28 | Third Bluetooth radio (nRF Sniffer 4.1.1 + connection following), HW-147C (`Si512`) NFC module |
| Dec 29 | U2F (CTAP1), FIDO2/CTAP2.0 passkeys & ClientPIN, 2.4 GHz `nRF24L01+ PA+LNA` module, pinout update |

The launcher (`zeroflip.sh`) stays deliberately small: it re-executes itself
under `sudo`, prints a menu, and discovers every module matching `*/module.sh`.
Each module calls `zf_register` with a numeric sort key spaced by fives so new
tools slot right next to related ones:

```text
10  BadUSB      USB HID keyboard injection (DuckyScript)
15  BadBLE      Bluetooth HID keyboard injection (nRF52840 bridge)
20  Infrared    Learn and replay IR remotes (NEC, Samsung, Sony)
25  Bluetooth   Scan and inspect Bluetooth LE advertising
30  RFID        Read and save 125 kHz EM4100 cards
35  NFC         Read and write 13.56 MHz NFC cards (HW-147C / Si512)
40  U2F         FIDO2/CTAP2.0 passkeys & U2F (CTAP1) security key over USB
45  2.4 GHz     Spectrum scan, ESB listen, and TX test (nRF24L01+ PA+LNA)
```

Every GPIO pin claimed by a module is tracked in `docs/gen_pinout.py`, which
generates the header map below instead of editing the SVG by hand:

![ZeroFlip 40-pin header usage](/assets/images/zeroflip/gpio-pinout.svg)
_Every pin ZeroFlip touches: IR (1, 2, 6, 11, 12), RFID (4, 8, 9, 10), NFC I2C (1, 3, 5, 6), and nRF24L01+ SPI0 (17–24)._

## Days 1–2: BadUSB and Making Keystrokes Reliable

ZeroFlip started by turning the Pi's micro-USB OTG port into a USB keyboard
using Linux's built-in `dwc2` and `libcomposite` gadget drivers
(`/dev/hidg0`). Paired with a DuckyScript compiler, a US keymap, and a
`--dry-run` mode, it typed its first test payload byte-for-byte on day one.

Day two was all about making that rough prototype reliable against real
computers instead of just a happy-path demo:

- **Starting on boot:** instead of setting up the gadget by hand after every
  reboot, a systemd service template fills in the real install path and waits
  up to 10 seconds for the USB controller to show up.
- **Working across operating systems:** macOS uses Command where Linux and
  Windows use Ctrl, and each OS opens apps differently. Payloads gained
  portable `MOD`, `TERMINAL`, and `LAUNCHER` commands that compile against a
  profile for the target OS. *(This also uncovered a sneaky bash `pipefail`
  bug: `grep -qx` exited early on the first match, broke the pipe, and made
  the script throw away the saved target OS.)*
- **Handling real-world quirks:** slow VMs and remote desktops can drop fast
  keystrokes, so payloads gained configurable typing delays. The player now
  checks that a host is actually plugged in and configured before sending
  anything, and it reads the host's Caps Lock LED state so it can turn Caps
  Lock off while typing and put it back afterwards.
- **Privacy and local files:** the send log saves a short hash of the payload
  rather than the text it typed, so it never turns into a keylogger. Payloads
  and presets you create stay on the Pi and out of git. And the USB serial
  number switched from the current clock time (which made macOS treat every
  reboot as a brand-new keyboard) to a salted SHA-256 hash of
  `/etc/machine-id`.
- **Presets and live typing:** saved presets let you fire a common payload in
  one keypress, and live typing turns your SSH terminal into a keyboard for
  the target machine — forwarding `Ctrl-C` to the target and using `Ctrl-]` to
  exit.

## Days 2–3: Infrared — First Flipper Format, First Real Remote

Infrared (`ir/`) was the first module to use a Flipper Zero file format
(`.ir`). Instead of pulling in `lircd`, it uses the Linux kernel's own
`gpio-ir` and `pwm-ir-tx` overlays together with `ir-ctl`.

The first pass needed no hardware at all: a decoder and encoder for NEC, NEC
extended, Samsung32, and Sony SIRC (12/15/20-bit), plus `.ir` file support and
a command-line tool. Next came an observe mode that watches for incoming
signals, splits button presses on pauses longer than `12 ms`, ignores short
noise and NEC repeat frames, collapses held buttons into a single entry, and
keeps unknown signals as raw timings so they can still be replayed.

On December 25, the receiver finally met a real **Sony TV remote**. It
captured **142 frames**, decoded every one as SIRC, and collapsed them cleanly
down to the **8 buttons** pressed. Testing against a real remote immediately
suggested a few improvements:

1. **A live square-wave monitor (`irscope.py`):** draws each signal right in
   the terminal without creating a capture file. Early rounding per edge made
   long frames overflow the line by a dozen characters; tracking cumulative
   position fixed it.
2. **Clearer signal names:** `Captured_SIRC_15` looked too much like the
   15-bit `SIRC15` protocol, so names changed to include both address and
   command (`Captured_SIRC_a01_c15`).

## Days 4–5: BadBLE — The Hardest Bug Hunt

The Pi Zero 2 W's built-in Bluetooth radio can't act as a HID keyboard through
BlueZ the way USB gadget mode can. So BadBLE uses a **nice!nano v1.0
(nRF52840)** running CircuitPython, plugged into the Pi's USB port in host
mode. The Pi sends HID reports over serial, and everything above
`transport.py` — DuckyScript, keymaps, targets, presets, and the send log — is
shared unchanged with BadUSB.

Because the Pi only has one data USB port, BadUSB (peripheral mode) and BadBLE
(host mode) can't run at the same time — switching requires a reboot. Even
that switch had a surprise: commenting out a `dtoverlay=` line with `#`
didn't stop the Pi's boot parser from reading it, so each module now removes
the other's line cleanly.

December 27 turned into a long debugging session between the `nice!nano` and a
Windows laptop. Almost every bug only showed up on real hardware:

1. **`bytes.fromhex()` doesn't exist in CircuitPython.** Every HID report hit
   an `AttributeError`, while the handler only caught `ValueError`. At first
   that quietly stopped `code.py` on the first keystroke; once wrapped in a
   `try/except`, the board sent back `ERR` lines that the Pi silently threw
   away — logging dropped payloads as `"completed"`. Writing a small
   `unhex()` helper and failing loudly on `ERR` fixed both sides.
2. **Connected doesn't mean listening.** CircuitPython silently drops HID
   reports if a host hasn't subscribed to them, and gives you no flag to
   check. The fix was a quick timing probe (`bridgectl.py check`) that sends
   all-zero reports: a listening host waits for the radio (**8,474 µs** vs
   **163 µs** unsubscribed on the Pi; **3.6×** vs **0.7×** control on
   Windows).
3. **Staying visible to new hosts.** A bonded phone reconnecting right away
   blocked a laptop from seeing the keyboard, keeping the device name only in
   the scan response made Windows list `"Unknown device"`, and once
   `ble.connected` stayed `True` even with zero entries in `ble.connections`.
   Putting the name in the main advertising packet and trusting
   `ble.connections` cleared all three up.
4. **The hang with no timeout.** Typing into Windows came out as
   `"Heeeeello from Zeroflip!"` because the default Bluetooth connection
   interval was so slow that key presses and releases landed in separate
   events. Asking for a faster `11.25 ms` interval fixed the repeats — but
   *reading back* the granted `connection_interval` hung CircuitPython
   indefinitely with no timeout, requiring a USB reset through sysfs.
5. **Measuring link drift instead of guessing.** Instead of reading that
   broken property, `bridgectl.py interval` sends 180 empty reports and times
   the occasional radio waits. That exposed how much the laptop's link drifted:
   **9–10 ms** when fresh, **28 ms** later, and **58 ms** after sitting idle.
   Spacing reports to twice the measured interval — and pressing Shift in its
   own report before the letter (after `"This"` arrived as `"this"`) — made a
   clear difference:

   | Pacing strategy | Defective payloads |
   | --- | --- |
   | Unpaced | 5 of 5 |
   | Fixed `35 ms` gap | 3 of 32 |
   | Fixed `100 ms` gap | 0 of 20 |
   | Measured `2×` interval gap | 0 of 12 |

BadBLE wrapped up with a simulated Battery Service (picking 75–100% on boot,
clearly documented as made up since there's no battery).

## Days 5–6: One Bluetooth Module, Three Radios

The `bluetooth/` module started as a passive scanner using nothing but
Python's standard `AF_BLUETOOTH` raw HCI socket. On its first scan it picked
up ten devices in eight seconds — including the BadBLE bridge at `-28 dBm`. One small kernel quirk stood out:
`struct hci_filter` has to be padded to 16 bytes, or Linux rejects it with a
bare `EINVAL`.

Because the Pi Zero 2 W shares one chip and antenna between Wi-Fi and
Bluetooth, long scans slow down SSH. So the `nice!nano` became a **second
radio**: it stops advertising (otherwise it returns `BUSY 0x0011`), refuses to
scan while holding a keyboard link, and streams raw advertisements back to the
same Python decoder.

The next day, that same board became a **third radio**. Reflashing it with
Nordic's `nRF Sniffer 4.1.1` firmware (`1915:522a`) turns it into a bare
receiver that shows which advertising channel (37–39) each packet arrived on,
spots `SCAN_REQ` senders, counts CRC errors, and follows a device into a
connection.

Getting the sniffer protocol right took some digging:

- **Different headers each way:** packets from the board carry a 2-byte
  payload length, while commands from the host must send a fixed `6`, a 1-byte
  length, and protocol version `1`. Both put the command ID at offset 5, so
  simple commands worked while `REQ_FOLLOW` silently carried a length of 0.
- **Address format:** `REQ_FOLLOW` wants the target address MSB-first (the
  reverse of how it goes over the air) plus a byte saying whether it's
  random. Leaving that byte out didn't throw an error — the board just heard
  nothing.
- **Clearing old packets:** `reset_input_buffer()` only wipes what Linux has
  already read. Waiting `1.5 s` after opening `/dev/ttyACM0` (exclusively) and
  draining for `1.0 s` after `REQ_FOLLOW` cut leftover stray frames from
  **1,000–2,000+** down to **0**.
- **Two firmware quirks:** `EVENT_CONNECT` (`0x05`) never arrived, so
  ZeroFlip starts following on `CONNECT_IND` instead; and the direction flag
  was set on *every* captured packet, keep-alives from both sides included, so
  ZeroFlip omits direction rather than guess wrong half the time.

From there it grew decoders for `CONNECT_IND` parameters, per-device channels,
active `SCAN_REQ` senders, and unencrypted Link Layer, L2CAP, ATT/GATT, and
SMP payloads — falling back strictly to packet sizes once encryption starts.

## Days 5–6: 125 kHz RFID and 13.56 MHz NFC

The RFID module reads 125 kHz EM4100/EM4102/TK4100 cards with an **RDM6300**
over UART (5 V power, `GND`, and `TX` to GPIO15 after checking with a
multimeter that `TX` stays around 3.3 V). Because 9600 baud works fine on the
Pi's mini UART, Bluetooth stays turned on. Boot config files are updated
atomically, and because the reader repeats a card roughly 15 times a second,
watch mode waits for a **0.75 s** gap before treating a read as a new tap
(picked from real timings: `0.7 s` dropouts vs `0.8 s` quick taps). Cards save
as Flipper `.rfid` files.

The next day brought 13.56 MHz **NFC** (`nfc/`). The story behind that board
already has its own post —
[Getting a "PN532" NFC Module Working on Raspberry Pi (It Was Actually an HW-147C / Si512)](/posts/hw147c-si512-nfc-module-on-raspberry-pi/)
— so ZeroFlip vendors the pure-Python `si512` driver from
[dhaval17/hw147c-si512-rpi](https://github.com/dhaval17/hw147c-si512-rpi)
(I2C `0x28`, `VersionReg = 0x82`, `ControlReg = 0x10`), adds Flipper `.nfc` v4
read/write support, and masks EMV card numbers by default.

## Day 7: FIDO2 Passkeys and 2.4 GHz Radio

The final day split cleanly between USB authentication in the morning and
2.4 GHz radio in the afternoon.

### FIDO U2F and FIDO2 Passkeys

The `u2f/` module started as a standalone USB FIDO HID gadget (`0xF1D0`,
64-byte reports) speaking CTAPHID and classic U2F (CTAP1), with stateless
HMAC-authenticated P-256 key handles, non-blocking `SW 0x6985` user-presence
polling, and four verbosity levels. It worked live in Chrome on
`demo.yubico.com` for both registration and login. Because it generates a
fresh self-signed dev certificate instead of mimicking a vendor key, sites
report *"Device not verified"* — and authentication still succeeds.

Right after that, it expanded to **FIDO2 / CTAP2.0**: a pure-Python canonical
CBOR encoder/decoder, `authenticatorGetInfo`, `MakeCredential`,
`GetAssertion` / `GetNextAssertion`, resident keys (passkeys), `ClientPIN`
Protocol 1 (ECDH P-256 + SHA-256 + AES-256-CBC + HMAC-SHA256), and threaded
`CTAPHID_KEEPALIVE` with `CANCEL` handling. As the README notes, keys are
stored in `u2f/state/u2f_state.json` (mode `0600`) rather than in a secure
element, so it's strictly for learning and testing — not real accounts.

### 2.4 GHz `nRF24L01+ PA+LNA`

The last module added an `nRF24L01+ PA+LNA` transceiver on SPI0 with `GPIO25`
as `CE` (using `libgpiod` v2, with v1 and `RPi.GPIO` fallbacks), followed by
updating `gen_pinout.py` and `gpio-pinout.svg`.

![nRF24L01+ PA+LNA SPI0 wiring diagram](/assets/images/zeroflip/nrf24-spi-wiring.png)
_SPI0 wiring (pins 17–24) leaves NFC I2C (GPIO2/3), RFID UART (GPIO14/15), and IR (GPIO17/18) untouched._

- **Spectrum scan (`RPD >= -64 dBm`, 126 channels):** saw BLE advertising on
  `2402` (ch 37), `2426` (ch 38), and `2480 MHz` (ch 39), plus Wi-Fi ch 11
  (`2444–2463 MHz`), with `2484–2525 MHz` quiet.
- **Brownout check:** with a `100 µF` capacitor across `VCC` and `GND`,
  bounded TX tests (`1–20` packets max, no jamming modes) logged `0` brownouts
  at both `min` and `max` PA+LNA power.
- **Two-way Enhanced ShockBurst (ESB) link:** talking to an optional ProMicro
  nRF52840 bridge (`nrf24/esb_bridge/esb_bridge.ino`) on channel 76 at
  `2 Mbps`, both directions passed — `'FromNRF52840'` and `'Ping2'` arrived
  verbatim on the Pi, and sending from the `nRF24` (`EN_DPL=1`) to the
  `ProMicro` hit `rx=6`, `0` new CRC errors, `ack_tx=6`, with **`TX_DS (ACK
  received)`** confirmed.

## Resources

- Repository: [dhaval17/ZeroFlip](https://github.com/dhaval17/ZeroFlip) (MIT)
- Companion NFC post:
  [Getting a "PN532" NFC Module Working on Raspberry Pi (It Was Actually an HW-147C / Si512)](/posts/hw147c-si512-nfc-module-on-raspberry-pi/)
- Vendored Si512 driver:
  [dhaval17/hw147c-si512-rpi](https://github.com/dhaval17/hw147c-si512-rpi)

Happy tinkering!
