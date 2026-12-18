# Icom ID-5100A, serial 05006342: per-unit dumps

Icom's firmware updates (`5100_firmup_release_e*.zip`, public) already hold complete images for
all four CPUs, boot code included: the main RX610 (1 MB), the head's STM32F101 (766 KB), the
sub CPU's H8S (96 KB) and the DSP's TMS320C5517 (256 KB). This folder holds what those files
don't: data specific to one radio.

## Files

| File | What | SHA-256 |
|---|---|---|
| `ID-5100A_SN05006342_eeprom-M24M02-full.bin` | the whole main-unit EEPROM (IC301, M24M02, 256 KB, 0x00000-0x3FFFF) | `f72ef1f2499d9716c3a15c923154b9445d758359050fc7bc40a016501002f313` |

Taken after an All Reset from the radio's menu. The reset changed only 11 bytes (VFO and
operating state near 0x29B7A-0x2A2C1): memory channels, the D-STAR call history, DPRS text and
the repeater list from before it are still stored, so they are either kept by All Reset or left
behind as stale records the radio no longer shows. This hasn't been settled.

| Range | Content (from the strings; field layouts not mapped) |
|---|---|
| 0x00000-0x0BFFF | memory channels, 49-byte records with 16-character names (names only in the first 4 KB here) |
| 0x0C000-0x0CFFF | mostly blank, a few settings |
| 0x0D000-0x1F3FF | repeater list (Icom's default list: Canada, Europe, US states) |
| 0x20000-0x21FFF | sparse, not identified |
| 0x22000-0x25FFF | call-sign lists (`CALLSIGN` placeholders, your/UR/RPT call signs) and the D-STAR call history |
| 0x26000-0x28FFF | blank |
| 0x29000-0x2AFFF | operating state, VFO, DPRS/APRS settings |
| 0x2B000-0x2FFFF | blank |
| 0x30000-0x3FAFF | blank (all `FF`) |
| 0x3FB00-0x3FFFF | Icom's per-unit calibration (0x3FB80, 588 bytes) and config bytes; see below |

## Method

The main unit was running OpenRTX's ID-5100 port, flashed through Icom's own update loader
(the boot block is never written). Its [DATA]-port console streams memory with a CRC-32 per
read:

- EEPROM: `eedump`, read twice, both reads identical. An earlier read, before the All Reset, differed only in the 11 bytes noted above.
- RX610 program flash: `memdump rom`, read twice. Identical to the image that was flashed, and
  the boot block (0xFFFFC000-0xFFFFFFFF) is byte-identical to the one in Icom's E7 update
  file, so it isn't published.
- RX610 data flash (32 KB at 0x00100000): `memdump dflash`, read five times. About a third
  of the bits change between reads in all four 8 KB blocks, which is how erased RX610 data
  flash reads (hardware manual R01UH0032EJ0120: erased areas read as undefined values).
  Stock firmware never sets DFLRE, so it can't read the data flash. It is unused and not
  published.

## DSP flash (IC401, EN25Q40, 512 KB)

The C5517 DSP boots from its own SPI NOR, IC401 (service manual p.56). It was read on 2026-12-17
and is not published here, because it holds nothing specific to this radio:

| Range | Content |
|---|---|
| 0x00000-0x3FFFF | byte-identical to the DSP image in Icom's **Release E3** update file, DSP firmware **1.11 / 3.21** (SHA-256 `41ef109734f1cdd88d42f53efdf23a8552e8cfb84e4b032e9d5dab0c221d9586`) |
| 0x40000-0x7FFFF | blank (all `FF`) |

Whole-part SHA-256 of both reads: `f314107595141c733043baab60d60c3b1b17eecbd67fc09fbc57eb215e0fe19a`.

To get the same bytes, download Release E3 from Icom America
([ID-5100A/ID-5100E firmware, Release E3, May 22 2015](https://www.icomamerica.com/support/firmware_driver/2432/),
`5100_firmup_release_e3.zip`); the DSP image is one of the four CPU images inside the updater.
Releases E4 to E7 carry a different DSP image (E7's identifies itself as 1.14 / 3.53), yet this
unit's DSP still held E3's.

Layout, from the boot tables (TI SPRABP1A format, `0x09AA` signature):

- 0x00000: Image A, the second-stage loader and update handler. Entry byte 0xF2BE, 9
  register-config writes (EBSR pin mux, clock gating), 5 sections loaded to DARAM
  0xE000-0xF3B9 plus the vector table at 0xFF00.
- 0x10000: Image B, Icom's DV application with the AMBE+2 vocoder. Entry byte 0x1B2E8.
- 0x3FFFC: `ICOM`. On a cold boot Image A chain-loads Image B only when this marker is present;
  otherwise it waits for an update over the host link.

### Method

- Probes on the labelled pads just below J400, on the bottom-cover side (service manual p.43):
  FCS, SPI RX (the flash's DO), SPI CLK and SPI TX (the flash's DI), plus GND. RESET was left
  alone.
- A Raspberry Pi Pico running pico-serprog (CS GP1, SCK GP2, MOSI GP3, MISO GP4), flashrom 1.8.0
  at 1 MHz; the flash runs from the radio's own 3.3 V rail, so the Pico's 3V3 was not
  connected. flashrom identifies the part as Eon EN25Q40.
- The radio was powered, with the main unit holding the C5517 in reset (DSP_RESET low) so its
  SPI pins were released.
- Read twice; both reads identical.
- **Lift the probes before releasing the DSP.** After writing a test image, the C5517 gave no
  reply to the main's hello while the Pico was still on the SPI pads, and answered normally once
  the probes were lifted.

## Calibration layout

Icom's main firmware copies 588 bytes from EEPROM 0x3FB80 to RAM 0x290 at start-up. Offsets
below are from 0x3FB80. "b" is the band (0 = VHF, 1 = UHF); multi-byte values are big-endian
and frequencies are in Hz. Most values are two or three points at known frequencies: the
firmware interpolates between them for the operating frequency, adds a temperature correction
from the thermistor (RX610 AN14), clamps to 0-255 and writes the result to a radio chip.

| Offset | Content | Destination | This unit (VHF / UHF) |
|---|---|---|---|
| 0x000, 0x001 | reference oscillator trim | sub CPU D/A | 117 / 127 |
| 0x002 + b*6 + level*2 | TX power D/A, High/Mid/Low, two points each | SC-1445 reg 0x0E (VHF) / 0x0F (UHF) | High 130-131 / 150-157 |
| 0x010 + (b*6 + level*2)*4 | their frequencies, u32 | | 144/146-148 MHz, 430/450 MHz |
| 0x040 + b*6 | FM deviation L/C/H, then FM-N L/C/H | SC-1445 reg 6 | FM 150/142/136 / 155/143/132 |
| 0x04C + b*24 | their frequencies, 6 × u32 | | 144.1/146.1/147.9, 430.1/440.1/449.9 MHz |
| 0x07C + b*6, 0x088 + b*24 | FM modulation balance, and frequencies | SC-1445 reg 7 | 141/146/151 / 109/116/123 |
| 0x0B8 + b*3, 0x0C0 + b*12 | DV deviation, and frequencies | SC-1445 reg 6 in DV | 100/95/92 / 101/93/86 |
| 0x0D8 + b*3, 0x0E0 + b*12 | DV balance, and frequencies | SC-1445 reg 7 in DV | 134/140/140 / 106/121/120 |
| 0x108 + b*72 + r*24 + p*8 | RX band-pass filter tracking: per receiver, 3 ranges r, 3 points p of {4 D/A bytes, u32 Hz} | R2A20169 D/A ch 1-4 (band A), 10-7 (band B) | ranges 118-174, 375-450, 450-550 MHz |
| 0x198 + b*15 | S-meter: 3 RSSI ADC points per frequency segment | display | |
| 0x1B6 + b*10 + narrow*5 + seg | squelch threshold per segment, wide and narrow/DV | SC-1445 reg 8 (A) / 9 (B), scaled by the knob | 165/237/211/250/244 (VHF wide) |
| 0x1CA, 0x1CB | PA current-limit threshold (AN10) | power foldback | 139 / 156 |
| 0x1CC + b*2, 0x1D0 + b*2 | deviation and balance temperature trims, signed | | all 0 |
| 0x1D8 + b*8 | band edges, 2 × u32 | interpolation limits | 140-150 MHz, 420-450 MHz |
| 0x1F2..0x1F4 | squelch temperature-curve breakpoints (ADC) | | 37, 123, 202 |
| 0x1F5 + b*20 + seg*4 | squelch temperature-curve points, signed, around 0x80 | | |

0x0F8-0x107 are not identified yet. Below the block, 0x3FB20-0x3FB7F holds small config bytes
and the strings `DX3484 V3.73` and `DX3484 V0.20` (at 0x3FB60).

Every field above was traced in a disassembly of the stock E7 main image to the code that
reads it. The image has to be word-swapped first: the RX610 runs big-endian, so each 32-bit
word of code is stored byte-reversed.
