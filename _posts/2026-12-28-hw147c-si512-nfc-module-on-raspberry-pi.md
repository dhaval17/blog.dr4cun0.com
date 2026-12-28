---
title: Getting a "PN532" NFC Module Working on Raspberry Pi (It Was Actually an HW-147C / Si512)
date: 2026-12-28 12:30:00 +0530
categories: [Hardware, Embedded Systems, Reverse Engineering]
tags: [nfc, rfid, pn532, si512, hw-147c, mifare, emv, raspberry-pi, i2c, spi, python, hardware-hacking]
---

## Introduction

I ordered a cheap red **PN532 NFC V3** module to experiment with 13.56 MHz
NFC/RFID cards on a Raspberry Pi 3 Model B+. I ordered it thinking it was a
standard PN532, wired it up, and followed the usual setup instructions — only
to find I could not detect the board or read any card at all. That failure sent
me down the rabbit hole of checking the spec PDF linked from the store.

The board sold as a PN532 turned out to be an **`HW-147C V0.0.1`** built around
the **`Si512`** chip by Nanjing Zhongke Microelectronics — a low-cost
**PN512 / MFRC522-compatible** RF front-end, not a genuine NXP PN532 at all.

This post walks through everything it took to bring that board up from scratch
on a Raspberry Pi:

- catching the chip mismatch (`0x28` instead of `0x24`, `VersionReg = 0x82`),
- wiring diagrams for both I2C and SPI from the actual datasheet pinout,
- the single missing bit (`ControlReg = 0x10`) that kept `TRANSCEIVE` silently stuck,
- reading, backing up, writing, and restoring MIFARE Classic 1K cards,
- and going all the way up the stack to **ISO 14443-4 (ISO-DEP)** and **contactless EMV** to inspect a real Visa card's live `ARQC` cryptogram offline.

All code, wiring diagrams, examples, and an interactive terminal menu are open
source (MIT) in
[dhaval17/hw147c-si512-rpi](https://github.com/dhaval17/hw147c-si512-rpi).

## The Setup

| Item | Notes |
|---|---|
| NFC module | Red `HW-147C V0.0.1` PCB (listed online as "PN532 NFC V3") |
| Actual IC | `Si512` (Nanjing Zhongke Microelectronics), `VersionReg = 0x82` |
| Host | Raspberry Pi 3 Model B+ Rev 1.3 |
| OS | Debian GNU/Linux 13 (trixie), kernel `6.18.65+rpt-rpi-v8` |
| Python | Python 3.13.5 with `smbus2` (no extra C libraries or `libnfc`) |
| Test cards | Three MIFARE Classic 1K cards (`SAK = 0x08`) and a contactless Visa Credit card (`SAK = 0x20`) |

## The First Surprise: It's Not a PN532

The datasheet for `HW-147C V0.0.1` lists a `3.3V–5.5V` supply, onboard PCB
antenna, DIP-selectable `I2C` / `SPI` / `HSU` interfaces, and **Si512** as the
core IC.

That explains why standard PN532 libraries fail immediately on these boards:

| Feature | HW-147C (`Si512`) | Genuine NXP `PN532` |
|---|---|---|
| I2C address | **`0x28`** | **`0x24`** |
| Protocol | Raw register map (`VersionReg 0x37 = 0x82`) | Built-in microcontroller with high-level commands |
| MIFARE Classic / Ultralight / NTAG21x | Works fine | Works fine |
| ISO 14443A/B & FeliCa hardware | Supported | Supported |
| Standard PN532 libs (`adafruit-pn532`, `libnfc`, ESPHome) | No | Yes |
| Turnkey P2P / Android HCE card emulation | You must implement the stack | Built in |

The short version: if you bought one expecting plug-and-play PN532 tutorials,
you were shipped a substitute. If you only need to read/write 13.56 MHz cards
(or don't mind driving the registers directly), the Si512 works well.

*(Can it read 125 kHz office/apartment fobs? **No.** Both the silicon and the
PCB trace antenna are tuned strictly for 13.56 MHz. Neither the Si512 nor a
real PN532/MFRC522 can see 125 kHz EM4100/HID Prox tags — for those you need
a dedicated LF reader like an RDM6300.)*

## Wiring It to the Raspberry Pi

Before wiring, I enabled both I2C and SPI on the Pi:

```bash
sudo raspi-config nonint do_i2c 0   # enables /dev/i2c-1
sudo raspi-config nonint do_spi 0   # enables /dev/spidev0.0
```

Both interfaces came up immediately without needing a reboot.

> Always power `VCC` from **3.3 V (Pin 1)**, not 5 V, so the module's logic
> lines stay safe for the Raspberry Pi's 3.3 V GPIOs. Also follow the
> **printed pin labels** on your PCB rather than pin position alone — some red
> board revisions swap `GND`/`VCC` or `SDA`/`SCL`.

### DIP Switch (`SW1`) Settings

Printed directly on the `HW-147C` silkscreen (`OFF = 0` left, `ON = 1` right):

| Mode | Switch `1` | Switch `2` |
|---|---|---|
| HSU (UART) | `0` (OFF / Left) | `0` (OFF / Left) |
| **I2C** *(recommended)* | **`1` (ON / Right)** | **`0` (OFF / Left)** |
| **SPI** | `0` (OFF / Left) | `1` (ON / Right) |

### I2C Wiring (Recommended — 4 Wires)

Use the 4-pin header on the **left edge** (`GND`, `VCC`, `SCL`, `SDA`) with
`SW1` set to `1 = ON, 2 = OFF`:

![HW-147C Si512 I2C wiring diagram for Raspberry Pi 3 B+](/assets/images/hw147c-si512/hw147c-i2c-wiring.png)
_I2C connection between the HW-147C left 4-pin header and Raspberry Pi 3 B+ header Pins 1, 3, 5, and 6._

| Module Pin | Raspberry Pi Pin | Function |
|---|---|---|
| `GND` | Pin 6 (`GND`) | Ground |
| `VCC` | Pin 1 (`3.3V`) | Power |
| `SCL` | Pin 5 (`GPIO 3 / SCL1`) | I2C Clock |
| `SDA` | Pin 3 (`GPIO 2 / SDA1`) | I2C Data |

### SPI Wiring (Alternative — 6 Wires + Optional `RST`)

If you prefer SPI, flip `SW1` to `1 = OFF, 2 = ON` and use the 8-pin header
along the **top edge**:

![HW-147C Si512 SPI wiring diagram for Raspberry Pi 3 B+](/assets/images/hw147c-si512/hw147c-spi-wiring.png)
_SPI connection between the HW-147C top 8-pin header and Raspberry Pi 3 B+ SPI0 (`CE0`). `IRQ` is unused for polling and `RST` (Pin 22) is optional._

| Module Pin | Raspberry Pi Pin | Function |
|---|---|---|
| `SCK` | Pin 23 (`GPIO 11 / SCLK`) | SPI Clock |
| `MISO` | Pin 21 (`GPIO 9 / MISO`) | SPI MISO |
| `MOSI` | Pin 19 (`GPIO 10 / MOSI`) | SPI MOSI |
| `SS` | Pin 24 (`GPIO 8 / CE0`) | Chip Select |
| `VCC` | Pin 1 (`3.3V`) | Power |
| `GND` | Pin 6 (`GND`) | Ground |
| `IRQ` | Unconnected | Not needed for polling |
| `RST` | Pin 22 (`GPIO 25`) *(optional)* | Hardware reset |

*(I2C at `0x28` is hardware-verified on the Pi 3 B+. The repo's `SPITransport`
follows the Si512/PN512 SPI framing spec and passes unit tests, though I have
not wired it physically yet.)*

## Probing the Chip Over I2C

Once wired in I2C mode, `i2cdetect -y 1` immediately confirmed the substitution:

```text
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
20: -- -- -- -- -- -- -- -- 28 -- -- -- -- -- -- --
```

`0x28`, not `0x24`. Reading the default reset registers via `smbus2` sealed it:

```text
0x01 CommandReg    = 0x20  (Idle / SoftPowerDown set)
0x11 ModeReg       = 0x3B  (PN512 / Si512 reset default)
0x14 TxControlReg  = 0x80
0x24 ModWidthReg   = 0x26
0x26 RFCfgReg      = 0x44
0x37 VersionReg    = 0x82  (Si512 / PN512 v2 silicon ID)
```

Before even trying to talk to a card, I checked the chip's built-in hardware
CRC-A coprocessor (`CalcCRC` command `0x03`) with the ISO 14443A `HLTA` frame
`[0x50, 0x00]`. It returned `['0x57', '0xCD']` — the exact standard CRC-A —
confirming register I/O and internal logic were completely healthy.

## The Gotcha That Silenced Every Card: `ControlReg = 0x10`

With a clean pure-Python MFRC522-style initialization (soft reset, 100% ASK
`TxASKReg = 0x40`, CRC preset `0x6363` via `ModeReg = 0x3D`, timer ~24 ms,
`RFCfgReg = 0x64` for 43 dB gain, antenna enabled with `TxControlReg = 0x83`),
my first scan returned **nothing**. Zero cards, zero errors.

Tracing a single `WUPA` (`0x52`, 7-bit short frame) showed why:

```text
t= 0: ComIrq=0x04 Err=0x00 FIFO= 1 St1=0x29 St2=0x04 BF=0x07
t= 1: ComIrq=0x04 Err=0x00 FIFO= 1 St1=0x29 St2=0x04 BF=0x07
...
t= 3: ComIrq=0x05 Err=0x00 FIFO= 1 St1=0x21 St2=0x04 BF=0x07
```

`FIFO` never drained from `1`, and `TxIRq` (`0x40`) never fired.

On a plain MFRC522, the chip is *always* a reader (initiator). On the
**Si512 / PN512** family (which also supports passive target / card-emulation
modes), **`ControlReg` (`0x0C`) bit 4 (`0x10`) is `Initiator`**. At reset it
is **`0`**, so the chip sits politely waiting for an external reader instead
of transmitting.

Setting `ControlReg = 0x10` changed the trace immediately:

```text
t= 0: ComIrq=0x44 Err=0x00 FIFO= 0 St1=0x29 St2=0x05 BF=0x07
...
t= 4: ComIrq=0x45 Err=0x00 FIFO= 0 St1=0x21 St2=0x05 BF=0x07
```

`TxIRq` fired (`0x40`), `FIFO` drained to `0`, and `Status2Reg` moved to
`0x05` (listening for the card's reply). Immediately after that one-line fix,
all three MIFARE Classic 1K cards read cleanly:

```text
[CARD] UID: AB:36:2D:63  (int: 2872454499)
       Type: MIFARE Classic 1K, 4-byte UID  |  ATQA: 04 00  |  SAK: 0x08

[CARD] UID: 93:D3:B7:37  (int: 2480125751)
       Type: MIFARE Classic 1K, 4-byte UID  |  ATQA: 04 00  |  SAK: 0x08

[CARD] UID: 41:AA:E0:6E  (int: 1101717614)
       Type: MIFARE Classic 1K, 4-byte UID  |  ATQA: 04 00  |  SAK: 0x08
```

## Backing Up, Writing, and Restoring MIFARE Classic 1K

Once `read_card()` worked, writing MIFARE Classic 1K data blocks only needed
the standard `MFAuthent` (`0x0E`) handshake with Key A/B (factory default
`FFFFFFFFFFFF`), followed by `PICC_READ` (`0x30`) and the two-phase
`PICC_WRITE` (`0xA0`, expecting 4-bit ACK `0x0A` after both the block address
and the 16-byte payload).

Two small safety rules built into the driver:

- `write_block()` refuses **block 0** (read-only manufacturer/UID block on
  standard cards) and **sector trailers** (`3, 7, 11, ...`) unless you
  explicitly pass `allow_trailer=True`, so a typo won't lock a sector.
- In a full backup (`backup_mifare_classic.py`), **Key A bytes inside sector
  trailers always read back as `00 00 00 00 00 00`** by hardware design, and a
  failed `AUTH` drops the card session, so the script calls `stop_crypto()` and
  re-selects the card before moving on.

The safe workflow for experimenting with a test card (`AB:36:2D:63`):

```bash
# 1. Back up all 16 sectors / 64 blocks to JSON (plus raw 1024-byte .bin)
PYTHONPATH=src python3 examples/backup_mifare_classic.py --uid AB:36:2D:63 --bin

# 2. Write text to safe data block 4 (sector 1) and verify by read-back
PYTHONPATH=src python3 examples/write_mifare_classic.py --uid AB:36:2D:63 --block 4 --text "HELLO SI512!"

# 3. Inspect all 64 blocks
PYTHONPATH=src python3 examples/dump_mifare_classic.py --uid AB:36:2D:63

# 4. Restore block 4 from the backup anytime
PYTHONPATH=src python3 examples/write_mifare_classic.py --uid AB:36:2D:63 --block 4 --restore backup_AB362D63_<timestamp>.json
```

## Going Further: Reading Contactless Credit/Debit Cards (EMV)

Simple UID tags stop at Layer 3 (`REQA` → `ANTICOLL` → `SELECT`). Contactless
payment cards report **`SAK = 0x20`**, which means they speak **ISO 14443-4
(ISO-DEP / `T=CL`)** carrying **ISO 7816-4 APDUs** and **BER-TLV** payloads:

```text
Layer 3:  ISO 14443A   REQA/WUPA → ANTICOLL → SELECT → UID, ATQA, SAK=0x20
Layer 4:  ISO-DEP      RATS (0xE0 0x50) → ATS → I-Block / R-Block / S(WTX)
App:      EMV APDUs    SELECT PPSE → SELECT AID → GPO → READ RECORD
```

Three details mattered to make ISO-DEP reliable on the Si512:

1. **Match `FSDI` to the 64-byte hardware FIFO:** sending `RATS = [0xE0, 0x50]`
   (`FSDI = 5`) caps incoming frames at 64 bytes including PCB and CRC-A so
   responses never overflow the FIFO.
2. **Raise the hardware timer:** the 24 ms timer used for `REQA` is too short
   for bank-card cryptography. After parsing `ATS`, `IsoDep` updates the
   Si512 timer dynamically (`0.5 ms` per tick at prescaler `0xD3E`) from the
   card's **`FWI`** value, and echoes **`S(WTX)`** (`0xF2 <wtxm>`) whenever the
   card asks for extra processing time.
3. **Handle TX/RX chaining:** multi-frame EMV records are reassembled with
   `R(ACK)` blocks toggling the block number bit cleanly.

With a ~180-line recursive BER-TLV parser (`tlv.py`, including `parse_dol()`
for PDOL tag `9F38`), `parse_ppse.py` decoded a real contactless Visa Credit
card's `PPSE` directory (`2PAY.SYS.DDF01`) right away:

```text
Detected Payment Apps:
  - A0000000031010 | VISA CREDIT priority=1
```

From there, `emv.py` selects the AID, builds the **PDOL** payload (`9F66` TTQ,
`9F02` amount, `9F1A` country, `5F2A` currency, `9A` date, `9F37` random
Unpredictable Number), sends **`GPO` (`80 A8`)** — handling both Format 1
(`0x80`) and Format 2 (`0x77`) responses — and reads every record listed in
the **`AFL` (`94`)**.

*(For privacy when sharing output, both `read_emv.py` and `simulate_pos.py`
accept `--masked` to mask the PAN and redact tags `5A` and `57`.)*

## Simulated Offline `$1.00 USD` POS Test

A Raspberry Pi cannot charge or settle a real card — that requires a certified
payment processor and acquiring bank. What it *can* do offline is send a real
`GPO` request with **`9F02 = 000000000100`** (`$1.00`) and **`5F2A = 0840`**
(`USD`) and watch the card's secure chip compute a live cryptogram response
*(note: non-zero `GPO` requests typically increment the card's internal 16-bit
`ATC` counter by 1, and nothing is ever sent to a bank)*.

In a real store, the terminal would forward that cryptogram response to the
processor → Visa → issuing bank, which verifies it with its secret key and
returns an approval or decline. Here we stop cleanly offline — and neither
**CVV2** nor **PIN** is ever exposed by the card.

## Packaging It Into a Reusable Library & Menu App

To save other people from digging through the same quirks, I turned the code
into a modular Python package in
[dhaval17/hw147c-si512-rpi](https://github.com/dhaval17/hw147c-si512-rpi):

- **`src/si512/`** — `registers.py`, `transport.py` (`I2CTransport` and
  `SPITransport`), `cards.py`, `driver.py`, `isodep.py`, `tlv.py`, `emv.py`,
  `cli.py`, and `menu.py`
- **CLI entrypoints:** `si512-info`, `si512-scan`, `si512-emv`, and
  `si512-menu`
- **10 standalone scripts** documented in `examples/README.md`
- **28 hardware-free unit tests** passing on both desktop Python and the Pi
- **One-command interactive launcher** (`./run_menu.sh`) so you can run every
  diagnostic, MIFARE Classic backup/write/restore, NTAG read, and EMV / offline
  POS action from a numbered terminal menu without remembering script flags.

```bash
git clone https://github.com/dhaval17/hw147c-si512-rpi.git
cd hw147c-si512-rpi
./run_menu.sh
```
