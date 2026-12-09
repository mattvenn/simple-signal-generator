# Silicon bring-up

The signal generator (`tt_um_mattvenn_signal_generator`) was tested on two GF180 shuttles on 2026-12-09: ttgf26a (design 452) and ttgf0p3 (design 33). All 8 hardware-in-the-loop (HIL) tests passed on both.

## Setup

- Tiny Tapeout demoboard v3 with the RP2350 microcontroller, running the Tiny Tapeout MicroPython SDK 3.1.2. The RP2350 provides a 50 MHz project clock. The same board was used for both chips.
- Keysight HD304MSO oscilloscope on the local network at 192.168.50.11. CH1 is on `uo[0]` (ch0), CH2 on `uo[1]` (ch1).
- `ui[0]` and `ui[1]` set to 0 to select SPI (Serial Peripheral Interface) mode 0.

## Results

On both chips, all 7 SPI registers read back the values written.

Table I. ch0 frequency, pass limit ±2 %.

| Target | ttgf26a | ttgf0p3 |
|--------|---------|---------|
| 1 kHz | 1000.08 Hz (+80 ppm) | 1000.08 Hz (+80 ppm) |
| 10 kHz | 10000.77 Hz (+77 ppm) | 10000.78 Hz (+78 ppm) |
| 100 kHz | 100008.59 Hz (+86 ppm) | 100009.33 Hz (+93 ppm) |
| 1 MHz | 1000164 Hz (+164 ppm) | 1000108 Hz (+108 ppm) |

Table II. ch1 delay after ch0 in clock cycles, pass limit ±2 cycles.

| ch0 | Set | ttgf26a | ttgf0p3 |
|-----|-----|---------|---------|
| 10 kHz | 100 | 99.9 | 99.8 |
| 10 kHz | 500 | 499.8 | 499.8 |
| 10 kHz | 1000 | 999.8 | 999.8 |
| 1 kHz | 5000 | 4999.5 | 4999.5 |

The frequencies read about 80 ppm (parts per million) high and the delays about the same amount short. The error is the same on both chips, so it comes from the shared clock source, the RP2350 crystal or the scope timebase, rather than from either chip. No delay has a whole cycle missing or added, on either chip.

Git does not record which version of the RTL (register-transfer level) design was taped out on ttgf0p3, but its registers 0–6 match the current design.

The encoder, the fast-scan button, negative offsets, and duty cycles other than 50 % have not been tested on silicon at the time of writing.

## Running the bench

```sh
MPREMOTE_DEV=/dev/serial/by-id/usb-MicroPython_Board_in_FS_mode_1c7ed99f3a9d6b89-if00 \
  env -u PYTHONHOME -u PYTHONPATH PATH=$PWD/venv/bin:$PATH \
  venv/bin/pytest test/test_hil.py -v -s
```

- The SDK detects the shuttle automatically and selects the design by name, so the same command works on both chips.
- Copy `scripts/demo.py` to the board first (`mpremote cp scripts/demo.py :`).
- Switch CH2 on at the scope. The bench does not do this, and the delay tests fail without it.
- Stopping a run partway can leave the scope unable to take measurements. Rebooting the scope clears it.
